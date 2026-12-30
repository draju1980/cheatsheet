# Docker troubleshooting

[Back to Docker](README.md)

## Exit codes

| Code | Meaning | Look at |
|---|---|---|
| 0 | Finished normally. Nothing kept it running | `CMD`: is it a long-running process in the foreground? |
| 1, 2 | The app failed | `docker logs NAME` |
| 125 | `docker run` itself failed | Bad flag, name or port in use |
| 126 | Found, but cannot be run | `chmod +x`, wrong CPU type |
| 127 | Command not found | Typo, wrong path, missing in this image |
| 137 | SIGKILL (128 + 9) | Out of memory, or `docker stop` timed out |
| 139 | Segmentation fault (128 + 11) | Native library, wrong libc (Alpine) |
| 143 | SIGTERM (128 + 15) | Normal stop |

## Runbook: container exits immediately

```bash
docker ps -a --filter name=NAME                                   # 1. exit code
docker logs --tail 50 NAME                                        # 2. the error
docker inspect -f 'oom={{.State.OOMKilled}} err={{.State.Error}}' NAME      # 3. killed, or failed to start
docker inspect -f '{{.Config.Entrypoint}} {{.Config.Cmd}}' NAME   # 4. what it runs
docker run --rm -it --entrypoint sh IMAGE                         # 5. look inside by hand
```

| Finding | Fix |
|---|---|
| Exit 0, empty log | The process went to the background. Run it in the foreground: `nginx -g 'daemon off;'` |
| Missing variable | Pass `-e` or `--env-file` |
| `exec format error` | [Built for another CPU](dockerfile.md#several-platforms), or the script has no `#!` line |
| `no such file or directory`, but the file is there | Windows line endings in the script, or the interpreter is not in the image |
| `permission denied` | Script not executable, or the volume belongs to another user |
| `address already in use` | Another process has the port: `sudo ss -tlnp` |

## Runbook: cannot connect

```bash
docker ps --filter name=NAME                       # 1. running? port shown?
docker port NAME                                   # 2. which host port?
docker run --rm --network container:NAME alpine:3 netstat -tln   # 3. which address does the app listen on?
curl -v http://127.0.0.1:8080/health               # 4. from the host
docker logs --tail 20 NAME
```

Step 3 uses a second container, because most images have neither `ss` nor `netstat`.

| Finding | Fix |
|---|---|
| App listens on `127.0.0.1` inside the container | Make it listen on `0.0.0.0`. This is the most common cause |
| No port shown | Add `-p`. `EXPOSE` does not publish |
| Port numbers swapped | It is `-p HOST:CONTAINER` |
| Container calls `localhost` for another service | `localhost` is the container itself. Use the service name |
| Names do not resolve | Both must be on the same network that **you created**. The default bridge has no DNS by name |
| Container must reach the host | `host.docker.internal`. On Linux add `--add-host host.docker.internal:host-gateway` |
| Works on the host, not from outside | Host firewall, cloud security group, or bound to `127.0.0.1` |

More in [networking.md](networking.md).

## Runbook: high CPU or memory

```bash
docker stats --no-stream
docker top NAME -eo pid,pcpu,pmem,args
docker inspect -f 'limit={{.HostConfig.Memory}} oom={{.State.OOMKilled}}' NAME     # limit=0 means none
docker events --since 1h --until 0s --filter event=oom
sudo dmesg -T | grep -i 'killed process'
```

| Finding | Do |
|---|---|
| Memory grows until 137, again and again | A leak. Take a heap dump before you raise the limit |
| 137 right after start | The limit is too low, or the heap is not sized for it |
| Java uses more than its heap | Threads and metaspace also count. Use `-XX:MaxRAMPercentage=75` |
| `OOMKilled=false`, code 137 | Something else sent SIGKILL: a stop timeout, or the host ran out of memory |
| CPU stays at the limit | It is being slowed. Profile it first, then raise `--cpus` |

## Runbook: disk full

```bash
docker system df                                          # 1. images, containers, volumes, or cache?
sudo du -xsh /var/lib/docker/* /var/lib/containerd | sort -h | tail   # 2. which folder. Images of new installations are in containerd
sudo sh -c 'du -h /var/lib/docker/containers/*/*-json.log | sort -h | tail -5'   # 3. big logs
docker ps -as --format '{{.Names}} {{.Size}}'             # 4. containers that write a lot
```

| Finding | Fix |
|---|---|
| Old images | `docker image prune -a --filter "until=168h"` |
| Build cache | `docker builder prune --max-used-space 10GB` |
| A huge log | `sudo truncate -s 0 FILE` now, then [limit the log size](daemon.md#logs) |
| The app writes into the container | Use a volume or stdout |
| Volumes | Check each one by hand. Do not prune while you are in a hurry |

Never delete files under `/var/lib/docker` or `/var/lib/containerd` by hand, apart from emptying a log. More room: [move Docker to another disk](storage.md#move-docker-to-another-disk).

## Runbook: huge image or slow build

```bash
docker history --format '{{.Size}}\t{{.CreatedBy}}' IMAGE     # which layer is big?
dive IMAGE                                                    # wasted space, file by file
docker build --progress=plain . 2>&1 | grep -E 'CACHED|DONE'  # which steps are slow?
```

| Finding | Fix |
|---|---|
| Compiler or dev packages in the final image | [Multi-stage build](dockerfile.md#multi-stage-nodejs) |
| Files deleted in a later layer | Do it in the same `RUN` |
| `chown -R` doubles the size | `COPY --chown=...` |
| "transferring context" is large | `.dockerignore` |
| Dependencies install every time | Copy the lock file before the code |
| No cache in CI | [Registry cache](dockerfile.md#build-inside-ci) |

## Runbook: works locally, fails in production

Compare both sides, one line at a time:

```bash
docker image inspect -f '{{index .RepoDigests 0}} {{.Os}}/{{.Architecture}}' IMAGE   # same image?
docker inspect -f '{{json .Config.Env}}' NAME          # same variables? Prints secrets
docker inspect -f '{{.Config.User}} {{.HostConfig.ReadonlyRootfs}} {{.HostConfig.Memory}}' NAME
docker inspect -f '{{json .Mounts}}' NAME
```

| Difference | Typical result |
|---|---|
| Digest | Same tag, another image |
| Architecture | `exec format error` |
| User or read-only filesystem | `permission denied` when writing |
| Memory limit | 137 |
| A bind mount in development | The image never had the file |
| Network rules | Timeouts to a database or API |

## Daemon problems

| Message | Fix |
|---|---|
| `Cannot connect to the Docker daemon` | `sudo systemctl status docker`, `sudo journalctl -u docker -n 50`, `docker context ls` |
| `permission denied ... docker.sock` | Use `sudo`. The `docker` group is the same as root |
| `toomanyrequests` | Docker Hub limit. Log in, or pull through a [Nexus proxy](../cicd/nexus.md#docker) |
| `x509: certificate signed by unknown authority` | Put the CA in `/etc/docker/certs.d/REGISTRY/ca.crt`. Do not use `insecure-registries` |
| `manifest unknown` | That tag does not exist, or not for your platform |
| `denied: requested access to the resource is denied` | Not logged in, or the image name lacks the registry |
