# Retail Store GitOps (`retail-store-gitops`)

Declarative cluster state, Helm charts, ArgoCD configurations, and observability stack (**Prometheus & Grafana**) for the **Retail Store DevSecOps** platform.

## Directory Structure

```text
.
├── argocd/
│   ├── apps/               # ArgoCD Applications / ApplicationSets for the Retail Store microservices
│   └── platform/           # ArgoCD Applications for cluster add-ons (Ingress, Monitoring)
├── charts/                 # Helm charts for each microservice
│   ├── ui/
│   ├── catalog/
│   ├── cart/
│   ├── checkout/
│   └── orders/
├── environments/           # Environment-specific Helm values (image tags auto-updated by CI)
│   ├── dev/
│   └── prod/
└── platform/               # Platform & observability configurations
    ├── ingress-nginx/      # Cluster ingress controller values
    └── monitoring/         # kube-prometheus-stack, ServiceMonitors & Grafana dashboards
```

## Related Repositories

- **[`retail-store-sample-app`](https://github.com/retail-store-devsecops/retail-store-sample-app)** — Application monorepo & CI pipelines
- **[`retail-store-infra`](https://github.com/retail-store-devsecops/retail-store-infra)** — Terraform AWS & EKS infrastructure
