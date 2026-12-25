# Networking

Quick on-server commands are in [linux/network.md](../linux/network.md). This folder goes deeper: DNS, TLS, load balancers, AWS, Docker and Kubernetes. Cloud examples use AWS.

## Files

| File | What it covers |
| --- | --- |
| [fundamentals.md](fundamentals.md) | Layers, TCP and UDP, CIDR, routing, NAT, ports |
| [dns.md](dns.md) | Records, TTL, dig, planning a DNS change |
| [http-tls.md](http-tls.md) | Methods, status codes, curl, certificates |
| [load-balancing.md](load-balancing.md) | Proxies, layer 4 and 7, health checks, CDN, random 502s |
| [aws.md](aws.md) | VPC, subnets, gateways, security groups, endpoints, private access |
| [docker.md](docker.md) | Network drivers, port publishing |
| [kubernetes.md](kubernetes.md) | Services, ingress, CoreDNS, network policies |
| [troubleshooting.md](troubleshooting.md) | ping, mtr, nc, ss, tcpdump, iptables, site down, slow site |

## Read the error first

| Error | Meaning | Check | More |
| --- | --- | --- | --- |
| `Connection refused` | The host answered; nothing listens on that port | Process and bind address: `sudo ss -tlnp` | [troubleshooting](troubleshooting.md#refused-timed-out-or-no-route) |
| `Connection timed out` | Packets dropped on the way | Security group, NACL, firewall, route | [troubleshooting](troubleshooting.md#refused-timed-out-or-no-route) |
| `No route to host` | No path, or a firewall rejects it | `ip route get IP`, host firewall | [troubleshooting](troubleshooting.md#refused-timed-out-or-no-route) |
| `Could not resolve host` | DNS | `dig NAME`, `getent hosts NAME` | [dns](dns.md#query-dns) |
| `certificate has expired` | TLS certificate | `openssl s_client` | [http-tls](http-tls.md#check-a-certificate) |
| `unable to get local issuer certificate` | Missing intermediate, or private CA not trusted | Certificate chain | [http-tls](http-tls.md#check-a-certificate) |
| 502 | Proxy got a bad answer from the app | App crashed or closed the connection | [load-balancing](load-balancing.md#runbook-random-502s) |
| 503 | No healthy backend | Health checks, pods ready | [http-tls](http-tls.md#status-codes) |
| 504 | App too slow to answer | Slow dependency, proxy timeout | [http-tls](http-tls.md#status-codes) |

## Which layer is broken

Test from the bottom up, **from the machine that has the problem**.

| Layer | Question | Command |
| --- | --- | --- |
| 3, network | Is there a path? | `ip route get IP`, `ping -c 4 IP` |
| 4, transport | Is the port open? | `nc -zv -w 3 HOST PORT` |
| DNS | Right address? | `getent hosts NAME` |
| TLS | Valid certificate? | `openssl s_client` |
| 7, application | What does it answer? | `curl -v URL` |
