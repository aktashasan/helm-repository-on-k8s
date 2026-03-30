# Self-Hosted Helm Chart Repository on Kubernetes

> A production-ready, self-hosted Helm chart repository running on Kubernetes with **Nginx**, designed for air-gapped / offline environments, internal mirroring, or private chart hosting.

[![Kubernetes](https://img.shields.io/badge/Kubernetes-1.26+-326CE5?logo=kubernetes)](https://kubernetes.io)
[![Helm](https://img.shields.io/badge/Helm-3.0+-0F1689?logo=helm)](https://helm.sh)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## Why Self-Host a Helm Repository?

| Problem | Solution |
|---|---|
| **Air-gapped environments** — no internet access for `helm repo add https://charts.bitnami.com/bitnami` | Host your own mirror inside the cluster |
| **Private charts** — company-internal Helm charts that shouldn't be on a public registry | Serve them from this repo without ChartMuseum or Harbor overhead |
| **Dependency pinning** — external chart registries change/deprecate versions | Pin the exact versions you've tested by mirroring them |
| **Compliance** — auditing requires all artifacts (charts + images) to be hosted internally | Full control over chart storage and access logs |

This setup uses:
- **Nginx** as a static file server (lighter than ChartMuseum, Harbor's chart module, or GitLab Package Registry)
- **ConfigMap** to inject `index.yaml` — no persistent volume needed for small repos
- **Hardened security context** — `runAsNonRoot`, `readOnlyRootFilesystem`, dropped capabilities

---

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                Kubernetes Cluster                   │
│                 (Namespace: YOUR_NAMESPACE)         │
│                                                     │
│   ┌──────────────┐         ┌──────────────┐        │
│   │   ConfigMap  │────────▶│   Nginx Pod  │        │
│   │ (index.yaml) │         │   (replica=2) │        │
│   └──────────────┘         └──────┬───────┘        │
│                                   │                 │
│                            ┌──────▼───────┐         │
│                            │   Service    │         │
│                            │ (LoadBalancer│         │
│                            │  or Ingress) │         │
│                            └──────────────┘         │
└─────────────────────────────────────────────────────┘
         │
         │ helm repo add YOUR_REPO_NAME http://...
         ▼
┌─────────────────┐
│  Helm Client    │
│  (dev machine)  │
└─────────────────┘
```

---

## Quick Start

### 1. Prepare your `index.yaml`

Generate it from your `.tgz` chart files:

```bash
# Package your charts
helm package ./my-chart

# Generate index.yaml
helm repo index . --url http://YOUR_HELM_REPO_HOST/YOUR_REPO_NAME

# Verify
cat index.yaml
```

Or use the example:

```bash
cp index.yaml.example index.yaml
# Edit index.yaml — replace YOUR_* placeholders
```

### 2. Deploy to Kubernetes

```bash
# Create namespace
kubectl create namespace YOUR_NAMESPACE

# Create ConfigMap from index.yaml
kubectl create configmap helm-repo-index \
  --from-file=index.yaml=./index.yaml \
  -n YOUR_NAMESPACE

# Apply manifests
kubectl apply -f helm-repo-manifests.yaml

# Check rollout
kubectl rollout status deployment/helm-repo -n YOUR_NAMESPACE
```

### 3. Add the repository to Helm

```bash
# Get the LoadBalancer external IP (or Ingress hostname)
kubectl get svc helm-repo -n YOUR_NAMESPACE

# Add to Helm
helm repo add YOUR_REPO_NAME http://YOUR_HELM_REPO_HOST/YOUR_REPO_NAME

# Update
helm repo update

# Search
helm search repo YOUR_REPO_NAME/
```

---

## Configuration

| Placeholder | Description | Example |
|---|---|---|
| `YOUR_NAMESPACE` | Kubernetes namespace | `helm-repo`, `bitnami`, `charts` |
| `YOUR_REPO_NAME` | Repository name in Helm client | `mycompany`, `internal`, `bitnami-mirror` |
| `YOUR_HELM_REPO_HOST` | External hostname or IP | `charts.company.com`, `10.0.0.100` |
| `YOUR_REGISTRY` | Container image registry | `harbor.company.com/library`, `docker.io/bitnami` |

---

## Air-Gapped / Offline Setup

For environments with no internet access:

1. **Mirror Helm charts** on a machine with internet:

```bash
# Add upstream repo
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

# Pull charts
helm pull bitnami/postgresql --version 12.1.0
helm pull bitnami/redis --version 17.3.0
# ... (repeat for all charts you need)

# Generate index
helm repo index . --url http://YOUR_HELM_REPO_HOST/YOUR_REPO_NAME
```

2. **Transfer files** to air-gapped environment:
   - All `.tgz` files → upload to a file server / S3 / NFS (nginx will serve them)
   - `index.yaml` → create ConfigMap

3. **Serve `.tgz` files** (if not using ConfigMap for large repos):
   - Mount a PVC or NFS volume to nginx
   - Place `.tgz` files under `/data/charts/`
   - Update nginx config to serve `/YOUR_REPO_NAME/charts/*`

---

## Security

This manifest enforces a hardened security context:

```yaml
securityContext:
  runAsNonRoot: true               # Nginx runs as unprivileged user
  allowPrivilegeEscalation: false  # Cannot gain root via setuid
  readOnlyRootFilesystem: false    # Nginx needs /tmp writable (logs, temp files)
  capabilities:
    drop:
      - ALL                        # Drop all Linux capabilities
```

Additional hardening (optional):
- Enable **NetworkPolicy** to restrict ingress to specific namespaces
- Use **cert-manager** with an Ingress for TLS termination
- Integrate with an **identity provider** (OAuth2 proxy) for private chart access

---

## Project Structure

```
helm-repo-k8s/
├── helm-repo-manifests.yaml  # Namespace, Deployment, Service, ConfigMap
├── index.yaml.example        # Example Helm repository index file
└── README.md
```

---

## Updating the Repository

When you add new charts:

```bash
# 1. Package and re-index
helm package ./new-chart
helm repo index . --url http://YOUR_HELM_REPO_HOST/YOUR_REPO_NAME --merge index.yaml

# 2. Update ConfigMap
kubectl create configmap helm-repo-index \
  --from-file=index.yaml=./index.yaml \
  -n YOUR_NAMESPACE \
  --dry-run=client -o yaml | kubectl apply -f -

# 3. Force pod reload (ConfigMap updates don't auto-reload nginx)
kubectl rollout restart deployment/helm-repo -n YOUR_NAMESPACE

# 4. Update client
helm repo update
```

---

## Troubleshooting

| Issue | Solution |
|---|---|
| `helm repo add` fails with 404 | Check nginx logs: `kubectl logs -l app.kubernetes.io/name=helm-repo -n YOUR_NAMESPACE` |
| `index.yaml` not updating | ConfigMaps don't auto-reload — restart deployment or use a volume watcher |
| Charts `.tgz` files return 404 | Ensure `.tgz` URLs in `index.yaml` match the nginx `location` block |
| External IP pending | If on bare-metal, install MetalLB or switch `Service.type` to `ClusterIP` + Ingress |

---

## Alternatives

| Solution | When to use |
|---|---|
| **This repo (Nginx + ConfigMap)** | Small chart repos (<50 charts), simple air-gapped setups |
| **ChartMuseum** | Multi-tenancy, chart upload API, cloud storage backends |
| **Harbor** | Full registry (images + charts), RBAC, replication, vulnerability scanning |
| **GitLab Package Registry** | Already using GitLab, want chart versioning tied to Git tags |
| **Artifactory / Nexus** | Enterprise artifact management (not just Helm) |

---

## About

Built by a **CKA-certified DevOps Engineer** with experience in air-gapped Kubernetes deployments, internal artifact management, and security hardening.

This is part of a public portfolio demonstrating production-grade Kubernetes solutions. All configuration uses placeholder values (`YOUR_X`) — safe to commit.

---

*Questions? Open an issue or reach out on [LinkedIn](https://linkedin.com/in/YOUR_LINKEDIN_USERNAME).*
