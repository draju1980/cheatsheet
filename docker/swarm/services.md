# Swarm services

[Back to Swarm](README.md)

For real applications use a file: [stacks.md](stacks.md). These commands are for looking, quick tests and emergencies.

## Commands

| Command | Use |
|---|---|
| `docker service ls` | All. `2/3` means that one is missing |
| `docker service ps NAME --no-trunc` | **Each task, its node, and the error. Look here first** |
| `docker service inspect NAME --pretty` | Settings |
| `docker service logs -f --tail 100 NAME` | Logs of all tasks together |
| `docker service scale NAME=5` | More or fewer |
| `docker service update --force NAME` | Start all tasks again, and spread them |
| `docker service rollback NAME` | Back to the settings before |
| `docker service rm NAME` | **Destructive.** No question |

`docker ps` shows only the containers of **this** node.

```bash
docker service create --name web --replicas 3 --publish published=8080,target=80 \
  --limit-memory 256M --reserve-memory 128M --limit-cpu 0.5 --limit-pids 100 \
  --health-cmd 'wget -qO- http://127.0.0.1/ >/dev/null || exit 1' --health-interval 10s --health-retries 3 \
  --update-order start-first --update-failure-action rollback \
  nginx:1.29-alpine
```

## Kinds

| Mode | Runs |
|---|---|
| `replicated` | So many as you say |
| `global` | One on each node. For agents, monitoring, log shippers |
| `replicated-job` | So many times until done, then stops |
| `global-job` | Once on each node |

A job, such as a database migration:

```bash
docker service create --name migrate-142 --mode replicated-job --restart-condition on-failure --restart-max-attempts 2 \
  --network shop_back REGISTRY/shop/api:1.4.2 npm run migrate
docker service ps migrate-142
```

A finished job shows `0/1 (1/1 completed)` in `docker service ls`. This is good.

Swarm has no cron. Use a systemd timer on a manager that calls `docker service update --force JOB`.

## Update

```bash
docker service update --image REGISTRY/shop/api:1.4.3 --with-registry-auth shop_api
```

| Setting | Good value | Means |
|---|---|---|
| `--update-parallelism` | 1 | How many at once |
| `--update-order` | `start-first` | New one first, then stop the old one. The default, `stop-first`, has a gap. For databases keep `stop-first` |
| `--update-delay` | `10s` | Wait between them |
| `--update-monitor` | `30s` | Watch each new one for this long. Default 5 seconds is **too short** |
| `--update-failure-action` | `rollback` | Default is `pause`: it just stops in the middle |

**Without a health check, a task counts as good as soon as the process runs.** Then a broken version goes to all. So always have a health check, and a `start-period` that is long enough.

State of the last update:

```bash
docker service inspect -f '{{.UpdateStatus.State}}: {{.UpdateStatus.Message}}' shop_api
```

| State | Do |
|---|---|
| `completed` | Good |
| `paused` | It failed. Look at `docker service ps`, then fix or `rollback` |
| `rollback_completed` | Went back by itself. Your new version is **not** running. **Your pipeline must check this** |

## Go back

`docker service rollback NAME` knows **one** step back. A second call brings you forward again. For older versions deploy the old tag from Git.

It changes the service only. Not the database, and not the volumes.

## Which image runs?

Swarm asks the registry for the digest when you create or update a service, and pins it. So all nodes run the same. But `update --force` does **not** fetch a new `latest`. For that you must give `--image` again.

`--with-registry-auth` gives your login to the workers. Without it, private images fail with `pull access denied` or `No such image`.

## Where does it run?

| Option | Use |
|---|---|
| `--constraint node.role==worker` | Must |
| `--constraint node.labels.disk==ssd` | Own label, set with `docker node update --label-add` |
| `--constraint node.hostname==db-1` | Exactly this node |
| `--placement-pref spread=node.labels.zone` | Spread over zones. A wish |
| `--replicas-max-per-node 1` | Not two on one node |
| `--reserve-memory 512M` | Only where so much is still free |

Swarm looks at **reservations**, not at the real use. Without them, it only counts tasks, and can put everything heavy on one node.

A new node stays empty, and after a failure everything stays where it went. Swarm does not move running tasks. Spread them with `docker service update --force`.

## Stop cleanly

Swarm sends `SIGTERM`, waits 10 seconds, then `SIGKILL`. Raise it with `--stop-grace-period 60s`, when requests take longer. The program must get the signal: [exec form](../dockerfile.md#exec-form-or-signals-are-lost).

## Use the name of node and task

```bash
docker service create --name agent --mode global \
  --hostname '{{.Node.Hostname}}' --env 'SLOT={{.Task.Slot}}' --env 'NODE={{.Node.Hostname}}' IMAGE
```

This works in `--hostname`, `--env` and `--mount`.
