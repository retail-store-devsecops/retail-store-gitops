# Retail Store GitOps (`retail-store-gitops`)

Declarative Kubernetes state, **ArgoCD App-of-Apps**, **Helm charts**, **External Secrets Operator**, **Tailscale zero-trust ingress**, and **Prometheus + Grafana** observability for the **[Retail Store DevSecOps](https://github.com/retail-store-devsecops)** platform on Amazon EKS.

![ArgoCD](https://img.shields.io/badge/ArgoCD-App--of--Apps_(13_Apps)-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-Charts_1.6.3-0F1689?style=flat-square&logo=helm&logoColor=white)
![External Secrets](https://img.shields.io/badge/External_Secrets-v2.15.0-00B388?style=flat-square)
![Tailscale](https://img.shields.io/badge/Tailscale_Operator-Zero--Trust-242424?style=flat-square&logo=tailscale&logoColor=white)
![Prometheus](https://img.shields.io/badge/kube--prometheus--stack-96.2.1-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Trivy](https://img.shields.io/badge/Trivy-0_Exceptions-1904DA?style=flat-square&logo=aquasecurity&logoColor=white)

Part of the three-repository DevSecOps platform:
1. **[`retail-store-sample-app`](https://github.com/retail-store-devsecops/retail-store-sample-app)** — Microservices source code, Dockerfiles, and CI pipelines (pushes immutable `@sha256` digests here).
2. **[`retail-store-infra`](https://github.com/retail-store-devsecops/retail-store-infra)** — Terraform AWS infrastructure (3-tier VPC, EKS `1.36`, RDS MySQL/PostgreSQL, ECR, IAM OIDC/IRSA).
3. **[`retail-store-gitops`](https://github.com/retail-store-devsecops/retail-store-gitops)** *(this repo)* — Single source of truth for everything reconciled onto EKS.

---

## Runtime Topology & Access Model

<p align="center">
  <img src="https://raw.githubusercontent.com/retail-store-devsecops/.github/main/assets/aws-eks-architecture.png" alt="Retail Store DevSecOps AWS EKS and VPC Infrastructure Architecture" width="100%" />
</p>

### 1 Public ALB + Private Zero-Trust Admin Access
Instead of exposing ArgoCD and Grafana on public load balancers:

| Endpoint | Exposure | Ingress Class | Backing Service | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **`http://<alb-dns>/`** | **Public** (1x AWS ALB) | `alb` | `retail-store/ui` (`:80` → `:8080`) | `internet-facing`, `target-type: ip`, `group.name: retail-store`, health check `/actuator/health` |
| **`https://argocd.<your-tailnet>.ts.net`** | **Private** (Tailscale VPN only) | `tailscale` | `argocd/argocd-server` (`:80`) | WireGuard-encrypted with automatic ACME TLS cert |
| **`https://grafana.<your-tailnet>.ts.net`** | **Private** (Tailscale VPN only) | `tailscale` | `monitoring/kube-prometheus-stack-grafana` | WireGuard-encrypted with automatic ACME TLS cert |

> All backend microservices (`catalog`, `cart-carts`, `checkout`, `orders`) have **no Ingress** and are reachable strictly inside the cluster via `<service>.retail-store.svc.cluster.local:80`.

---

## ArgoCD App-of-Apps & Sync Waves (`argocd/`)

Applying [`argocd/root-app.yaml`](argocd/root-app.yaml) reconciles **13 Applications** in dependency order using ArgoCD sync waves:

| Sync Wave | ArgoCD Application | Source / Chart Version | Namespace | Purpose |
| :---: | :--- | :--- | :--- | :--- |
| **Root** | `retail-store-root` | `argocd/` (recursive) | `argocd` | Bootstraps & prunes all child apps (`exclude: root-app.yaml`) |
| **0** | `external-secrets` | `external-secrets` `2.15.0` | `external-secrets` | Installs ESO CRDs & controller wired to AWS Secrets Manager via IRSA |
| **1** | `external-secrets-config` | `platform/external-secrets/config` | `external-secrets` | `ClusterSecretStore/aws-secrets-manager` + `ExternalSecret/tailscale-operator-oauth` (`external-secrets.io/v1`, `1h` refresh) |
| **1** | `aws-load-balancer-controller` | `aws-load-balancer-controller` `3.7.1` | `kube-system` | Provisions the single public ALB (`2` replicas, IRSA). Uses `selfHeal: false` + `ignoreDifferences` + `RespectIgnoreDifferences=true` to avoid Helm `genCA` webhook TLS rotation loops |
| **1** | `tailscale-operator` | `tailscale-operator` `1.106.5` | `tailscale` | Hostname `retail-store-eks-operator`; reads `Secret/operator-oauth` synced by ESO |
| **2** | `monitoring-stack` | `kube-prometheus-stack` `96.2.1` | `monitoring` | Prometheus (`7d` retention, `10Gi gp3` PVC, cross-namespace discovery), Alertmanager, and Grafana with dashboard sidecar |
| **3** | `monitoring-resources` | `platform/monitoring/resources` | `monitoring` | `ServiceMonitor`s, Grafana dashboard & Prometheus alert rules |
| **3** | `argocd-ingress` | `platform/argocd` | `argocd` | Private Tailscale Ingress for `argocd-server` |
| **3** | `retail-store-ui`, `catalog`, `cart`, `checkout`, `orders` | `charts/*` `1.6.3` + `environments/dev/*-values.yaml` | `retail-store` | The 5 hardened microservices pinned by immutable `@sha256` digest |

---

## Directory Structure

```text
.
├── .github/workflows/
│   └── gitops-validate.yml                 # SHA-pinned Helm lint/template + Trivy K8s config gate
├── .trivyignore.yaml                       # Empty (0 misconfiguration exceptions)
├── argocd/
│   ├── root-app.yaml                       # App-of-Apps bootstrap manifest
│   ├── projects/retail-store-project.yaml  # ArgoCD AppProject isolation
│   ├── platform/                           # 7 platform Application manifests (waves 0 -> 3)
│   └── apps/                               # 5 microservice Application manifests (wave 3)
├── charts/                                 # Microservice Helm charts (v1.6.3, non-root, RO rootfs)
│   ├── ui/  catalog/  cart/  checkout/  orders/
├── environments/
│   ├── dev/                                # Dev overrides & CI-managed immutable image digests
│   └── prod/                               # Reserved for future prod promotion
└── platform/
    ├── argocd/ingress.yaml                 # Private Tailscale Ingress for ArgoCD
    ├── aws-load-balancer-controller/       # IRSA-annotated values for AWS LBC
    ├── external-secrets/                   # ESO values + ClusterSecretStore & ExternalSecret
    ├── monitoring/                         # kube-prometheus-stack values, ServiceMonitors, alerts & dashboard
    └── tailscale-operator/                 # Tailscale Operator configuration
```

---

## Secrets & Persistence Notes

- **Zero secrets committed to Git:**
  - **Tailscale OAuth:** Stored in AWS Secrets Manager (`retail-store/dev/tailscale-oauth`) and synced automatically into `tailscale/operator-oauth` by **External Secrets Operator** (`ClusterSecretStore/aws-secrets-manager` via IRSA).
  - **RDS Credentials (`catalog-db`, `orders-db`):** `environments/dev/{catalog,orders}-values.yaml` set `secret.create: false` so Kubernetes Secrets are provisioned out-of-band in `retail-store` from AWS Secrets Manager.
    - *Important quirk:* `catalog` uses `sethvargo/go-envconfig`, which expands `$` characters inside env vars. If AWS Secrets Manager generates a MySQL password containing `$`, create a dedicated least-privilege MySQL user (e.g., `catalog_app`) with an alphanumeric password for `catalog-db`.
  - **Grafana:** Configured with default dev password in `platform/monitoring/values.yaml`—replace with an `ExternalSecret` before any shared or production deployment.
- **Database endpoints:** `catalog` connects to RDS MySQL `8.0` (`:3306`) and `orders` connects to RDS PostgreSQL `16` (`:5432`). `cart` and `checkout` run `in-memory` in `dev` to stay Free-Tier friendly.
- **Container hardening:** All 5 Helm charts enforce `runAsNonRoot: true`, `runAsUser: 1000`, `readOnlyRootFilesystem: true`, and `capabilities.drop: [ALL]` (`NET_BIND_SERVICE` added on `ui`).

---

## Observability (`platform/monitoring/`)

- **`ServiceMonitor`s (`servicemonitors.yaml`):**
  - `retail-store-spring-services` → scrapes `/actuator/prometheus` on `ui`, `cart`, `orders`
  - `retail-store-metrics-services` → scrapes `/metrics` on `catalog`, `checkout`
- **Grafana Dashboard (`retail-store-dashboard.yaml`):**
  - *Retail Store - Microservices RED & Resource Overview* — Spring & Go request rates, HTTP 5xx error ratio, p95 latency, pod CPU, and pod memory working set.
- **Prometheus Alert Rules (`prometheus-rules.yaml` — `retail-store-alerts`):**
  - `RetailStoreHigh5xxErrorRate`
  - `RetailStoreCatalogHighErrorRate`
  - `RetailStorePodCrashLooping`

---

## Bootstrapping on a Fresh EKS Cluster

```bash
# 1. Store Tailscale OAuth client credentials in AWS Secrets Manager
aws secretsmanager create-secret \
  --name retail-store/dev/tailscale-oauth \
  --region eu-west-1 \
  --secret-string '{"client_id":"<id>","client_secret":"<secret>"}'

# 2. Ensure a default gp3 StorageClass exists (for Prometheus 10Gi PVC)
#    and create catalog-db / orders-db Secrets in namespace retail-store

# 3. Install ArgoCD via Helm (HTTP behind Tailscale TLS termination)
helm repo add argo https://argoproj.github.io/argo-helm && helm repo update
helm install argocd argo/argo-cd \
  --namespace argocd --create-namespace \
  --set server.extraArgs="{--insecure}"

# 4. Bootstrap App-of-Apps (reconciles all 13 apps across waves 0 -> 3)
kubectl apply -f argocd/root-app.yaml

# 5. Retrieve initial ArgoCD admin password
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath='{.data.password}' | base64 -d; echo
```

---

## CI Validation (`.github/workflows/gitops-validate.yml`)

Triggered on `push`/`pull_request` to `main` and `workflow_dispatch` (all actions pinned to 40-char commit SHAs):
1. Runs `helm lint` and `helm template` for all 5 microservice charts against `environments/dev/*-values.yaml`.
2. Runs **Trivy Kubernetes `config` scan**, uploading SARIF to GitHub Code Scanning.
3. Enforces a **blocking gate (`exit-code: "1"`)** on `HIGH`/`CRITICAL` misconfigurations—passing with **0 exceptions** in [`.trivyignore.yaml`](.trivyignore.yaml).

## Related Repositories

- **[`retail-store-sample-app`](https://github.com/retail-store-devsecops/retail-store-sample-app)** — Microservices source code & CI pipelines
- **[`retail-store-infra`](https://github.com/retail-store-devsecops/retail-store-infra)** — Terraform AWS & EKS infrastructure
