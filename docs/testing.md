# Testing & Validation Process

`lab-authentik` defines a 3-tier testing process for container and Kubernetes workloads, alongside validation tasks for OpenTofu deployments.

```text
┌─────────────────────────┐     ┌─────────────────────────┐     ┌─────────────────────────┐
│ Tier 1: Local Container │ ──> │ Tier 2: Podman Play     │ ──> │ Tier 3: K8s Cluster     │
│ Fast local prototyping  │     │ Validate K8s manifests  │     │ Live Helm verification  │
│ (compose.yml)           │     │ (podman play kube)      │     │ (helm install)          │
└─────────────────────────┘     └─────────────────────────┘     └─────────────────────────┘
```

---

## Tier 1: Local Container Validation (`compose.yml`)

The [`compose.yml`](../compose.yml) configuration runs Authentik `server`, `worker`, and `ghcr.io/joeckr/postgres` locally using Podman Compose:

```sh
# Start stack in detached mode
mise run compose
# or: podman compose up -d

# View container logs
mise run logs
# or: podman compose logs -f

# Verify connectivity
curl http://localhost:9000/-/health/ready/

# Stop stack
mise run down
# or: podman compose down
```

**What this verifies:**
- Unprivileged user execution without host root privileges.
- Authentik `server` and `worker` connected to rootless PostgreSQL.
- Unprivileged port binding on ports `9000` / `9443` and health check probes.

---

## Tier 2: Local Kubernetes Manifest Testing (`mise run play`)

Before deploying to an actual Kubernetes cluster, test the rendered Kubernetes manifests locally using Podman's built-in `play kube` feature:

```sh
# Render templates and play Kubernetes manifests locally
mise run play

# Teardown the played pods and resources
mise run play-d
```

**How `mise run play` works:**
1. Triggers the dependent task `mise run helm-t`, which executes:
   ```sh
   helm dependency build deploy/helm/
   helm template test deploy/helm/ > rendered.yaml
   ```
2. Executes `podman play kube rendered.yaml --publish-all`, which:
   - Reads the multi-document Kubernetes YAML (`Deployment`, `Service`, `ConfigMap`, `Secret`, `PersistentVolumeClaim` for Authentik and PostgreSQL).
   - Creates local Podman pods matching the Kubernetes workload specifications.
   - Applies the pods' `securityContext` (`runAsNonRoot: true`, capabilities drop, seccomp profile).

**Inspecting the local play deployment:**
```sh
# View running pods created by play kube
podman pod ps

# Verify service response
curl http://localhost:9000/-/health/ready/
```

**Teardown:**
```sh
mise run play-d
# or: podman play kube rendered.yaml --down
```

---

## Tier 3: Cluster Deployment & Testing on Kubernetes (`mise run helm-i`)

The final phase validates the workload on a live Talos / Kubernetes cluster, testing real-world Pod Security Admission (PSA) enforcement, Gateway API routing, Longhorn storage, and container startup under production constraints.

### 1. Cluster Prerequisites & Configuration

Ensure your `kubectl` context points to your Kubernetes cluster and the target namespace enforces `restricted` PSS:

```sh
kubectl config current-context
kubectl create namespace authentik
kubectl label namespace authentik \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/enforce-version=latest
```

### 2. Linting & Template Validation

```sh
mise run helm-l
mise run helm-t
```

### 3. Deploying to the Cluster

```sh
helm upgrade --install authentik deploy/helm/ \
  --namespace authentik \
  --set secret.data.AUTHENTIK_SECRET_KEY="$(openssl rand -base64 48)" \
  --set postgres.secret.data.POSTGRES_PASSWORD="$(openssl rand -base64 24)" \
  --set httpRoute.hostnames[0]="authentik.joeckr.dev"
```

### 4. Verifying PSS Compliance & Health

```sh
kubectl -n authentik get pods,pvc,httproute
kubectl -n authentik describe pods -l app.kubernetes.io/part-of=lab-authentik
kubectl -n authentik logs -l app.kubernetes.io/component=server -f
```

> [!TIP]
> If your namespace enforces the `restricted` Pod Security Standard and there are non-compliant settings, `kubectl describe pod` will show warning events from the `pod-security` admission controller.

Verify service access via port-forwarding:
```sh
kubectl -n authentik port-forward svc/authentik-lab-authentik-server 9000:9000
curl http://localhost:9000/-/health/ready/
```

### 5. Uninstalling from the Cluster

```sh
helm -n authentik uninstall authentik
```

---

## OpenTofu & Ansible Validation (`deploy/tofu/proxmox-lxc/`)

Before applying infrastructure changes to Proxmox VE, validate formatting, syntax, linting, and execution plans:

```sh
mise run tofu-fmt
mise run tofu-init
mise run tofu-validate
mise run tofu-plan
mise run hk
```
