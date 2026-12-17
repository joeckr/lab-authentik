# Documentation

Detailed documentation for `lab-authentik` lives in this directory, keeping the root [`README.md`](../README.md) focused on a high-level overview and quick start.

## Contents

- [Deployment Methods](deployment.md) — Local Compose, Talos Kubernetes (Helm + Traefik Gateway API + Cloudflare Tunnel + Longhorn + `values.yaml` reference), Proxmox VE LXC (OpenTofu + Ansible rendering Helm to Quadlet `.kube`), and extending `deploy/` with additional targets.
- [GitOps (Flux CD & External Secrets)](gitops.md) — Reconciling Helm and Proxmox LXC (`tofu-controller` + Ansible runner) with Flux CD and ESO secret injection.
- [Security & Hardened Architecture](security.md) — Kubernetes Pod Security Standards (`restricted`), compliance matrix, hardened Podman setup, and unprivileged LXC defaults.
- [Testing & Validation](testing.md) — End-to-end validation workflow across Compose, Podman Play Kube, live Kubernetes clusters, and OpenTofu.
