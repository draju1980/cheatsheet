# Network

[Back to Linux](README.md) · Deeper topics: [Networking](../networking/README.md)

## Addresses, ports and paths

| Command | Use |
| --- | --- |
| `ip -br a` | Interfaces and IPs, brief |
| `curl https://checkip.amazonaws.com` | Public IP as seen from outside |
| `sudo ss -tulnp` | All listening TCP and UDP ports with process |
| `sudo ss -ltnp 'sport = :8080'` | Who owns port 8080 |
| `sudo lsof -i :8080` | Same answer with lsof |
| `nc -zv HOST 5432` | Test a TCP port; not reliable for UDP |
| `ping -c 4 HOST` | Latency and loss; ICMP is often blocked |
| `traceroute HOST` | Hops; only stars all the way to the end matter |
| `mtr -rw HOST` | Loss per hop, as a report for tickets |

- `0.0.0.0` accepts connections from anywhere; `127.0.0.1` accepts local ones only.
- /24 is 256 addresses, /16 is 65,536, /32 is one.
- **Refused** is instant: check the service and its bind address.
- **Timed out** is silence: check the security group, NACL, firewall and route.

## Common ports

| Port | Service |
| --- | --- |
| 22 | SSH |
| 53 | DNS, UDP and TCP |
| 80 / 443 | HTTP / HTTPS |
| 3306 | MySQL |
| 5432 | PostgreSQL |
| 6379 | Redis |
| 27017 | MongoDB |
| 9090 / 3000 | Prometheus / Grafana |

## DNS and HTTP

| Command | Use |
| --- | --- |
| `getent hosts NAME` | What apps really get, including `/etc/hosts` |
| `dig +short NAME` | DNS answer only; skips `/etc/hosts` |
| `dig NAME` | Full answer with TTL |
| `dig @8.8.8.8 NAME` | Ask a specific server |
| `resolvectl status` | Upstream DNS servers on Ubuntu |
| `curl -v URL` | See DNS, TCP, TLS and HTTP steps |
| `curl -I URL` | Response headers only |

Time each step. A small `tls` with a large `total` means the app is slow, not the network:

```bash
curl -s -o /dev/null -w 'dns %{time_namelookup}  tcp %{time_connect}  tls %{time_appconnect}  total %{time_total}\n' https://api.example.com
```

## Host firewall

Allow SSH **before** enabling, or you lock yourself out.

```bash
sudo ufw allow OpenSSH
sudo ufw allow 443/tcp
sudo ufw allow from 10.0.0.0/16 to any port 9100 proto tcp
sudo ufw enable
sudo ufw status numbered
sudo ufw delete 3                       # delete by rule number
sudo iptables -L -n -v --line-numbers   # top to bottom, first match wins
```

Ports published by Docker bypass UFW. Bind internal ones to localhost: `docker run -p 127.0.0.1:6379:6379 redis`.

## Runbook: address already in use

```bash
sudo ss -ltnp 'sport = :8080'
ps -fp PID                                         # what is it, who started it?
kill PID                                           # sudo if it is another user's
sudo systemctl start SERVICE
```

## Runbook: app can't reach its database

Test from the app server, layer by layer.

```bash
getent hosts db.internal                           # 1. DNS: right IP?
nc -zv db.internal 5432                            # 2. timeout = network; refused = service
psql -h db.internal -U APPUSER DB                  # 3. login, SSL, connection limit
sudo ss -tn state established '( dport = :5432 )' | tail -n +2 | wc -l   # connections from here
```

"Too many clients" means the pool is too big. Shrink it, or add PgBouncer.
