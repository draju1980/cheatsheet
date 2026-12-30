# Cheatsheet

Commands for day-to-day work and production incidents, grouped by topic.

## Topics

| Topic | What it covers |
| --- | --- |
| [Linux](linux/README.md) | CPU, memory, disk, network, SSH, permissions, packages, services |
| [Git](git/README.md) | Setup, branches, remotes, history, undo and recovery, releases, workflow, security |
| [Shell scripting](shell/README.md) | Bash basics, grep, sed, awk, safe scripts, automation, ready-to-use scripts |
| [Networking](networking/README.md) | DNS, HTTP, TLS, load balancing, AWS, Docker, Kubernetes, troubleshooting |
| [Build tools](build-tools/README.md) | Java, Go, Rust, .NET, Python, and JavaScript with npm, Yarn, pnpm, Bun, TypeScript and Vite |
| [Docker](docker/README.md) | Dockerfiles, containers, images, storage, networking, limits, GPU, engine, Compose, [Swarm](docker/swarm/README.md), security, troubleshooting |
| [Kubernetes](kubernetes/README.md) | One file for each [resource](kubernetes/resources/README.md), kubectl, ingress controller, Helm, Argo CD, security, upgrades, runbooks |
| [Terraform](terraform/README.md) | Commands, state, modules, refactoring, security, pipelines, runbooks |
| [Ansible](ansible/README.md) | Inventory, playbooks, roles, secrets, server hardening, safe runs |
| [Nix and NixOS](nixos/README.md) | Developer shells, servers as code, bare-metal installs, cache, secrets, security, runbooks |
| [AWS](aws/README.md) | IAM, compute, storage, databases, KMS, monitoring, security, cost, runbooks |
| [Azure](azure/README.md) | Identity, networking, AKS, Key Vault, pipelines, policy, security, runbooks |
| [Google Cloud](gcp/README.md) | IAM, networking, GKE, Cloud Run, storage, KMS, Cloud Build, security, cost, runbooks |
| [CI/CD](cicd/README.md) | GitHub Actions, Jenkins, deployments and rollback, Nexus, failing pipelines |
| [DevSecOps](devsecops/README.md) | 25 tools and practices: secrets, code, dependencies, images, cloud, cluster, runtime, incidents |

## Conventions

- UPPERCASE words such as `PID`, `FILE`, `BRANCH` and `SHA` are placeholders.
- **Destructive** marks a command that erases or deletes data. Read it twice before running it.
- Try a command on a non-production server first.

## Add a topic

1. Create a folder named after the topic, in lowercase, for example `monitoring/` or `databases/`.
2. Add one `.md` file per area, and a `README.md` that links to them.
3. Add a row to the Topics table above.
