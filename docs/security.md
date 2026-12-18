# Security & Hardened Architecture

Modern hardened Kubernetes and lab environments prioritize workload security and least privilege by enforcing strict runtime constraints. `lab-authentik` is architected to deploy rootless, hardened Authentik and PostgreSQL workloads out of the box without requiring host root privileges.

---

## Hardened Container Standards (Kubernetes PSS `restricted`)

Under the Kubernetes **Pod Security Admission (PSA)** `restricted` profile and modern hardened container runtimes:

- **Must Run As Non-Root**: Pod specifications set `securityContext.runAsNonRoot: true` with non-root UIDs (Authentik `1000:1000`, DHI PostgreSQL `70:70`). Containers cannot execute as UID 0.
- **Drop All Capabilities**: Every container explicitly drops all Linux capabilities (`capabilities.drop: ["ALL"]`).
- **Disallow Privilege Escalation**: Pods enforce `securityContext.allowPrivilegeEscalation: false` to prevent child processes from acquiring additional privileges.
- **RuntimeDefault Seccomp**: Workloads enforce `seccompProfile: { type: RuntimeDefault }` to restrict syscalls to safe defaults.
- **Credential Protection**: Hardened with `automountServiceAccountToken: false` to avoid leaking Kubernetes API tokens to application containers.
- **Unprivileged Ports**: Containers listen on non-privileged ports (> 1024): Authentik `9000`/`9443`/`9300` and PostgreSQL `5432`.
- **Gateway API & CSI Storage**: Uses standard Kubernetes Gateway API `HTTPRoute` (`gateway.networking.k8s.io/v1`) and CSI PersistentVolumeClaims (`longhorn`).
- **Trivy Config Scanning**: `deploy/` is scanned by `trivy config` (`CRITICAL,HIGH`). `KSV-0014` (`readOnlyRootFilesystem`) is narrowly scoped in [`.trivyignore.yaml`](../.trivyignore.yaml) for the Authentik server and worker templates because upstream `ghcr.io/goauthentik/server` requires writable runtime paths beyond `/tmp` and `/media`.

### Compliance Matrix

| Security Dimension | Restricted PSS Requirement | Implementation in This Repo |
|---|---|---|
| **Workload Execution** | Non-root UID (`runAsNonRoot: true`) | Authentik (`1000:1000`) & DHI PostgreSQL (`70:70`, `readOnlyRootFilesystem: true`) |
| **Capabilities** | Must drop `ALL` capabilities | `capabilities.drop: ["ALL"]` on all containers (`deploy/helm/`) |
| **Privilege Escalation** | Prohibited (`allowPrivilegeEscalation: false`) | Configured in Helm `securityContext` |
| **Seccomp Profile** | `RuntimeDefault` or `Localhost` | `seccompProfile: { type: RuntimeDefault }` |
| **Service Account Token** | Disabled unless required | `automountServiceAccountToken: false` in pod specs |
| **Port Binding** | Unprivileged (> 1024) | Authentik `9000`/`9443`/`9300`, PostgreSQL `5432` |
| **Ingress / Routing** | Gateway API `HTTPRoute` | `gateway.networking.k8s.io/v1` attached to Traefik `Gateway` |

---

## Proxmox LXC Security Defaults

The OpenTofu configuration in [`deploy/tofu/proxmox/quadlets/`](../deploy/tofu/proxmox/quadlets/) follows least-privilege defaults:

- **Unprivileged Containers**: `unprivileged = true` by default so container UIDs are mapped to unprivileged host UIDs.
- **No Committed Credentials**: Authentication uses the `PROXMOX_VE_API_TOKEN` environment variable (or Flux ESO `varsFrom`) rather than storing secrets in `*.tfvars` files (which are gitignored).
- **Protected Quadlet Manifests**: Ansible renders `/etc/containers/systemd/authentik.yaml` with `0600` permissions and `no_log: true`.

---

## Local Environment & Podman Setup

To ensure containerized applications and Helm charts tested locally run cleanly when deployed to hardened Kubernetes environments, this repository is designed to be used alongside the Podman configuration in [joeckr/dotfiles](https://github.com/joeckr/dotfiles).

The dotfiles repository provides a centralized [`containers.conf`](https://github.com/joeckr/dotfiles/blob/main/containers/containers.conf) (deployed to `~/.config/containers/containers.conf`) that configures Podman to enforce rootless and hardened container runtime restrictions in testing:

| Security Rule | Podman Configuration | Description |
|---|---|---|
| **Random UID (`MustRunAsRange`)** | `userns = "auto"` | Allocates dynamic subordinate UID/GID ranges from `/etc/subuid` and `/etc/subgid`. Containers run unprivileged without mapping host root. |
| **Drop Capabilities** | `default_capabilities = ["NET_BIND_SERVICE"]` | Drops standard root capabilities (`CHOWN`, `DAC_OVERRIDE`, `FOWNER`, `SETUID`, `SETGID`, `SYS_CHROOT`, etc.) and permits only `NET_BIND_SERVICE`. |
| **Disallow Privileged** | `privileged = false` | Disallows privileged container execution by default. |
| **Seccomp Profile** | `seccomp_profile = "/usr/share/containers/seccomp.json"` | Enforces the runtime default seccomp profile (`RuntimeDefault`). |
| **Namespace Isolation** | `cgroupns`, `ipcns`, `pidns`, `utsns = "private"` | Enforces private container namespaces (host namespaces are forbidden in restricted profiles). |

### macOS Podman Machine Integration

On macOS, the dotfiles installer script (`brew/podman.sh`) automates the machine lifecycle:

1. Deploys `containers/containers.conf` to `~/.config/containers/containers.conf` on the host.
2. Initializing `podman machine init` automatically mounts `~/.config/containers` into `/etc/containers` inside the Fedora CoreOS VM.
3. Automatically symlinks `/etc/containers/containers.conf` to the VM user's config (`~core/.config/containers/containers.conf`) and restarts the Podman API service so all container executions immediately enforce these constraints.
