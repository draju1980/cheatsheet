# Containers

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

## More

| About | File |
|---|---|
| Memory, CPU and other limits | [resources.md](resources.md) |
| Volumes, bind mounts, disk space | [storage.md](storage.md) |
| Images, tags, registries, clean-up | [images.md](images.md) |
| Engine settings, log size | [daemon.md](daemon.md) |
| Networks and ports | [networking.md](networking.md) |
