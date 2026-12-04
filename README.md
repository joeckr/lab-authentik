# lab-authentik

Multi-target lab deployment repository for [Authentik](https://goauthentik.io/) backed by rootless PostgreSQL ([`joeckr/oci-postgres`](https://github.com/joeckr/oci-postgres)) across local container runtimes, hardened Talos Kubernetes clusters enforcing the `restricted` Pod Security Standard (PSS), and Proxmox VE LXC.

> **Note**: Authentik 2025.10+ removed Redis completely—caching, sessions, and worker queues run directly on PostgreSQL. This repository intentionally **does NOT include a Dockerfile**; it deploys upstream `ghcr.io/goauthentik/server` alongside `ghcr.io/joeckr/postgres`.

---

## Features

- **Multi-Target Deployments (`deploy/`)**:
  - **Helm Chart (`deploy/helm/`)**: Single source of truth for the Authentik workload (`server` and `worker` Deployments + `oci-postgres` subchart) — deploys directly to Kubernetes with Restricted PSS defaults, Longhorn PVCs (`/media` RWX + PostgreSQL RWO), and Traefik Gateway API `HTTPRoute` (Cloudflare Tunnel ready), and also renders into a Podman Quadlet `.kube` manifest for LXC hosts.
  - **OpenTofu — Proxmox LXC (`deploy/tofu/proxmox-lxc/`)**: Self-contained, OCI-publishable module provisioning unprivileged Proxmox VE LXCs via `bpg/proxmox` with bundled Ansible (`deploy/tofu/proxmox-lxc/ansible/`) rendering `helm_chart_ref` into a Podman Quadlet `.kube` unit.
- **Rootless PostgreSQL Subchart ([`joeckr/oci-postgres`](https://github.com/joeckr/oci-postgres))**:
  - Declared as an OCI Helm dependency (`oci://ghcr.io/joeckr/charts`, `postgres` `0.4.0`), running rootless under Restricted PSS with `PGDATA=/tmp/data` backed by a Longhorn PVC.
  - Can be disabled (`postgres.enabled=false`) in favor of an external PostgreSQL database (`externalPostgres.*`).
- **Local Compose (`compose.yml`)**:
  - Runs `ghcr.io/joeckr/postgres` alongside Authentik `server` and `worker` locally with Podman Compose.
- **Structured Documentation (`docs/`)**:
  - Dedicated documentation directory for deployment guides, Traefik/Cloudflare setup, GitOps, security standards, and testing workflows.
- **Environment & Tooling (`mise` & `hk`)**:
  - `mise.toml`: Tool version management (`helm`, `opentofu`, `tflint`, `terraform-docs`, `ansible-lint`, `betterleaks`, `addlicense`, `trivy`, `actionlint`, `shellcheck`, `zizmor`, `hk`, `pkl`, `tombi`, `yamllint`) and task aliases.
  - `hk.pkl`: Git hooks and checks enforcing Conventional Commits, branch protection, secret scanning (`betterleaks`), Helm linting, OpenTofu formatting/linting/docs (`tofu fmt`, `tflint`, `terraform-docs`), Ansible linting (`ansible-lint`), IaC misconfiguration scanning (`trivy config`), workflow linting (`actionlint`), security audits (`zizmor`), YAML/TOML linting, shell checking (`shellcheck`), and license checks.
- **GitHub Actions CI (`.github/workflows/`)**:
  - Reusable workflows powered by [`joeckr/ci-templates`](https://github.com/joeckr/ci-templates) (`v1.25.0`):
    - `lint.yml`: Lints GitHub Actions workflows (`actionlint`), Ansible playbooks (`ansible-lint`), Conventional Commits (`commitlint`), OpenTofu (`tofu fmt`, `tofu validate`, `tflint`, `terraform-docs`), and shell scripts (`shellcheck`).
    - `security.yml`: Scans commits and PRs for secret leaks (`betterleaks`), IaC misconfigurations (`trivy-config` across `deploy/`), and workflow security audits (`zizmor`).
    - `release.yml`: Automated Semantic Versioning, git tagging, release notes, `deploy/helm/Chart.yaml` version syncing, and publishing both the Helm chart and the OpenTofu `proxmox-lxc` module to GHCR as OCI artifacts.
    - `test_release.yml`: PR dry-run preview for Semantic Versioning, Helm chart packaging, and OpenTofu OCI module packaging.

---

## Documentation

Extended guides live under [`docs/`](docs/README.md):

- [Deployment Methods](docs/deployment.md) — Local Compose, Talos Kubernetes (Helm + Traefik Gateway API + Cloudflare Tunnel + Longhorn + key `values.yaml` reference), and Proxmox LXC (OpenTofu + Ansible rendering Helm → Quadlet `.kube`).
- [GitOps (Flux CD & External Secrets)](docs/gitops.md) — Reconciling Helm and Proxmox LXC (`tofu-controller` + Ansible runner) with Flux CD and ESO secret injection.
- [Security & Hardened Architecture](docs/security.md) — Kubernetes PSS `restricted` compliance matrix, Proxmox LXC defaults, and hardened Podman setup.
- [Testing & Validation](docs/testing.md) — 3-tier container/Kubernetes validation workflow and OpenTofu validation.

---

## Directory Structure

```text
.
├── .github/
│   ├── dependabot.yml
│   └── workflows/
│       ├── dependabot-auto-merge.yml
│       ├── lint.yml                 # Lints workflows, Ansible, OpenTofu, commits, and shell scripts
│       ├── security.yml             # Scans for secrets, IaC misconfigs, and audits workflow security
│       ├── release.yml              # Semantic release, Helm chart & OpenTofu OCI publishing to GHCR
│       └── test_release.yml         # PR dry-run test for releases, chart, and OpenTofu packaging
├── deploy/
│   ├── helm/
│   │   ├── Chart.yaml               # Helm chart definition + oci-postgres dependency
│   │   ├── Chart.lock               # Locked OCI subchart dependencies
│   │   ├── values.yaml              # Default configuration values
│   │   ├── .helmignore              # Ignore rules for chart packaging
│   │   └── templates/               # ConfigMap, Secret, PVC, Server/Worker Deployments, Service, HTTPRoute
│   └── tofu/
│       └── proxmox-lxc/             # Self-contained OCI-publishable OpenTofu module + bundled Ansible
│           └── ansible/             # Renders Helm chart to a Podman Quadlet .kube unit
├── docs/
│   ├── README.md                    # Documentation index
│   ├── deployment.md                # Multi-target deployment guides & values reference
│   ├── gitops.md                    # Flux CD, tofu-controller, and External Secrets guide
│   ├── security.md                  # Hardened container, Podman, and LXC security
│   └── testing.md                   # Validation and testing tiers
├── scripts/
│   └── template.sh                  # Helper script placeholder
├── compose.yml                      # Local Authentik + PostgreSQL Compose stack
├── hk.pkl                           # hk git hooks and checks configuration
├── mise.toml                        # Mise tools and tasks
└── README.md
```

---

## Quick Start & Tasks

### Setup

```bash
# Install tools and git hooks
mise run install
```

### Available Tasks

Run tasks with `mise run <task>`:

| Task | Description | Command |
|---|---|---|
| `install` | Install tools, set up git hooks, and apply GitHub repo settings | `hk install --mise` (depends on `repo-settings`) |
| `repo-settings` | Enable delete-branch-on-merge, security alerts, and branch ruleset via `gh` | `gh repo edit ...` |
| `hk` (or `check`) | Run all linters and hook checks | `hk check --all` |
| `compose` | Start local container stack with Podman Compose | `podman compose up -d` |
| `down` | Stop local Podman Compose stack | `podman compose down` |
| `logs` | View Podman Compose logs | `podman compose logs -f` |
| `play` | Test Helm chart manifests locally with Podman Play Kube | `podman play kube rendered.yaml --publish-all` |
| `play-d` | Stop and remove Podman Play Kube pods | `podman play kube rendered.yaml --down` |
| `helm-d` | Build Helm chart dependencies | `helm dependency build deploy/helm/` |
| `helm-l` | Lint Helm chart | `helm lint deploy/helm/` |
| `helm-t` | Render Helm chart templates to `rendered.yaml` | `helm template test deploy/helm/ > rendered.yaml` |
| `helm-i` | Install Helm chart to current Kubernetes cluster | `helm install test deploy/helm/` |
| `helm-u` | Uninstall Helm chart release from cluster | `helm uninstall test` |
| `tofu-init` | Initialize OpenTofu for Proxmox LXC | `tofu -chdir=deploy/tofu/proxmox-lxc init` |
| `tofu-fmt` | Format OpenTofu files | `tofu -chdir=deploy/tofu/proxmox-lxc fmt -recursive` |
| `tofu-validate` | Validate OpenTofu configuration for Proxmox LXC | `tofu -chdir=deploy/tofu/proxmox-lxc validate` |
| `tofu-plan` | Plan OpenTofu changes for Proxmox LXC | `tofu -chdir=deploy/tofu/proxmox-lxc plan` |
| `tofu-apply` | Apply OpenTofu configuration for Proxmox LXC | `tofu -chdir=deploy/tofu/proxmox-lxc apply` |
| `tofu-destroy` | Destroy OpenTofu resources for Proxmox LXC | `tofu -chdir=deploy/tofu/proxmox-lxc destroy` |
| `tofu-test` | One-command Proxmox LXC test deploy (DHCP, local chart, `~/.proxmox/.env`, `~/.ssh/proxmox_lab`) | `tofu init && tofu apply` with test defaults |
| `tofu-test-d` | Destroy the Proxmox LXC created by `tofu-test` | `tofu destroy` |
| `tofu-docs` | Regenerate OpenTofu module README with `terraform-docs` | `terraform-docs markdown table ... deploy/tofu/proxmox-lxc` |
| `ansible-check` | Dry-run bundled Ansible playbook for Quadlet deployment | `ansible-playbook --check --diff -i deploy/tofu/proxmox-lxc/ansible/inventory.yml ...` |
| `ansible-deploy` | Deploy Quadlet units to target hosts with bundled Ansible | `ansible-playbook -i deploy/tofu/proxmox-lxc/ansible/inventory.yml ...` |
| `trivy-config` | Scan `deploy/` for IaC misconfigurations | `trivy config --severity CRITICAL,HIGH --exit-code 1 --skip-dirs deploy/helm/charts deploy` |
| `trivy-fs` | Scan repository filesystem for security vulnerabilities | `trivy fs .` |

---

## Conventional Commits & Releases

Commits must follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:
- `feat: add new feature` -> Triggers a **minor** release (e.g., `v0.2.0` -> `v0.3.0`).
- `fix: resolve issue` -> Triggers a **patch** release (e.g., `v0.2.0` -> `v0.2.1`).
- `feat!: breaking change` -> Triggers a **major** release.
- `chore:`, `docs:`, `ci:`, `test:`, `refactor:` -> Maintenance changes (no release bump).

Upon merging to `main`, the `release.yml` workflow automatically computes the next version, updates `version` and `appVersion` in `deploy/helm/Chart.yaml`, creates a Git tag, publishes a GitHub Release, and publishes both the Helm chart and OpenTofu module to GHCR.

## Support

If you find this project useful, consider supporting my work on [Ko-fi](https://ko-fi.com/joeckr):

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/joeckr)

## License

Please refer to the `LICENSE` file for details.
