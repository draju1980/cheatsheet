# Troubleshooting

[Back to Networking](README.md)

Always test from the machine or pod that has the problem. Firewalls depend on the source.

## Refused, timed out or no route

| Error | What happened | Check |
| --- | --- | --- |
| Refused | The host answered: nothing listens there | Process running? Right port? Bound to `127.0.0.1`? |
| Timed out | No answer: packets dropped | Security group, NACL, host firewall, route |
| No route to host | No path, host down, or firewall rejects | `ip route get IP`, `ip neigh`, `firewalld` |

Do not touch the firewall for "refused". Do not restart the app for "timed out".

## Test a path

| Command | Use |
| --- | --- |
| `ping -c 4 HOST` | Reachability, latency, loss; often blocked |
| `mtr -rwc 100 HOST` | Loss and latency per hop |
| `traceroute -T -p 443 HOST` | Path using TCP 443, when ICMP or UDP is blocked; needs `sudo` |
| `nc -zv -w 3 HOST PORT` | Is the TCP port open? |
| `ip route get IP` | Which route is used |

No `nc` installed? Bash can do it:

```bash
timeout 3 bash -c '</dev/tcp/HOST/PORT' && echo open || echo closed
```

- A failed ping does not prove a host is down. A good ping does not prove the app works.
- Stars in the middle of a trace are normal. Loss matters only if it starts at a hop and continues to the end.

## Sockets

| Command | Use |
| --- | --- |
| `sudo ss -tlnp` | Listening TCP ports, bind address and process |
| `sudo ss -ulnp` | Listening UDP ports |
| `ss -tn state established '( dport = :5432 )'` | Open connections to a database |
| `ss -s` | Totals by state |
| `sudo lsof -i :8080` | Who uses a port |

Without `sudo` you do not see other users' processes.

```bash
ss -tan state close-wait | tail -n +2 | wc -l    # a growing number is a leak in the app
```

## tcpdump

Always use a filter and a packet count.

```bash
sudo tcpdump -i any -nn -c 20 host 10.0.4.9 and port 443
sudo tcpdump -i any -nn -c 1000 -w out.pcap port 443      # open in Wireshark
sudo tcpdump -i any -nn -A -c 20 port 8080                # show plain HTTP
```

| You see | Meaning |
| --- | --- |
| `[S]`, `[S.]`, `[.]` | Normal handshake |
| `[S]` again and again | No answer: dropped on the way |
| `[S]` then `[R.]` | Refused |
| `[F.]` | Normal close |

Captures can hold passwords and tokens. Treat the file as a secret and delete it afterwards.

## Host firewall

```bash
sudo iptables -L -n -v --line-numbers            # filter rules
sudo iptables -t nat -L -n -v                    # NAT: Docker and Kubernetes rules
sudo iptables -D INPUT 3                         # DESTRUCTIVE: delete INPUT rule 3
sudo nft list ruleset                            # newer systems
```

- The first match wins, so a rule added after a DROP does nothing.
- **Never flush the rules (`iptables -F`) on a Docker or Kubernetes host.** It breaks every container.

## Runbook: the website is down

Scope it first: everyone or some users, all pages or one, since when, **what changed**?

```bash
host=www.example.com
dig +short "$host"                                        # 1. DNS
nc -zv -w 3 "$host" 443                                   # 2. port
echo | openssl s_client -connect "$host:443" -servername "$host" 2>/dev/null |
  openssl x509 -noout -enddate                            # 3. certificate
curl -sv -o /dev/null "https://$host/" 2>&1 | grep '^< HTTP'   # 4. status code
```

| Result | Next |
| --- | --- |
| Wrong or no IP | [DNS](dns.md) |
| Timed out | Security group, load balancer, route |
| Certificate error | [Certificates](http-tls.md#check-a-certificate) |
| 502 / 503 | Load balancer target health, then app logs |
| 504 | Slow dependency or timeout |

If a recent change is the likely cause, roll back first and investigate after.

## Runbook: the website is slow

Measure before you add servers.

```bash
curl -s -o /dev/null -w 'dns %{time_namelookup}  tcp %{time_connect}  tls %{time_appconnect}  first byte %{time_starttransfer}  total %{time_total}\n' https://www.example.com/
```

| Slow step | Look at |
| --- | --- |
| dns | Resolver, TTL |
| tcp or tls | Distance, network, CDN |
| first byte | App, database, downstream calls |
| total, after a fast first byte | Large response, bandwidth |

For a slow first byte: check p99 latency, traces and the slow query log, then `EXPLAIN` the query. Compare with the last deploy.

## Runbook: the app cannot reach its database on AWS

```bash
getent hosts db.internal                         # 1. private IP?
nc -zv -w 3 db.internal 5432                     # 2. port, from the app itself
psql -h db.internal -U APPUSER DB                # 3. login
```

| Result | Fix |
| --- | --- |
| Timed out | Allow the app's security group in the [database's group](aws.md#security-group-or-nacl); then NACLs and routes |
| Refused | Database stopped, or wrong port |
| Password failed | Secret, or `pg_hba.conf` |
| Too many clients | Connection pool too big |

Do not open the database to the whole VPC as a quick fix.
