# SRE Take-Home Assignment

## Quickstart

Deployed on my existing multi-node K3s homelab cluster (Proxmox), in the
`sre-lab` namespace.

1. Both the web app and CronJob run from a single image,
   `pobour/sre-app:v1`, pulled directly from Docker Hub — no local
   registry or image-loading step required. The CronJob uses the same
   image with an entrypoint command override rather than a separate
   image, keeping the build/publish surface to one artifact.
2. Apply the manifests:
   ```
   kubectl apply -f k8s/
   ```
3. The CronJob runs every 4 hours (`0 */4 * * *`, 6 runs/day). To
   populate data immediately instead of waiting on the schedule:
   ```
   kubectl create job --from=cronjob/system-info-collector manual-test-1 -n sre-lab
   ```
4. Get the LoadBalancer IP assigned by MetalLB for `webapp-service`
   (currently `192.168.40.156` on my cluster):
   ```
   kubectl get svc -n sre-lab
   ```
5. Visit `http://192.168.40.156` in a normal browser — no port-forwarding
   or in-cluster access required.

   **Note:** this is a private IP on my home network, reachable only
   while my homelab is powered on and you're on the same network (e.g.
   during a live screen-share). It is not reachable from the public
   internet. See "Reproducing this on a different cluster" below for
   how to run this independently.

## Architecture

- **Web app** (`webapp-service`) — reads the latest system info snapshot
  and the CronJob's last run time from Redis and displays them on a
  simple dashboard. Runs from `pobour/sre-app:v1`.
- **CronJob** — runs every 4 hours (`0 */4 * * *`), gathers system
  metrics (CPU, memory, disk, load average, uptime), and writes them to
  Redis along with a timestamp. Uses the same `pobour/sre-app:v1` image
  as the web app, with a different entrypoint command — one image, two
  roles.
- **Redis** — backend data store shared between the CronJob and the web
  app, exposed internally via a `ClusterIP` Service on port 6379.
- **MetalLB** — provides a real LoadBalancer IP on the local subnet
  (`192.168.40.0/24`), so `webapp-service` is reachable directly by IP
  from any browser on the network — no NodePort or port-forwarding
  needed.
- **HorizontalPodAutoscaler** — targets the web app Deployment, scaling
  from 2 up to 10 replicas at 70% average CPU utilization, backed by a
  real `metrics-server` install (`kubectl top nodes` confirmed working).
  Web app resource requests/limits: `cpu: 100m/200m`,
  `memory: 128Mi/256Mi`.

## Architecture trade-offs

- **LoadBalancer (MetalLB) over NodePort/Ingress**: since MetalLB was
  already operational on this cluster, a `LoadBalancer` Service gives a
  clean, real IP on the local network — closer to how this would work in
  a cloud environment (where `LoadBalancer` provisions a real external
  IP) than a NodePort, which requires knowing a node's address and an
  arbitrary high port.
- **Docker Hub over a self-hosted registry**: my cluster is multi-node,
  so images built on one machine aren't automatically visible to every
  node. Rather than standing up and maintaining a local registry (with
  the added step of marking it "insecure" on every node), I pushed the
  image to Docker Hub (`pobour/sre-app:v1`), which every node can pull
  from directly with no extra configuration. Simpler for this exercise,
  though a private registry would be the better choice for anything
  containing proprietary code.
- **One shared image for both web app and CronJob**: rather than
  building and publishing two separate images, both the web app and the
  CronJob run from `pobour/sre-app:v1`, with the CronJob overriding the
  container's entrypoint command to run the collector script instead of
  the web server. This keeps the build/publish surface to a single
  artifact and avoids version drift between the two components.
- **CronJob every 4 hours over a tighter interval**: satisfies "several
  times a day" (6 runs/day) without generating excessive load or noise
  for what's ultimately a lightweight system-info snapshot.
- **Redis with ephemeral storage, no PVC**: the app only ever needs the
  *latest* snapshot plus the last run time, not historical data. If the
  Redis pod restarts, the next CronJob run repopulates it within minutes
  — there's no meaningful data loss risk for this use case, so I chose
  not to add PVC complexity that wouldn't change the app's actual
  behavior. I'd reconsider this if the app needed to retain history.
- **HPA on CPU utilization**: the standard, simplest scaling signal,
  paired with real resource requests on the web app Deployment (required
  for the HPA to calculate utilization %). Verified with `metrics-server`
  actually reporting live metrics rather than just applying the YAML and
  assuming it works.

## Proving the scaling requirement

Rather than just showing the HPA YAML, I generated real load against the
web app's Service using a throwaway `busybox` pod running a tight `wget`
loop, and watched CPU utilization climb well past the 70% target and
replicas scale up from the baseline of 2:

```
NAME         REFERENCE           TARGETS         MINPODS   MAXPODS   REPLICAS   AGE
webapp-hpa   Deployment/webapp   cpu: 1%/70%     2         10        2          44h
webapp-hpa   Deployment/webapp   cpu: 67%/70%    2         10        2          44h
webapp-hpa   Deployment/webapp   cpu: 165%/70%   2         10        2          44h
webapp-hpa   Deployment/webapp   cpu: 163%/70%   2         10        4          44h
```

CPU utilization crossed the 70% target (peaking at 165%), and the HPA
responded by scaling the Deployment from 2 to 4 replicas.

## The "I completed the assignment" comment

Placed as a header comment at the top of `app/app.py`:
`# I completed the assignment`

## Difficulties / notes

- **HPA metrics pipeline**: had to confirm `metrics-server` was actually
  active on the K3s cluster and that the web app Deployment had explicit
  CPU resource requests (`100m`) set — without both of these, the HPA
  can't calculate a utilization percentage at all, and it silently shows
  no useful data rather than erroring clearly.
- **Service discovery between components**: rather than hardcoding pod
  IPs (which change on every restart), configured the CronJob and Flask
  app to reach Redis via Kubernetes' internal DNS
  (`redis-service.sre-lab.svc.cluster.local`), so the connection stays
  stable regardless of which node or IP the Redis pod lands on.

## Reproducing this on a different cluster

The `webapp-service` Service is `type: LoadBalancer`, provisioned by
MetalLB on my home network's subnet (`192.168.40.0/24`). This works
cleanly in my environment, but a `LoadBalancer` Service will stay stuck
in `Pending` on any cluster that doesn't have a compatible load balancer
controller (e.g. a plain `kind`/`minikube` cluster, or a different
homelab without MetalLB configured).

To reproduce this on another cluster without MetalLB, either:

- Change the Service type to `NodePort` and access it via
  `http://<any-node-ip>:<nodePort>`, or
- Port-forward directly, which works on any cluster regardless of load
  balancer setup:
  ```
  kubectl port-forward svc/webapp-service 8080:80 -n sre-lab
  ```
  then visit `http://localhost:8080`

## AI usage disclosure

I used an AI assistant (Claude) to help design the architecture, generate
initial application code and Kubernetes manifests, and think through
trade-offs (registry strategy for a multi-node cluster, Redis persistence
approach, exposure method given MetalLB's availability). Prompts used are
listed in `AI_PROMPTS.md`. I adapted the generated code/config to my own
cluster's actual state (MetalLB, metrics-server, Docker Hub), tested it,
and I'm prepared to explain any part of it in detail.
