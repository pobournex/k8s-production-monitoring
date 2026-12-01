# Production Monitoring and Incident Response on K3s

Production monitoring and alerting for a live, public finance web app that I built and run, plus a Kubernetes copy of it on a 3-node K3s homelab cluster: external uptime checks, Prometheus metrics, Grafana dashboards, and alerts that page through PagerDuty or post to Discord. Built over four days in September 2026, with every incident and fix written down.

> **Status.** Alerting and paging were tested end to end, and PagerDuty delivered push and SMS pages during its trial period. The trial has ended, so PagerDuty paging is not running permanently. Items I have not built are listed at the bottom.

## Architecture

```mermaid
flowchart LR
    UR["UptimeRobot<br/>5-min checks, 4 public URLs"] --> GF["Mail filter<br/>(DOWN / UP subjects)"] --> PD["PagerDuty<br/>push + SMS, auto-resolve"]
    PROD["Production app container<br/>Apache, MariaDB, 3 exporters"] --> P["Prometheus<br/>10Gi PVC, 15-day retention"]
    LAB["K8s lab copy of the app<br/>2 pods + MariaDB"] --> P
    P --> G["Grafana<br/>app overview + production boards"]
    P --> AM["Alertmanager<br/>2 replicas, routes by severity"]
    AM -- "critical, team=app" --> PD
    AM -- "all alerts, incl. warnings" --> D["Discord #alerts"]
```

- **Production** runs in a Proxmox LXC (Apache, PHP, MariaDB) behind a Cloudflare Tunnel. It is the source of truth and holds all real user data.
- **The Kubernetes copy** is the same app rebuilt as manifests, used as a monitoring and performance lab. It has no real users and holds only the schema.
- **Monitoring stack:** kube-prometheus-stack 82.2.0 (Helm), Prometheus and Alertmanager on persistent volumes pinned to worker nodes.

## What is monitored

| Layer | Source | Gives |
| --- | --- | --- |
| Public availability | UptimeRobot, 5-minute checks on 4 URLs | Outside-in view; catches a dead cluster that in-cluster tools cannot report |
| Production host | node exporter (9100) | CPU, memory, disk, network |
| Production web server | Apache exporter (9117) with mod_status | Requests, busy/idle workers, bytes sent |
| Production network path | Cloudflare tunnel metrics (2000) | Real visitor requests, status codes, HA connections (4 = healthy, 0 = site down) |
| Kubernetes lab app | kube-state-metrics, cAdvisor | Ready pods, restarts, failed jobs, CPU, memory, network |
| Ingress | ingress-nginx metrics + ServiceMonitor | Request, error and latency data |
| Database backups | last-success timestamp metric | Alert if no successful backup in 26 hours, or the metric is missing |

Dashboards: an **App Overview** board with a namespace dropdown (Pods Ready, Restarts 1h, Failed Jobs, time since last health check, CPU/memory/network per pod) and a **Production** board for the real app.

## Alert rules

18 rules in three `PrometheusRule` objects (label `release: monitoring` so Prometheus picks them up). All are in [`alerting/`](alerting/).

**Lab app on Kubernetes** ([`app-rules.yaml`](alerting/app-rules.yaml))

| Alert | Fires when | For | Severity |
| --- | --- | --- | --- |
| AppDown | 0 ready app pods | 2m | critical |
| AppCrashLooping | more than 3 restarts in 15m | 5m | critical |
| AppHealthCheckStale | no successful health check in 15m | 5m | critical |
| AppDegraded | fewer than 2 ready pods | 5m | warning |
| AppHealthCheckFailed | any failed health-check job | 1m | warning |
| AppMemoryNearLimit | pod above 90% of its memory limit | 10m | warning |

**Production host** ([`app-prod-rules.yaml`](alerting/app-prod-rules.yaml))

| Alert | Fires when | For | Severity |
| --- | --- | --- | --- |
| AppProdHostUnreachable | all production exporters down | 3m | critical |
| AppProdTunnelDown | tunnel has 0 connections | 2m | critical |
| AppProdApacheDown | Apache exporter reports down | 2m | critical |
| AppProd5xxSpike | more than 10 5xx responses in 10m | 2m | critical |
| AppProdDiskCritical | root disk above 95% | 5m | critical |
| AppProdMemoryCritical | available memory below 5% | 5m | critical |
| AppProdTunnelDegraded | fewer than 2 tunnel connections | 10m | warning |
| AppProd5xxErrors | more than 3 5xx responses in 10m | 5m | warning |
| AppProdDiskHigh | root disk above 85% | 15m | warning |
| AppProdMemoryLow | available memory below 15% | 10m | warning |
| AppProdExporterDown | any single exporter unreachable | 5m | warning |

**Backups** ([`app-backup-rules.yaml`](alerting/app-backup-rules.yaml))

| Alert | Fires when | For | Severity |
| --- | --- | --- | --- |
| AppProdBackupStale | no successful database backup in 26h, or metric absent | 15m | warning |

Each tier has a warning that fires early and a critical that fires later (disk, memory, 5xx, tunnel), so there is time to act before a page.

## Routing

- `severity=critical` and `team=app` go to **PagerDuty** (Events API v2), then continue to Discord.
- Everything else, warnings included, goes to **Discord**.
- A critical alert **inhibits** the matching warning, so one problem does not page twice.
- `Watchdog` and `InfoInhibitor` go to a null receiver. K3s in-process components (controller manager, scheduler, proxy, etcd) are disabled in the chart so they do not fire permanent false alerts.
- Keys live in a Kubernetes Secret entered at a hidden prompt, never in the repo.

**External uptime to paging.** UptimeRobot's free plan cannot call PagerDuty directly, so alerts travel by email: UptimeRobot → mail filter → PagerDuty email integration. Rule 1 triggers on a subject containing `DOWN`, rule 2 resolves on `UP`, and the alert key is a regex capture of the monitor name so the UP mail closes the matching DOWN incident. Unmatched mail creates a generic alert, so nothing is silently dropped.

**Test:** an alert fired by hand from inside Alertmanager produced a PagerDuty SMS and a Discord message.

```bash
kubectl -n monitoring exec alertmanager-<release>-alertmanager-0 -c alertmanager -- \
  amtool alert add TestPage severity=critical team=app \
  --annotation=summary="Test page" --alertmanager.url=http://localhost:9093
```

## Incidents and what I learned

**1. Both worker nodes NotReady for about 3 days.** A planned shutdown left the K3s workers down, and the monitoring stack stopped with them because its pods lived on those workers. The Grafana replacement stayed Pending because its `local-path` volume was tied to the dead node, and Prometheus had no persistent volume, so its history was wiped on each restart.
*Fix:* brought the nodes back, added DHCP reservations (they had returned on new IPs), and moved Prometheus and Alertmanager onto persistent volumes pinned to the workers.
*Lesson:* `local-path` ties data to one node; replicated storage is the long-term fix.

**2. The lab app returned 502 and nobody noticed.** The Cloudflare tunnel still pointed at an old ingress IP, and the hostname had no uptime monitor.
*Fix:* corrected the tunnel route, pinned the ingress LoadBalancer IP, enabled ingress metrics, and added the hostname to UptimeRobot.
*Lesson:* every public hostname needs an uptime check.

**3. Certificate stuck for 10 days (HTTP-01).** The domain sits behind a Cloudflare Tunnel, which was also broken, so the Let's Encrypt HTTP-01 challenge could not complete.
*Fix:* switched to a DNS-01 ClusterIssuer using a scoped Cloudflare API token; the certificate issued in under 2 minutes and renews automatically.

**4. Login page showed a PHP fatal error with a normal 200/302.** The lab container had no database and the config fell back to `localhost`; the error also leaked a DB username and file paths.
*Fix:* a MariaDB StatefulSet with its own Secret, config read from environment variables, and credentials removed from the image and the Deployment.
*Lesson:* a 200 or 302 does not mean "working". Use a keyword check.

**5. A single bad field blocked the Alertmanager config.** The Prometheus operator rejected `webhook_url_file` for Discord, which also stopped the Secret from mounting.
*Fix:* injected the webhook URL from the Secret at deploy time into a temporary file, applied it, and shredded the file.
*Lesson:* when a Secret does not mount, read the operator logs first.

## Other lessons

- IP addresses drift after reboots: reserve or pin everything something depends on.
- Four tunnel connections protect the network path, but a single origin server is still a single point of failure.
- Secrets leak through convenience (plain env vars, config baked into an image). Use hidden prompts, Secrets and `.dockerignore` by default.

## Not built yet

I have not done these, and they are not claimed above:

- A MariaDB exporter, per-VM Proxmox metrics, and Apache logs in Loki
- SLOs and burn-rate alerts
- A GitOps pipeline for the lab app (it is applied by hand today)
- Replicated storage
- Alert thresholds tuned against real baselines (the values above are first-pass defaults)

## Repository layout

```
alerting/    PrometheusRule files (18 alerts) and an example Alertmanager config
config/      Helm values for persistent storage, and the health-check CronJob
scrape/      additional scrape config for the production exporters
dashboards/  Grafana dashboard JSON (to add)
docs/        screenshots, runbook notes
```

All names, domains and addresses in this repo are placeholders. Real keys and webhook URLs are never committed.
