# Retail Store GitOps (`retail-store-gitops`)

Declarative cluster state, **ArgoCD App-of-Apps**, **AWS Load Balancer Controller**, Helm charts, and **Prometheus + Grafana** observability for the **Retail Store DevSecOps** platform.

## Directory Structure

```text
.
├── .github/workflows/
│   └── gitops-validate.yml              # Helm lint + template + Trivy K8s security gate
├── argocd/
│   ├── root-app.yaml                    # App-of-Apps bootstrap (sync-waves 1 -> 3)
│   ├── projects/                        # ArgoCD AppProject RBAC isolation
│   ├── platform/                        # Wave 1: AWS LBC, Wave 2: Monitoring, Wave 3: Dashboards & Ingress
│   └── apps/                            # Wave 3: 5 Retail Store microservices
├── charts/                              # Microservice Helm charts (supporting @sha256 digests)
├── environments/dev/                    # Dev overrides & CI-managed immutable image digests
└── platform/
    ├── aws-load-balancer-controller/    # IRSA-wired ALB controller values
    ├── argocd/                          # Shared ALB IngressGroup rule for /argocd
    └── monitoring/                      # kube-prometheus-stack, ServiceMonitors, Alerts & Grafana Dashboard
```

## Shared ALB IngressGroup Routes

1 single internet-facing AWS ALB (`group.name: retail-store`) serves the entire platform:
- `/grafana*` (Order `10`) → Grafana Observability UI
- `/argocd*` (Order `20`) → ArgoCD GitOps UI
- `/*` (Order `100`) → Retail Store `ui`

## Related Repositories

- **[`retail-store-sample-app`](https://github.com/retail-store-devsecops/retail-store-sample-app)** — Application monorepo & CI pipelines
- **[`retail-store-infra`](https://github.com/retail-store-devsecops/retail-store-infra)** — Terraform AWS & EKS infrastructure
