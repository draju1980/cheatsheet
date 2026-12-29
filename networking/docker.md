# Docker networking

[Back to Networking](README.md)

Images, containers and Compose are in [docker/](../docker/README.md).

## Drivers

| Driver | Use |
| --- | --- |
| Your own bridge | The normal choice: containers find each other by name |
| Default bridge | No name lookup; avoid |
| `host` | Shares the host's network; no isolation, no port mapping |
| `none` | No network |
| `overlay` | Containers across several hosts (Swarm) |

Docker Compose creates a bridge for each project, so services reach each other by service name.

## Commands

| Command | Use |
| --- | --- |
| `docker network ls` | List networks |
| `docker network create app-net` | Create one |
| `docker run -d --name db --network app-net IMAGE` | Start a container in it |
| `docker network connect app-net CONTAINER` | Add a running container |
| `docker network inspect app-net` | Members and their IPs |
| `docker port CONTAINER` | Published ports |

Test a name from inside a network:

```bash
docker run --rm --network app-net alpine ping -c 1 db
```

## Publish a port

| Form | Reachable from |
| --- | --- |
| `-p 8080:80` | Everywhere: host port 8080 to container port 80 |
| `-p 127.0.0.1:8080:80` | This host only |
| `EXPOSE 80` in a Dockerfile | Nowhere; it is only documentation |

Published ports bypass UFW. Never publish a database port on a public server.

## Runbook: cannot reach a container

```bash
docker ps                                        # running? port shown as 0.0.0.0:8080->80/tcp?
docker port CONTAINER
curl -v http://localhost:8080                    # from the host
docker logs --tail 50 CONTAINER

# tools inside the container's own network, even if its image has none:
docker run --rm --network container:CONTAINER nicolaka/netshoot ss -tlnp
```

| Finding | Fix |
| --- | --- |
| No port shown | Add `-p` |
| App listens on `127.0.0.1` | Make it listen on `0.0.0.0` |
| Listens on another port | Correct the right-hand side of `-p` |
| Name does not resolve | Put both containers on the same network you created |
