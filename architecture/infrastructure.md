# Infrastructure & Deployment

The infrastructure is **Kubernetes‑based** with a **GitOps** workflow.

## 5.1 Cluster Setup

| Provider    | Tool                   | Version |
| ----------- | ---------------------- | ------- | ------------------- |
| GKE (GCP)   | GKE Autopilot          | —       |
| EKS (AWS)   | EKS Managed Node Group | —       |
| AKS (Azure) | AKS                    | —       |
| On‑prem     | K3s                    | 1.30.x  | Lightweight cluster |

## 5.2 GitOps Pipeline

- **Repository** – `infra/` with Helm charts & Kustomize overlays.
- **CD** – FluxCD or ArgoCD watches `main` branch.
- **Secrets** – Vault + CSI driver for K8s Secrets.

### FluxCD Example

```yaml
apiVersion: flux.weave.works/v1beta1
kind: HelmRelease
metadata:
    name: auth-service
spec:
    chart:
        spec:
            chart: auth-service
            version: "1.0.0"
    values:
        image:
            repository: ghcr.io/org/auth-service
            tag: "{{ .Release.ImageTag }}"
```

## 5.3 Networking

| Layer            | Tool                             | Notes                          |
| ---------------- | -------------------------------- | ------------------------------ |
| **Ingress**      | Nginx Ingress Controller         | TLS via cert‑manager           |
| **DNS**          | ExternalDNS + Route53/Cloudflare | Auto‑record creation           |
| **Service Mesh** | Istio (optional)                 | Traffic shaping, observability |
| **Firewall**     | Cloud Armor (GCP)                | IP whitelisting                |

## 5.4 CI/CD

| Stage   | Action               | Tool                            |
| ------- | -------------------- | ------------------------------- |
| Build   | Docker images        | Dockerfile                      |
| Push    | Container registry   | GitHub Container Registry / GCR |
| Deploy  | Helm release         | FluxCD / ArgoCD                 |
| Test    | Jest, Cypress        | GitHub Actions                  |
| Monitor | Prometheus + Grafana | Alertmanager                    |

## 5.5 Cost Optimization

- **Auto‑scaling** via HPA with custom metrics (Prometheus).
- **Spot Instances** for dev/test workloads.
- **Cold‑start** mitigation via serverless functions (Vercel Edge) for UI.

## 5.6 Disaster Recovery

- **Backup** – Regular snapshots stored in separate region.
- **Failover** – Multi‑AZ PostgreSQL (Aurora) or Cloud SQL.
- **Chaos Engineering** – LitmusChaos to simulate node failures.
