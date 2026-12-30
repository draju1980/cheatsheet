# Swarm networking

[Back to Swarm](README.md)

## Networks

| Network | Is |
|---|---|
| Own **overlay** | Services on all nodes talk to each other by name |
| `ingress` | Made by Swarm. Brings published ports to the tasks |
| `docker_gwbridge` | On each node. The way out to the internet |

```bash
docker network create -d overlay --opt encrypted --internal back
docker network create -d overlay --attachable tools        # normal containers may join too
docker network ls --filter driver=overlay
docker network inspect --verbose back                       # services, tasks, addresses of all nodes
```

A worker sees an overlay network only when it runs a task in it. This is normal.

| Option | Means |
|---|---|
| `--opt encrypted` | Traffic between nodes is encrypted (IPsec). **Without it, anybody in the network can read it.** Costs some speed |
| `--internal` | No way out |
| `--attachable` | `docker run --network` works. Good for tests, but it opens the network a little |
| `--subnet 10.30.0.0/24` | Fixed range |

A `/24` has room for about 250 addresses. Each task needs one, and each service one more, and during an update there are more of them. For large services take a `/22`.

Keep encrypted networks up to date: Docker 29.8.2 and 29.9.0 fixed holes in them. In one, forged packets could be put in. In the other, some traffic could go out unencrypted.

## Names

| Name | Gives |
|---|---|
| `api` | One virtual address (VIP). Swarm spreads the connections |
| `tasks.api` | The addresses of all tasks |
| `shop_api` | The full name, with the stack |

```bash
docker run --rm --network tools nicolaka/netshoot dig +short tasks.api
```

The VIP spreads **connections**, not requests. With long connections (gRPC, database pools) one task can get everything. Then use `endpoint_mode: dnsrr`, or a proxy such as Traefik.

`dnsrr` cannot publish ports in `ingress` mode, only in `host` mode.

## Published ports

| Mode | How | Client address |
|---|---|---|
| `ingress` (default) | The port is open on **every** node, also without a task there. Swarm sends it on | **Lost.** The app sees `10.0.0.x` |
| `host` | Only on nodes with a task. One task for each node and port | Kept |

```yaml
services:
  proxy:
    image: traefik:v3.6
    ports:
      - { target: 443, published: 443, mode: host }
    deploy:
      mode: global
      placement:
        constraints: [node.labels.edge == true]
```

This is the usual form: a reverse proxy in `host` mode on two or three edge nodes, and a load balancer or DNS in front. Only the proxy publishes ports.

`ports: ["5432:5432"]` opens the database on **all** nodes, and goes around `ufw`. Services in the same overlay network need no published port.

## From outside

HTTPS and routing by host name: [traefik.md](traefik.md), with a complete stack.

A load balancer in front may use every node as a target in `ingress` mode, also nodes on `drain`. In `host` mode only those with a task, so give it a health check.

## Runbook: services cannot reach each other

1. Same network? `docker service inspect -f '{{json .Spec.TaskTemplate.Networks}}' NAME`
2. Does the name resolve?

   ```bash
   docker exec CONTAINER getent hosts api
   docker exec CONTAINER getent ahosts tasks.api
   ```

3. Does it work on the same node, but **not between nodes**? Then it is the network between the servers:

   | Check | How |
   |---|---|
   | Port 4789/udp and 7946 open | `sudo tcpdump -ni eth0 udp port 4789` on both nodes, while you test |
   | Small packets work, large ones hang | **MTU.** VXLAN needs 50 bytes, and with encryption 76. Docker knows this for a normal network of 1500: containers get 1450 or 1424. In a VPN or cloud with 1450, make the network with `--opt com.docker.network.driver.mtu=1400` |
   | Encrypted network | IP protocol 50 (ESP) must be open too |
   | VMs on VMware, or some network cards | Checksum error: `sudo ethtool -K eth0 tx-checksum-ip-generic off`. Or NSX uses 4789: another `--data-path-port` |

4. Does the app listen on `0.0.0.0`, not on `127.0.0.1`?
5. Connections die after 15 minutes without traffic: the VIP forgets them. Set TCP keepalive below 900 seconds in the app: `--sysctl net.ipv4.tcp_keepalive_time=600`.

## Runbook: published port does not answer

1. `docker service ls`: are the replicas there? `docker service ps NAME`
2. On a node with a task, and on one without: `curl -v http://127.0.0.1:8080`
3. Works only on nodes with a task? Mode is `host`, or 7946 and 4789 are closed.
4. Works nowhere? Wrong `target`, or the app listens on `127.0.0.1`.
5. The kernel needs `ip_vs`: `lsmod | grep ip_vs`. Small cloud kernels may lack it. Then use `mode: host` and `endpoint_mode: dnsrr`.
