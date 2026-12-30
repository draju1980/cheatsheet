# Docker

[Back to all topics](../README.md)

## Files

| File | Covers |
|---|---|
| [dockerfile.md](dockerfile.md) | Instructions, layer cache, multi-stage builds, small images, build secrets, multi-arch |
| [containers.md](containers.md) | Run, inspect, logs, stop, restart policies |
| [images.md](images.md) | Tags and digests, registries, login, clean-up |
| [storage.md](storage.md) | Volumes, bind mounts, backup, where data is on the disk, moving it |
| [networking.md](networking.md) | Networks, names, ports, firewall, address ranges, MTU, runbooks |
| [resources.md](resources.md) | Memory, CPU, processes, disk speed, shared memory |
| [gpu.md](gpu.md) | NVIDIA cards: setup, sharing, Swarm, problems |
| [daemon.md](daemon.md) | `daemon.json`, logs, upgrade, firewall, remote access |
| [compose.md](compose.md) | Several containers on one machine, start order, health checks |
| [swarm/](swarm/README.md) | Several servers: setup, services, stacks, networks, secrets, storage, security, runbooks |
| [security.md](security.md) | Hardened images, safe run flags, the Docker socket, checks |
| [troubleshooting.md](troubleshooting.md) | Runbooks: container exits, cannot connect, disk full, slow build |

## Problem to first command

| Problem | First command | Then |
|---|---|---|
| Container exits at once | `docker logs NAME` | [Runbook](troubleshooting.md#runbook-container-exits-immediately) |
| Killed, code 137 | `docker inspect -f '{{.State.OOMKilled}}' NAME` | [Runbook](troubleshooting.md#runbook-high-cpu-or-memory) |
| Cannot reach the app | `docker port NAME` | [Runbook](troubleshooting.md#runbook-cannot-connect) |
| Disk full on the host | `docker system df` | [Runbook](troubleshooting.md#runbook-disk-full) |
| Data is gone | `docker volume ls` | [Three ways to keep data](storage.md#three-ways-to-keep-data) |
| Swarm service shows `2/3` | `docker service ps NAME --no-trunc` | [Swarm runbooks](swarm/troubleshooting.md) |
| Image is huge | `docker history IMAGE` | [Runbook](troubleshooting.md#runbook-huge-image-or-slow-build) |
| Works on my machine only | `docker inspect -f '{{.Architecture}}' IMAGE` | [Runbook](troubleshooting.md#runbook-works-locally-fails-in-production) |

## How the parts fit

```text
docker CLI  ->  dockerd  ->  containerd  ->  runc  ->  your process
              (API, build)  (images, life)  (starts it)
```

| Word | Is |
|---|---|
| Image | Read-only layers plus settings. Named by a tag or a digest |
| Layer | The file changes from one Dockerfile instruction. Shared between images |
| Container | A process, with a thin writable layer on top of the image |
| Volume | Storage that lives longer than the container |
| Registry | Where images are stored: Docker Hub, ECR, Nexus, Harbor |

A container is not a small virtual machine. It is a normal process on the host, with two limits:

| Kernel feature | Controls |
|---|---|
| Namespaces | What the process can **see**: processes, network, mounts, users |
| Cgroups | What the process can **use**: CPU, memory, number of processes |

All containers share the host kernel. That is why running as root inside matters.

## Docker, containerd, Podman

| Tool | Use |
|---|---|
| Docker | Build and run on laptops and single servers |
| containerd, CRI-O | What Kubernetes nodes run. No `docker` command there, use `crictl` |
| Podman, Buildah | No daemon, runs without root. Commands match Docker |

```bash
crictl ps -a              # on a Kubernetes node
crictl logs CONTAINER_ID
crictl inspect CONTAINER_ID
```

Images from any of these tools follow the same OCI standard, so they run on all of them.

## Rules

- One main process per container. Logs go to stdout.
- Never store data in the container layer. Use a volume or an external service.
- Never use `latest` outside your laptop. Deploy by commit tag or digest.
- Run as a non-root user, with limits, on a read-only filesystem.
- Secrets never go into the image, build arguments or the Dockerfile.
- Do not fix a running container. Fix the image and replace the container.
