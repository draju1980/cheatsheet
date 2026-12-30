# Swarm troubleshooting

[Back to Swarm](README.md)

## First look

```bash
docker node ls                                                     # all Ready? Managers Reachable?
docker service ls                                                  # 3/3 or 2/3?
docker service ps NAME --no-trunc                                  # the reason is under ERROR
docker service logs --tail 50 NAME
journalctl -u docker --since '30 min ago' -p warning
```

All services with something missing:

```bash
docker service ls --format '{{.Name}} {{.Replicas}}' | awk '{split($2,a,"/"); if (a[1]!=a[2]) print}'
```

## Messages of a task

| State or message | Means | Fix |
|---|---|---|
| `Pending`, `no suitable node (scheduling constraints not satisfied on N nodes)` | No node has the label | `docker node inspect NODE -f '{{json .Spec.Labels}}'` |
| `no suitable node (insufficient resources on N nodes)` | Reservations are larger than what is free | Lower `reservations`, or a new node |
| `no suitable node (max replicas per node limit exceed)` | More replicas than nodes | Fewer replicas, more nodes, or `start-first` has no place for the new one |
| `no suitable node (host-mode port already in use on N nodes)` | Port taken, often by the old task with `start-first` | `stop-first` for services in `host` mode |
| `Rejected`, `failed to resolve reference ... not found`, `No such image` | Private registry, wrong name, or wrong processor | `--with-registry-auth`. Try `docker pull` **on that node** |
| `Rejected`, `bind source path does not exist` | Not on this node | Create it, or use a config or a volume |
| `Failed`, `task: non-zero exit (1)` | The app stops | `docker service logs` |
| `non-zero exit (137)` | Memory limit, or no reaction to SIGTERM | [resources.md](../resources.md) |
| `unhealthy container` | Health check fails | Test the command in the container. Is `start_period` long enough? |
| `Shutdown`, desired state too | Normal. The old one after an update | |

`Running 3 seconds ago` again and again means that it starts and dies.

## Other messages

| Message | Fix |
|---|---|
| `This node is not a swarm manager` | Go to a manager, or it has lost its data |
| `The swarm does not have a leader` | [Quorum lost](#runbook-quorum-lost) |
| `Swarm is encrypted and needs to be unlocked` | `docker swarm unlock` |
| `This node is already part of a swarm` | `docker swarm leave`, first look at whether this is what you want |
| `could not find an available, non-overlapping IPv4 address pool` | `docker network prune`, or give `--subnet` |
| `update out of sequence` | Two deploys at once. Run it again. Let the pipeline run one at a time |
| `network ... not found` while deploying | The old network is still being removed. Wait some seconds after `stack rm` |

## Runbook: a node is down

1. `docker node ls` says `Down`. Swarm sees this after about 15 seconds, and starts the tasks on other nodes. Services tied to this node stay `Pending`.
2. On the node: does it run, has it disk space (`df -h`), does `docker info` answer, is the time right?
3. Network to a manager: `nc -zv MANAGER 2377`, `nc -zv MANAGER 7946`
4. It comes back? For a moment there can be more tasks than you asked for (`4/3`). Tasks do not move back: `docker service update --force NAME`.
5. It never comes back: `docker node demote NODE` if it was a manager, then `docker node rm --force NODE`. **Add a new manager soon.**

Is only the network cut? Then the old tasks on it **keep running**, and there are more than you asked for. For a database with shared storage this is dangerous.

## Runbook: quorum lost

`Error response from daemon: rpc error: ... The swarm does not have a leader. It's possible that too few managers are online.`

Running containers go on. You have time, so do not hurry.

1. **Bring the other managers back.** Start the servers, the Docker service, unlock them. As soon as a majority is there, it works again.
2. Is that impossible? **First look: is autolock on?** Then go to [the next part](#with-autolock-on). If not, on **one** healthy manager, the one with the newest data:

   ```bash
   docker swarm init --force-new-cluster --advertise-addr 10.0.0.11
   docker node ls
   ```

   It keeps services, networks and secrets, but knows only itself as a manager. Workers find it again.

3. Remove the old managers: `docker node rm --force OLD`
4. Add two new managers. On an old one first `docker swarm leave --force`.

Never do step 2 on two managers. You would have two clusters.

### With autolock on

**`--force-new-cluster` does not work with autolock** (tested with Docker 29.10). It says `Swarm is encrypted and needs to be unlocked`, also when you unlocked the manager before, and the node drops out of the Swarm. The data on the disk is still there.

Did you already try it? `sudo systemctl restart docker`, then `docker swarm unlock`.

You need a **majority of managers**, there is no other way:

1. Repair the other managers, or restore their `/var/lib/docker/swarm` from a backup on servers with the same address.
2. `docker swarm unlock` on each. On the first one, the command waits until a second one is there. This is normal.
3. When it works again, replace the broken managers one by one.

Not possible? Build a new Swarm, and deploy the stacks from Git.

## Runbook: back up and restore

Everything about the Swarm is on the managers in `/var/lib/docker/swarm`: services, networks, secrets, certificates.

**Backup**, on a manager that is **not** the leader, with at least three managers:

```bash
docker swarm unlock-key                        # with autolock: keep the key WITH the date of the backup
sudo systemctl stop docker docker.socket
sudo tar czf "/backup/swarm-$(hostname)-$(date +%F).tgz" -C /var/lib/docker swarm
sudo systemctl start docker
docker swarm unlock                            # with autolock
```

The file holds all secrets. Encrypt it, and store it like a password.

**Restore** on a new server with the **same IP address** and the same Docker version:

```bash
sudo systemctl stop docker docker.socket
sudo mv /var/lib/docker/swarm /var/lib/docker/swarm.old
sudo tar xzf /backup/swarm-HOST-DATE.tgz -C /var/lib/docker
sudo systemctl start docker
docker swarm init --force-new-cluster --advertise-addr 10.0.0.11
docker service ls
```

With autolock on, the last step fails. Then you must restore a **majority** of the managers, each from its own backup: [with autolock on](#with-autolock-on).

Then remove the old nodes, and let new ones join.

Make a new backup after each `docker swarm ca --rotate` and each new unlock key. A manager from an older backup is refused: `x509: failed to verify certificate`.

**This does not contain volumes.** Back them up on their own: [storage.md](storage.md#backup).

The better plan: stack files in Git, secrets in a password manager. Then you can build a new Swarm and deploy everything again. Practise this once.

## Watch it

| What | How |
|---|---|
| Nodes not `Ready`, managers not `Reachable` | `docker node ls`, or Prometheus `swarm_manager_nodes{state="down"}`, `swarm_manager_leader` (the sum must be 1) |
| Services with missing replicas | The command above |
| Updates that went back | `UpdateStatus` |
| Containers and hosts | cAdvisor and node-exporter as `global` services |

Prometheus finds everything by itself with `dockerswarm_sd_configs`. The `swarm_*` metrics come from the `metrics-addr` of each manager.
