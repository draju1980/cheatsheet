# Fundamentals

[Back to Networking](README.md)

## Layers

| OSI layer | Name | Examples | TCP/IP model |
| --- | --- | --- | --- |
| 7 | Application | HTTP, DNS, SSH | Application |
| 6 | Presentation | Encoding, encryption | Application |
| 5 | Session | Keeping a conversation open | Application |
| 4 | Transport | TCP, UDP, ports | Transport |
| 3 | Network | IP, routing | Internet |
| 2 | Data link | MAC addresses, switches | Link |
| 1 | Physical | Cables, signals | Link |

In daily work, "layer 4" means ports and "layer 7" means HTTP.

## TCP and UDP

| | TCP | UDP |
| --- | --- | --- |
| Connection | Handshake first | None |
| Delivery | Complete and in order | No guarantee |
| Used by | HTTP, SSH, databases | DNS, video, metrics, HTTP/3 |

The TCP handshake is SYN, SYN-ACK, ACK. It costs one round trip before any data, so use keep-alive and connection pools.

| Command | Use |
| --- | --- |
| `ss -s` | Socket counts by state |
| `ss -tan state time-wait` | Closed connections waiting to expire; normal |
| `ss -tan state close-wait` | The app is not closing sockets; many means a leak |

## IP ranges

| Range | Use |
| --- | --- |
| `10.0.0.0/8` | Private |
| `172.16.0.0/12` | Private: 172.16 to 172.31 only |
| `192.168.0.0/16` | Private |
| `127.0.0.0/8` | This machine |
| `169.254.0.0/16` | Link-local, including cloud metadata |
| `0.0.0.0/0` | Everything |

## CIDR

A bigger number after the slash is a smaller network. Addresses = 2^(32 − prefix).

| Prefix | Addresses | Usable | Usable in AWS |
| --- | --- | --- | --- |
| /16 | 65,536 | 65,534 | 65,531 |
| /20 | 4,096 | 4,094 | 4,091 |
| /24 | 256 | 254 | 251 |
| /26 | 64 | 62 | 59 |
| /27 | 32 | 30 | 27 |
| /28 | 16 | 14 | 11 |
| /32 | 1 | One host | Not a subnet |

AWS reserves five addresses in every subnet. A /16 splits into 4 × /18 or 256 × /24.

```bash
ipcalc 10.0.0.0/26
python3 -c "import ipaddress as i; print(*i.ip_network('10.0.0.0/16').subnets(new_prefix=18), sep='\n')"
```

- Make Kubernetes subnets large: with the AWS VPC CNI, every pod takes an address.
- Never overlap ranges between networks you may need to connect.

## Routing, ARP and interfaces

A switch connects machines in one network by MAC address. A router connects networks by IP. The default gateway handles everything outside your subnet.

| Command | Use |
| --- | --- |
| `ip -br a` | Interfaces and addresses |
| `ip -br link` | Interfaces, state and MAC |
| `ip route` | Route table; the most specific route wins |
| `ip route get 8.8.8.8` | Which route and source IP are used |
| `ip neigh` | ARP table: IP to MAC in this subnet |
| `sudo ip neigh flush dev eth0` | Clear stale entries, for example after a failover |

## NAT and DHCP

| Term | Meaning |
| --- | --- |
| Source NAT | Many private machines share one public IP to go out |
| Destination NAT | Traffic to a public IP and port goes to a private server |
| DHCP | Gives a machine its IP, mask, gateway and DNS, for a limited time |

NAT is not a firewall. Give databases a static IP or a DHCP reservation.

## Ports

| Port | Service | Port | Service |
| --- | --- | --- | --- |
| 22 | SSH | 5432 | PostgreSQL |
| 53 | DNS, UDP and TCP | 6379 | Redis |
| 80 / 443 | HTTP / HTTPS | 6443 | Kubernetes API |
| 3306 | MySQL | 30000–32767 | Kubernetes NodePort |

Ports below 1024 need root or `CAP_NET_BIND_SERVICE`. Clients connect from random high ports.

## Bind address

| App listens on | Who can connect |
| --- | --- |
| `127.0.0.1:5000` | Only this machine, or this container |
| `0.0.0.0:5000` | Everyone who can reach the host |
| `10.0.1.5:5000` | Only through that address |

In a container, listen on `0.0.0.0`. Never bind a database to `0.0.0.0` on a public server.

## Latency, bandwidth, throughput

| Term | Meaning | Measure |
| --- | --- | --- |
| Latency | Time for one round trip | `ping -c 10 HOST` |
| Bandwidth | Most the link can carry | Link specification |
| Throughput | What you really get | `iperf3 -s` on one side, `iperf3 -c HOST` on the other |

Twenty calls at 80 ms each take 1.6 s, whatever the bandwidth. Fix chatty apps with fewer round trips, or move the services closer together.
