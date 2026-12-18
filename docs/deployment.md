# Deployment Methods

`lab-authentik` keeps [`deploy/helm/`](../deploy/helm/) as the **single source of truth** for the Authentik workload (`server`, `worker`, and embedded `postgres` subchart), while organizing target-specific tooling under [`deploy/`](../deploy/) alongside a root [`compose.yml`](../compose.yml) for fast local iteration.

> **Note**: Authentik 2025.10+ removed Redis completely—caching, sessions, and worker queues run directly on PostgreSQL.

## Overview

| Method | Path | Target Environment |
|---|---|---|
| **Podman / Docker Compose** | [`compose.yml`](../compose.yml) | Local workstation / container runtime |
| **Helm Chart** | [`deploy/helm/`](../deploy/helm/) | Talos / Kubernetes clusters (and OCI chart source for Quadlet `.kube`) |
| **OpenTofu + Ansible (Proxmox LXC)** | [`deploy/tofu/proxmox/quadlets/`](../deploy/tofu/proxmox/quadlets/) | Self-contained, OCI-publishable Proxmox LXC module with bundled Ansible (`ansible/`) |
| **OpenTofu (Proxmox Native OCI)** | [`deploy/tofu/proxmox/oci/`](../deploy/tofu/proxmox/oci/) | Experimental Proxmox VE 9.1+ native OCI-to-LXC (single Authentik server container; requires external PostgreSQL) |

---

## 1. Local Container (`compose.yml`)

Use [`compose.yml`](../compose.yml) to run `dhi.io/postgres:18.7-debian13` alongside Authentik `server` (ports `9000` / `9443`) and `worker` locally:

```sh
# Start stack in detached mode
mise run compose

# Follow logs
mise run logs

# Stop and remove containers
mise run down
```

---

## 2. Talos Kubernetes via Helm (`deploy/helm/`)

The Helm chart under [`deploy/helm/`](../deploy/helm/) provides hardened defaults for Kubernetes clusters enforcing the `restricted` Pod Security Standard:

- **Authentik Server & Worker**: Runs `ghcr.io/goauthentik/server` (`2026.8.7`) as dedicated `server` and `worker` Deployments with health/readiness/startup probes.
- **Hardened DHI PostgreSQL Subchart (`oci://ghcr.io/joeckr/charts/postgres`)**: Declared as an OCI Helm dependency (`oci://ghcr.io/joeckr/charts`, `postgres` `0.1.0`), running `dhi.io/postgres:18.7-debian13` as UID/GID `70` under Restricted PSS (`readOnlyRootFilesystem: true`) with `/var/lib/postgresql` backed by a Longhorn PVC (`5Gi`, `ReadWriteOnce`). Disable with `postgres.enabled=false` to use an external PostgreSQL database (`externalPostgres.*`).
- **Longhorn Storage (`persistence.media` & `postgres`)**: Authentik `/media` PVC defaults to `storageClass: "longhorn"` (`ReadWriteMany`, `2Gi`) so `server` and `worker` can schedule across different Talos nodes. Switch to `ReadWriteOnce` for single-node clusters or disable `persistence.media.enabled` if not needed.
- **Traefik Kubernetes Gateway API + Cloudflare Tunnel (`HTTPRoute`)**: Exposes Authentik via a `gateway.networking.k8s.io/v1` `HTTPRoute` attached to your Traefik `Gateway` (`parentRefs`), with `AUTHENTIK_LISTEN__TRUSTED_PROXY_CIDRS` preconfigured so Authentik honors `X-Forwarded-Proto` and `X-Forwarded-For` headers forwarded from Cloudflare Tunnel through Traefik.

### Traefik Gateway API & Cloudflare Tunnel Prerequisites

This chart assumes your Talos cluster runs:
1. **Traefik** with the Kubernetes Gateway API provider enabled and a `Gateway` resource (default: `traefik-gateway` in namespace `gateway`, listener `web`) with `allowedRoutes.namespaces.from: All` (or matching your target namespace).
2. **Cloudflare Tunnel (`cloudflared`)** routing your Authentik hostname (e.g., `authentik.joeckr.dev`) to the Traefik Gateway service (e.g., `http://traefik.traefik.svc.cluster.local:80`).

> [!IMPORTANT]
> In Cloudflare Dashboard, set SSL/TLS encryption mode to **Full** or **Full (strict)** to avoid redirect loops. Authentik's `AUTHENTIK_LISTEN__TRUSTED_PROXY_CIDRS` is preconfigured for private cluster CIDRs so `X-Forwarded-Proto: https` is honored.

### Installing on Talos Kubernetes

#### 1. Prepare Target Namespace (Restricted PSS)

```sh
kubectl create namespace authentik
kubectl label namespace authentik \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/enforce-version=latest
```

#### 2. Build Dependencies & Lint

```sh
mise run helm-l
mise run helm-t
```

#### 3. Install the Chart

Generate strong random credentials and install:

```sh
helm upgrade --install authentik deploy/helm/ \
  --namespace authentik \
  --set secret.data.AUTHENTIK_SECRET_KEY="$(openssl rand -base64 48)" \
  --set postgres.auth.password="$(openssl rand -base64 24)" \
  --set httpRoute.hostnames[0]="authentik.joeckr.dev" \
  --set httpRoute.parentRefs[0].name="traefik-gateway" \
  --set httpRoute.parentRefs[0].namespace="gateway"
```

Alternatively, pass an existing Kubernetes Secret via `secret.existingSecret` containing `AUTHENTIK_SECRET_KEY` and `AUTHENTIK_POSTGRESQL__PASSWORD` (and `postgres.auth.existingSecret` for the embedded database).

#### 4. Verify & Complete Initial Setup

```sh
kubectl -n authentik get pods,pvc,httproute
kubectl -n authentik logs -l app.kubernetes.io/component=server -f
```

After initial startup, complete setup at `https://<your-hostname>/if/flow/initial-setup/` (or via port-forward: `kubectl -n authentik port-forward svc/authentik-lab-authentik-server 9000:9000`).

### Key Configuration (`deploy/helm/values.yaml`)

| Parameter | Description | Default |
|---|---|---|
| `authentik.image.repository` | Authentik container image | `ghcr.io/goauthentik/server` |
| `authentik.image.tag` | Authentik image tag | `"2026.8.7"` |
| `authentik.trustedProxyCidrs` | Trusted proxy CIDRs for `X-Forwarded-*` | RFC1918 + loopback |
| `secret.create` | Create Kubernetes Secret from `secret.data` | `true` |
| `secret.existingSecret` | Existing Secret name (skips creating Secret) | `""` |
| `secret.data.AUTHENTIK_SECRET_KEY` | Authentik signing/encryption secret | placeholder |
| `persistence.media.enabled` | Enable Longhorn PVC for `/media` | `true` |
| `persistence.media.storageClass` | StorageClass for `/media` PVC | `"longhorn"` |
| `persistence.media.accessMode` | Access mode for `/media` PVC | `ReadWriteMany` |
| `persistence.media.size` | Storage size for `/media` PVC | `2Gi` |
| `httpRoute.enabled` | Create Gateway API `HTTPRoute` | `true` |
| `httpRoute.parentRefs` | Target Traefik `Gateway` reference | `gateway/traefik-gateway` (`web`) |
| `httpRoute.hostnames` | Hostnames matched by the `HTTPRoute` | `["authentik.joeckr.dev"]` |
| `postgres.enabled` | Deploy embedded `postgres` subchart | `true` |
| `postgres.image.repository` | Hardened DHI PostgreSQL image | `dhi.io/postgres` |
| `postgres.image.tag` | Hardened DHI PostgreSQL image tag | `"18.7-debian13"` |
| `postgres.persistence.storageClass` | StorageClass for PostgreSQL PVC | `"longhorn"` |
| `postgres.persistence.size` | Storage size for PostgreSQL PVC | `5Gi` |
| `postgres.auth.password` | Embedded PostgreSQL password | placeholder |

For full cluster validation steps, see [Testing & Validation](testing.md).

---

## 3. Proxmox VE LXC via OpenTofu + Ansible + Quadlet `.kube`

> [!WARNING]
> **Proxmox LXC & OCI Deployments May Be Untested:**
> - **Proxmox LXC (`deploy/tofu/proxmox/quadlets/`)** renders `deploy/helm/` into a Podman Quadlet `.kube` unit inside an LXC. If changes are made to the Helm chart or if the chart is not designed specifically for Podman Quadlets, it may not work out of the box and may require some tweaking or corrections.
> - **Proxmox Native OCI (`deploy/tofu/proxmox/oci/`)** relies on native OCI-to-LXC support newly released in Proxmox VE 9.1+. It is experimental, may be untested, and is not guaranteed to work — it is included for experimentation.

Rather than maintaining a duplicate container definition, [`deploy/tofu/proxmox/quadlets/ansible/playbook.yml`](../deploy/tofu/proxmox/quadlets/ansible/playbook.yml) is bundled inside the OpenTofu module so the module can be published as a self-contained OCI artifact to GHCR. It builds local chart dependencies when needed, renders `helm_chart_ref` (either `oci://ghcr.io/joeckr/charts/lab-authentik` or `../../../helm` locally) on the control node with `httpRoute.enabled=false`, maps `app_secrets` to Authentik's secret schema, and deploys it as a native **Podman Quadlet `.kube` unit** (`/etc/containers/systemd/authentik.kube` + `0600` `/etc/containers/systemd/authentik.yaml`) on the LXC host exposing port `9000:9000`.

[`deploy/tofu/proxmox/quadlets/`](../deploy/tofu/proxmox/quadlets/) provisions the unprivileged Proxmox LXC (defaults: 2 vCPU, 2048 MiB RAM, 1024 MiB swap, 16 GiB disk) and invokes the Ansible playbook automatically via the `ansible/ansible` provider:

```sh
# 1. Copy example variables and customize
cp deploy/tofu/proxmox/quadlets/terraform.tfvars.example deploy/tofu/proxmox/quadlets/terraform.tfvars

# 2. Export Proxmox API credentials
export PROXMOX_VE_API_TOKEN="user@pam!token-id=token-secret"

# 3. Initialize, validate, plan, and apply (provisions LXC + runs Ansible)
mise run tofu-init
mise run tofu-validate
mise run tofu-plan
mise run tofu-apply

# 4. Tear down when done
mise run tofu-destroy
```

You can also run the bundled Ansible playbook standalone against any existing Linux host or LXC:

```sh
cp deploy/tofu/proxmox/quadlets/ansible/inventory.example.yml deploy/tofu/proxmox/quadlets/ansible/inventory.yml
mise run ansible-check
mise run ansible-deploy
```

See [`docs/gitops.md`](gitops.md) for running both Helm and OpenTofu/Ansible under Flux CD with External Secrets Operator.

---

## Adding Alternative Deployment Methods

To add another deployment method (e.g., another OpenTofu target, Kustomize overlays, or Nomad jobs), create a dedicated directory under `deploy/`:

```text
deploy/
├── helm/
├── tofu/
│   └── proxmox/
│       ├── quadlets/
│       │   └── ansible/
│       └── oci/
└── <new-method>/
```

Document its prerequisites and tasks in `mise.toml`, add any generated artifacts to `.gitignore`, and update this guide.
