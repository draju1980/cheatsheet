# Docker Swarm

[Back to Docker](../README.md)

Several Docker servers work as one. It is built into Docker, there is nothing to install.

## Files

| File | Covers |
|---|---|
| This file | What it is, setup, nodes |
| [services.md](services.md) | Run, scale, update, roll back, place on nodes |
| [stacks.md](stacks.md) | A whole application from one file. A complete example |
| [networking.md](networking.md) | Overlay networks, published ports, load balancing |
| [traefik.md](traefik.md) | The front door: HTTPS, routing by host name, a complete stack |
| [secrets-configs.md](secrets-configs.md) | Passwords and config files, and how to change them |
| [storage.md](storage.md) | Data when containers move between servers |
| [security.md](security.md) | Autolock, tokens, certificates, what Swarm ignores |
| [pipeline.md](pipeline.md) | Deploy from GitHub Actions or GitLab over SSH |
| [troubleshooting.md](troubleshooting.md) | Runbooks: pending tasks, lost quorum, backup and restore |

## Swarm or Kubernetes?

| | Swarm | Kubernetes |
|---|---|---|
| Learn it in | A day | Weeks |
| Files | Compose files you already know | Many own kinds |
| Good size | A few to some tens of servers | Up to thousands |
| Scale by load | **No** | Yes |
| Storage that moves with the app | No, you must solve it | Yes |
| Rights for teams | **No.** Who can reach a manager can do everything | RBAC |
| Network policies | No, only separate networks | Yes |
| Managed by a cloud | No | EKS, AKS, GKE |
| Jobs and tools around it | Few | Very many |

Swarm fits a small team with a few servers and simple web services. Do you expect many teams, autoscaling, or strict rules? Then start with [Kubernetes](../../kubernetes/README.md), or k3s.

"Classic Swarm" was another, older product. It is gone. This one is called **Swarm mode**.

## Words

| Word | Is |
|---|---|
| Node | A server. **Manager** or **worker** |
| Service | "I want 3 of this image" |
| Task | One of the 3. A container with a fixed place |
| Stack | Several services from one file |
| Raft | How managers agree. Needs a majority |

A task never moves. When it dies, Swarm makes a **new** one, maybe on another node.

## How many managers?

| Managers | Majority | May fail |
|---|---|---|
| 1 | 1 | 0 |
| 2 | 2 | **0. Worse than one** |
| 3 | 2 | 1 |
| 5 | 3 | 2 |
| 7 | 4 | 3. More makes it slower |

Take 3, in three racks or zones. The network between managers must be fast.

Without a majority, **running containers keep running**, but nothing can be changed, and nothing is replaced: [runbook](troubleshooting.md#runbook-quorum-lost).

## Ports between the nodes

| Port | For | Open between |
|---|---|---|
| 2377/tcp | Control | All nodes to the managers |
| 7946/tcp and udp | Nodes find each other | All nodes |
| 4789/udp | Overlay network (VXLAN) | All nodes |
| IP protocol 50 (ESP) | **Encrypted** overlay networks | All nodes |

**Never open these to the internet.** Port 4789 has no login: who can reach it can send packets into your containers.

```bash
# on each node: only the other nodes
sudo ufw allow from 10.0.0.0/24 to any port 2377 proto tcp
sudo ufw allow from 10.0.0.0/24 to any port 7946
sudo ufw allow from 10.0.0.0/24 to any port 4789 proto udp
sudo ufw allow from 10.0.0.0/24 proto esp
```

## Set it up

You need Docker in the same version on every server, fixed private addresses, different host names, and correct time (`chronyc tracking`).

1. On the first manager:

   ```bash
   docker swarm init --advertise-addr 10.0.0.11 \
     --default-addr-pool 10.20.0.0/16 --default-addr-pool-mask-length 24
   ```

   Think about [autolock](security.md#autolock) now: it protects a stolen disk, but makes a disaster harder.

2. The commands to join:

   ```bash
   docker swarm join-token manager
   docker swarm join-token worker
   ```

3. On the others: `docker swarm join --token TOKEN --advertise-addr 10.0.0.12 10.0.0.11:2377`

4. Check: `docker node ls`. One `Leader`, the other managers `Reachable`, workers with an empty field.

5. Keep apps away from the managers:

   ```bash
   docker node update --availability drain manager-1
   ```

   With only three servers in all, leave them `active`, and set memory limits for every service.

| Option | Why |
|---|---|
| `--advertise-addr` | The address for the other nodes. Always set it when the server has more than one |
| `--default-addr-pool` | **Cannot be changed later.** Choose a range that is not used in your company or VPN |
| `--data-path-addr` | Another network card for container traffic |
| `--data-path-port` | Another port than 4789. VMware NSX uses the same one |

`live-restore` must be **off** in `daemon.json`. With it, Docker does not start: `--live-restore daemon configuration is incompatible with swarm mode`. A good `daemon.json` for Swarm nodes is in [security.md](security.md#each-node).

## Nodes

| Command | Use |
|---|---|
| `docker node ls` | All nodes |
| `docker node ps NODE` | Its tasks |
| `docker node inspect NODE --pretty` | Labels, resources, engine |
| `docker node update --label-add disk=ssd NODE` | A label, to [place services](services.md#where-does-it-run) |
| `docker node update --availability drain NODE` | Move everything away, for maintenance |
| `docker node update --availability pause NODE` | No new tasks, the old ones stay |
| `docker node update --availability active NODE` | Back again |
| `docker node promote NODE`, `docker node demote NODE` | Make it a manager or a worker |

All of them work only on a manager.

### Remove a node

```bash
docker node update --availability drain NODE      # on a manager. Wait until docker node ps NODE is empty
docker node demote NODE                           # if it was a manager
docker swarm leave                                # on the node itself
docker node rm NODE                               # on a manager
```

**Demote before you remove a manager.** Otherwise it still counts for the majority.

## Runbook: patch all servers

One after the other, workers first, the leader last:

1. `docker node ls`: all `Ready`, all managers `Reachable`. If not, **stop here**.
2. `docker node update --availability drain NODE`, and wait: `docker node ps NODE --filter desired-state=running`
3. Update and reboot.
4. Autolock on a manager? `docker swarm unlock`
5. `docker node update --availability active NODE`
6. Again step 1, then the next one.

Tasks do **not** come back by themselves after this. Spread them again, at a quiet time: `docker service update --force SERVICE`.

## Useful aliases

```bash
alias dsl='docker service ls'
alias dnl='docker node ls'
dsps() { docker service ps "$1" --no-trunc --format 'table {{.Name}}\t{{.Node}}\t{{.CurrentState}}\t{{.Error}}'; }
```
