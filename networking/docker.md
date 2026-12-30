# Docker networking

[Back to Networking](README.md)

This moved to the Docker folder:

| File | Covers |
| --- | --- |
| [docker/networking.md](../docker/networking.md) | One host: networks, names, published ports, firewall, address ranges, MTU, runbooks |
| [docker/swarm/networking.md](../docker/swarm/networking.md) | Several hosts: overlay networks, load balancing, ports between nodes |
| [docker/swarm/traefik.md](../docker/swarm/traefik.md) | HTTPS and routing by host name |

The most important things:

- Make your own network. Only there do containers find each other **by name**.
- `localhost` in a container is the container itself.
- `-p 8080:80` is open to **everybody**, and goes around `ufw`. Use `-p 127.0.0.1:8080:80`.
