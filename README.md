# Kubernetes Homelab on AWS

A self-managed Kubernetes cluster (kubeadm) on AWS EC2, run like a small production system:
GitOps deployments, monitoring and alerting, database backups to S3, CI checks on every change,
and written incident reports.

The AWS servers and firewall rules are managed in a companion Terraform repository (`terraform-homelab`).

## What it shows

| Area | What is in this repo |
|---|---|
| **Cluster** | kubeadm, Kubernetes v1.37, containerd, Flannel networking; control plane, application worker and dedicated monitoring worker |
| **Applications** | [`support-desk`](apps/support-desk) (web app + PostgreSQL) and [`hello-web`](apps/hello-web) (Nginx), managed with Kustomize |
| **Zero-downtime releases** | Rolling updates (`maxUnavailable: 0`), startup, readiness and liveness checks, image pinned by digest |
| **Pod security** | Non-root user, no privilege escalation, all Linux capabilities dropped, no service-account token mounted |
| **GitOps** | [Flux](infrastructure/flux) deploys `support-desk` from `main`; the app's CI opens a deployment PR with the new image digest |
| **Storage** | AWS EBS CSI driver, encrypted gp3 [StorageClass](infrastructure/storage/ebs-gp3.yaml) with `Retain` policy |
| **Backups** | Nightly [CronJob](apps/postgres/backup/cronjob.yaml): `pg_dump`, archive check, upload to S3 (7-day retention) |
| **Monitoring** | kube-prometheus-stack, Grafana [dashboard as code](infrastructure/monitoring/dashboards), [alert rules](infrastructure/monitoring/alerts) routed to separate Telegram groups for app and database |
| **CI** | [GitHub Actions](.github/workflows/validate-support-desk.yaml) renders every app with Kustomize and validates it with kubeconform |
| **Kubernetes basics** | [Exercises](exercises): RBAC, Secrets, resource requests, PV/PVC |

## Architecture

```mermaid
flowchart LR
  dev[Developer] -->|PR| app[support-desk repo]
  app -->|CI: build + push image| ghcr[(GHCR)]
  app -->|opens deployment PR| repo[kubernetes-homelab repo]
  repo -->|Flux pulls main| cp

  subgraph AWS["AWS eu-north-1 (EC2)"]
    cp[Control plane<br/>Flux, EBS CSI controller]
    w1[Worker: apps<br/>support-desk, hello-web, PostgreSQL]
    w2[Worker: monitoring<br/>Prometheus, Grafana, Alertmanager]
  end

  w1 -->|EBS gp3 volume| ebs[(EBS)]
  cp -->|nightly pg_dump| s3[(S3 backups)]
  w2 -->|alerts| tg[Telegram]
```

More detail: [docs/architecture.md](docs/architecture.md).

## Incident reports

Failures caused on purpose, then diagnosed, fixed and written up:

| # | Incident | What it teaches |
|---|---|---|
| 001 | [Service selector mismatch](docs/incidents/001-service-selector.md) | Service with no endpoints |
| 002 | [Invalid image](docs/incidents/002-invalid-image.md) | `ImagePullBackOff` during a rollout |
| 003 | [Readiness probe returns 404](docs/incidents/003-readiness-probe.md) | Why a bad rollout doesn't take the old Pods down |
| 004 | [Cordoned worker](docs/incidents/004-cordoned-worker.md) | Scheduling with no available node |

## Runbooks

- [Support Desk release and rollback](docs/support-desk-deployment.md)
- [PostgreSQL backup and recovery](docs/backup-recovery.md)
- [Troubleshooting](docs/troubleshooting.md)

## Repository layout

```text
apps/              Kustomize apps: support-desk, postgres (+ backup), hello-web
infrastructure/    Flux, EBS CSI, StorageClass, metrics-server, monitoring stack
exercises/         RBAC, Secrets, scheduling, storage practice manifests
docs/              Architecture, runbooks, incident reports
.github/workflows/ Manifest validation in CI
```

## Run the checks locally

```bash
for app in apps/*/; do
  kustomize build "$app" | kubeconform -strict -summary -kubernetes-version 1.37.0
done
```

## Known limitations and next steps

Honest list. These are what I'd fix next:

- Single control plane in one Availability Zone: no high availability.
- Flux manages only `support-desk`; the other apps and the monitoring stack are applied by hand, and pruning is off.
- Secrets are created by hand outside Git; next step is SOPS or Sealed Secrets.
- The backup job uses the control-plane node's IAM role; next step is a dedicated, narrowly scoped credential.
- Some workloads are pinned to node hostnames instead of node labels.
