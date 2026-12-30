# Docker networking

[Back to Docker](README.md)

Several servers: [swarm/networking.md](swarm/networking.md). Networks in general: [networking/](../networking/README.md).

## Kinds

| Driver | Use |
|---|---|
| **Own bridge** | The normal choice. Containers find each other **by name** |
| Default bridge (`docker0`) | What you get without `--network`. **No names.** Avoid it |
| `host` | The network of the host. No isolation, `-p` does nothing. For special speed needs |
| `none` | No network at all. Good for jobs that work only on files |
| `macvlan`, `ipvlan` | The container has its own address in your office network. For old software and appliances |
| `overlay` | Several hosts, with Swarm |
| `container:NAME` | Share the network of another container. For debugging and sidecars |

## Commands

| Command | Use |
|---|---|
| `docker network ls` | List |
| `docker network create app` | New bridge |
| `docker network create --internal db` | **No way to the internet** |
| `docker network create --subnet 10.50.0.0/24 app` | Fixed range |
| `docker run --network app --name api IMAGE` | Start in it |
| `docker run --network app --network db IMAGE` | In two networks |
| `docker network connect --alias cache app NAME` | Add a running container, with a second name |
| `docker network disconnect app NAME` | Take it out |
| `docker network inspect app` | Range, members, addresses |
| `docker port NAME` | Published ports |
| `docker network prune` | Remove unused ones |

## Names

In your own network, Docker answers DNS on `127.0.0.11`:

| Name | Works |
|---|---|
| Container name, `--network-alias`, Compose service name | Yes, in the same network |
| Same alias on several containers | All addresses. A simple load balancer |
| Name of the host | `host.docker.internal`. On Linux add `--add-host host.docker.internal:host-gateway` |
| Company names | Goes on to the DNS servers of the host. Wrong ones? `--dns 10.0.0.2`, or `dns` in [daemon.md](daemon.md) |

`localhost` in a container is **the container itself**. To reach another container use its name, to reach the host use `host.docker.internal`, and the service there must not listen on `127.0.0.1` only.

## Publish ports

| Form | Reachable from |
|---|---|
| `-p 8080:80` | **Everywhere**, IPv4 and IPv6 |
| `-p 127.0.0.1:8080:80` | This machine only |
| `-p 10.0.0.5:8080:80` | This address only |
| `-p 8080:80/udp` | UDP |
| `-p 80` | A free port on the host. See it with `docker port` |
| `EXPOSE 80` in a Dockerfile | Nowhere. It is only a note |

Containers in the same network need **no** published port to talk to each other.

**Published ports go around `ufw` and `firewalld`.** Never publish a database on a public server. How to filter: [firewall](daemon.md#firewall).

What is open to the world on this host?

```bash
docker ps --format '{{.Names}}\t{{.Ports}}' | grep -E '0\.0\.0\.0|\[::\]'
```

## Separate things

```yaml
services:
  proxy:
    image: nginx:1.29-alpine
    ports: ["127.0.0.1:8080:80"]
    networks: [front]
  api:
    image: registry.example.com/shop/api:1.4.2
    networks: [front, back]
  db:
    image: postgres:18-alpine
    networks: [back]
networks:
  front:
  back:
    internal: true
```

The proxy cannot reach the database, and the database cannot reach the internet. A break-in gets less far. An `internal` network also stops outgoing calls, such as updates and webhooks.

Containers in one network can reach **all** ports of each other. There are no finer rules, so make more networks.

## How a packet goes

```text
Incoming:  client -> host:8080 -> DNAT -> bridge -> container:80
Outgoing:  container -> bridge -> address of the host (masquerade) -> internet
```

```bash
ip -br addr show type bridge                                  # docker0, br-xxxx: one for each network
sudo iptables -t nat -L DOCKER -nv                            # published ports
sudo iptables -L DOCKER-USER -nv                              # your own rules
sudo nft list ruleset | grep -A20 docker                      # with the nftables backend
sysctl net.ipv4.ip_forward                                    # must be 1
```

## Debug

Most images have no tools. Use a second container in the **same** network:

```bash
docker run --rm -it --network container:NAME nicolaka/netshoot
# inside: ss -tlnp, ip addr, dig api, curl -v http://api:8080, tcpdump -ni eth0 port 8080
```

From the host, without another image:

```bash
PID=$(docker inspect -f '{{.State.Pid}}' NAME)
sudo nsenter -t "$PID" -n ss -tlnp
sudo nsenter -t "$PID" -n tcpdump -ni eth0 -c 20
```

## Runbook: cannot reach a container

1. Does it run, and is the port shown? `docker ps`
2. From the host: `curl -v http://127.0.0.1:8080`
3. Does the app listen, and where? `docker run --rm --network container:NAME nicolaka/netshoot ss -tlnp`

| Finding | Fix |
|---|---|
| No port in `docker ps` | Add `-p` |
| App listens on `127.0.0.1` | Make it listen on `0.0.0.0` |
| Listens on another port | Correct the **right** side of `-p` |
| Works on the host, not from outside | Firewall of the cloud, or bound to `127.0.0.1` |
| `Connection refused` between containers | They use `localhost` and not the name, or the app is not ready yet |
| `could not resolve host: api` | Not in the same **own** network. The default bridge has no names |
| `Bind for 0.0.0.0:8080 failed: port is already allocated` | `docker ps --filter publish=8080`, or `sudo ss -tlnp 'sport = :8080'` |

## Runbook: container has no internet

```bash
docker run --rm alpine:3 ping -c2 1.1.1.1                     # 1. network?
docker run --rm alpine:3 nslookup example.com                 # 2. DNS?
docker run --rm --network host alpine:3 ping -c2 1.1.1.1      # 3. does the host work?
```

| Finding | Fix |
|---|---|
| 1 fails, 3 works | `sysctl net.ipv4.ip_forward` must be 1. Did somebody reload the firewall (`iptables -F`, `firewall-cmd --reload`)? `sudo systemctl restart docker` makes the rules again |
| 1 works, 2 fails | DNS. Set `dns` in `daemon.json` |
| Network is `internal` | That is what it is for |
| Small answers come, large ones hang, `TLS handshake timeout` | **MTU.** In a VPN or cloud smaller than 1500: `docker network create --opt com.docker.network.driver.mtu=1400 app`, or `"mtu": 1400` in `daemon.json` for the default bridge |
| Works, but not to one company network | Same address range. See below |

## Address ranges

Docker takes `172.17.0.0/16`, `172.18.0.0/16` and so on for each new network. Does your VPN use the same ones? Then parts of the company cannot be reached from this host.

```bash
docker network ls -q | xargs docker network inspect -f '{{.Name}} {{range .IPAM.Config}}{{.Subnet}} {{end}}'
ip route
```

Choose your own with `default-address-pools` in [daemon.md](daemon.md#a-good-daemonjson). It counts only for **new** networks, so create the old ones again: `docker compose down && docker compose up -d`.

`all predefined address pools have been fully subnetted`: too many networks. `docker network prune`, or smaller ones (`size: 24`).

## IPv6

```bash
docker network create --ipv6 app6
docker network create --ipv6 --subnet 2001:db8:1::/64 app6
```

Without a subnet, Docker takes private addresses (`fd..`), and changes them to the address of the host on the way out. If the host has IPv6, published ports are open there too. **Check the IPv6 rules of your firewall.**

## An own address in the office network

```bash
docker network create -d macvlan --subnet 192.168.1.0/24 --gateway 192.168.1.1 \
  --ip-range 192.168.1.240/28 -o parent=eth0 lan
docker run -d --network lan --ip 192.168.1.241 IMAGE
```

- Keep the range out of DHCP.
- The **host itself cannot reach** these containers. This is how macvlan works.
- Does not work on WLAN, and in most clouds. Try `ipvlan` there.
- There is no `-p` and no firewall by Docker. All ports of the container are open in the LAN.
