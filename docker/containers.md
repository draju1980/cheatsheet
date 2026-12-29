# Containers and images

[Back to Docker](README.md)

## Run

```bash
docker run -d --name web -p 8080:80 --restart unless-stopped nginx:1.29
docker run --rm -it alpine:3 sh             # throwaway shell
docker run --rm --env-file app.env app env  # check what the app receives
```

| Flag | Does |
|---|---|
| `-d` | Run in the background |
| `-it` | Interactive terminal |
| `--rm` | Delete the container when it stops |
| `-p 8080:80` | Host port 8080 to container port 80 |
| `-p 127.0.0.1:8080:80` | Reachable from this machine only |
| `-e KEY=value`, `--env-file FILE` | Environment variables |
| `-v data:/var/lib/app` | Named volume |
| `-v "$PWD:/app:ro"` | Folder from the host, read only |
| `--memory 512m --cpus 1` | Limits |
| `--network NAME` | Join a network |
| `--init` | Add a small init process that cleans up child processes |

`-p` bypasses `ufw` rules, because Docker writes its own firewall rules. Bind to `127.0.0.1` for anything that should not be public.

## Look inside

| Command | Use |
|---|---|
| `docker ps -a` | List containers, also stopped ones |
| `docker logs -f --tail 100 NAME` | Follow the log |
| `docker logs --since 10m NAME` | Last ten minutes |
| `docker exec -it NAME sh` | Shell in a running container |
| `docker stats --no-stream` | CPU and memory now |
| `docker top NAME` | Processes inside |
| `docker inspect NAME` | All settings, as JSON |
| `docker diff NAME` | Files changed since start |
| `docker cp NAME:/path ./file` | Copy a file out |
| `docker events --since 1h` | What Docker did recently |

```bash
docker inspect -f '{{.State.Status}} exit={{.State.ExitCode}} oom={{.State.OOMKilled}}' NAME
docker inspect -f '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{println}}{{end}}' NAME
docker inspect -f '{{json .State.Health}}' NAME
```

## Stop and remove

| Command | Does |
|---|---|
| `docker stop NAME` | SIGTERM, wait 10 seconds, then SIGKILL |
| `docker stop -t 60 NAME` | Wait 60 seconds |
| `docker kill NAME` | SIGKILL now. No clean shutdown |
| `docker restart NAME` | Same container, same image, same settings |
| `docker rm NAME` | Delete the container. **Destructive** for data in its own layer |

`docker restart` does not use a new image or new variables. Remove the container and run it again.

## Restart policies

| Policy | Restarts after a crash | After a reboot | After `docker stop` |
|---|---|---|---|
| `no` (default) | no | no | no |
| `on-failure:5` | yes, 5 times | only if it was failing | no |
| `unless-stopped` | yes | yes | no |
| `always` | yes | yes | yes, when Docker restarts |

Docker only **reports** an unhealthy container. It does not restart it. Kubernetes and Swarm do.

## Memory and CPU limits

| Limit | When it is reached |
|---|---|
| `--memory 512m` | The kernel kills the process. Exit code 137 |
| `--cpus 1.5` | The process is slowed down, not killed |
| `--pids-limit 200` | New processes fail. Stops fork bombs |

```bash
docker update --memory 1g --memory-swap 1g NAME     # change a running container
```

## Storage

| Type | Flag | Use for |
|---|---|---|
| Volume | `-v data:/path` | Databases and anything you must keep |
| Bind mount | `-v /host/path:/path` | Source code in development, config files |
| tmpfs | `--tmpfs /tmp` | Temporary files, in memory only |

```bash
docker volume ls
docker volume inspect data
docker volume ls -f dangling=true        # not used by any container
```

Back up and restore a volume. Stop the app first, so the files are consistent:

```bash
docker run --rm -v data:/data:ro -v "$PWD:/backup" alpine:3 tar czf /backup/data.tgz -C /data .
docker run --rm -v data:/data    -v "$PWD:/backup" alpine:3 tar xzf /backup/data.tgz -C /data
```

`Permission denied` on a volume means the owner ID on the files differs from the container user:

```bash
docker run --rm -v data:/data alpine:3 chown -R 10001:10001 /data
```

## Images

| Command | Use |
|---|---|
| `docker images` | List images |
| `docker pull IMAGE` | Download |
| `docker tag app:1.4.2 REGISTRY/app:1.4.2` | Add a name |
| `docker push REGISTRY/app:1.4.2` | Upload |
| `docker history IMAGE` | Size of each layer |
| `docker image inspect IMAGE` | Settings, layers, platform |
| `docker save app:1.4.2 \| gzip > app.tgz` | Export for a machine without a network |
| `docker load -i app.tgz` | Import |

## Tags and digests

| | Tag `app:1.4.2` | Digest `app@sha256:...` |
|---|---|---|
| Can point to another image later | yes | never |
| Use for | People, finding a release | Deploying, signing, proving what ran |

```bash
docker inspect -f '{{index .RepoDigests 0}}' REGISTRY/app:1.4.2            # after a push or pull
docker buildx imagetools inspect REGISTRY/app:1.4.2 --format '{{.Manifest.Digest}}'
```

Tag every build with the commit SHA. Add a version tag for releases. Turn on immutable tags in the registry.

## Registry login

```bash
printf '%s' "$REGISTRY_TOKEN" | docker login REGISTRY -u USER --password-stdin
aws ecr get-login-password --region REGION \
  | docker login --username AWS --password-stdin ACCOUNT.dkr.ecr.REGION.amazonaws.com
docker logout REGISTRY
```

Without a credential helper, `~/.docker/config.json` holds the password in base64, which is not encryption. ECR logins last 12 hours.

## Clean up

| Command | Deletes |
|---|---|
| `docker system df -v` | Nothing. Shows what uses space |
| `docker container prune` | Stopped containers. **Destructive** |
| `docker image prune` | Images with no name |
| `docker image prune -a --filter "until=168h"` | All unused images older than 7 days |
| `docker builder prune --max-used-space 10GB` | Build cache above 10 GB |
| `docker system prune` | Stopped containers, unused networks, unnamed images, build cache. **Destructive** |
| `docker volume prune -a` | Every unused volume, **with its data**. **Destructive** |

A database volume counts as unused while its container is removed. List the volumes before you prune them.

## Limit log size

Docker keeps logs without a limit by default. They can fill the disk. In `/etc/docker/daemon.json`:

```json
{
  "log-driver": "json-file",
  "log-opts": { "max-size": "10m", "max-file": "3" },
  "live-restore": true
}
```

```bash
sudo dockerd --validate --config-file /etc/docker/daemon.json
sudo systemctl restart docker     # stops containers, unless live-restore was already on
```

Existing containers keep their old log settings. Create them again.
