# DNS

[Back to Networking](README.md)

## How a name is resolved

1. The machine checks `/etc/hosts`, then its local cache.
2. It asks the resolver listed in `/etc/resolv.conf`.
3. If the resolver has no cached answer, it asks the root, then `.com`, then the domain's own name servers.
4. The answer is cached for the length of the TTL.

The order of step 1 and 2 is set in `/etc/nsswitch.conf`: `hosts: files dns`.

## Records

| Record | Points to |
| --- | --- |
| A / AAAA | IPv4 / IPv6 address |
| CNAME | Another name; not allowed at the root of a domain |
| ALIAS (Route 53 and others) | A load balancer or CDN, also at the root |
| MX | Mail servers |
| TXT | Verification, SPF, DKIM |
| NS | The name servers of a zone |
| CAA | Which CAs may issue certificates |

## Query DNS

| Command | Use |
| --- | --- |
| `dig NAME` | Answer, TTL, status and which server replied |
| `dig +short NAME` | Answer only |
| `dig NAME MX` | One record type |
| `dig @8.8.8.8 NAME` | Ask a specific resolver |
| `dig NS DOMAIN +short` | Find the authoritative servers |
| `dig @NAMESERVER NAME` | The real current record, no cache |
| `dig +trace NAME` | Full path from the root |
| `dig -x IP` | Reverse lookup |
| `getent hosts NAME` | What apps get, including `/etc/hosts` |
| `sudo resolvectl flush-caches` | Clear the local cache on Ubuntu |

| Status | Meaning |
| --- | --- |
| `NOERROR` | The query worked; the answer can still be empty |
| `NXDOMAIN` | The name does not exist |
| `SERVFAIL` | The resolver failed: upstream or DNSSEC problem |
| `REFUSED` | That server will not answer you |

## Runbook: some users still see the old address

```bash
dig +short api.example.com                       # your resolver
dig +short @8.8.8.8 api.example.com              # a public resolver
dig NS example.com +short                        # find the authoritative servers
dig +short @NAMESERVER api.example.com           # the truth
dig api.example.com | grep -A 1 'ANSWER SECTION' # TTL = seconds left in the cache
```

- Authoritative server is wrong: fix the record.
- Only some resolvers are wrong: wait for the TTL to run out.
- `dig` is right but the app is wrong: check `getent hosts NAME` and `/etc/hosts`.

## Change a record safely

1. At least one old TTL before the change, lower the TTL to 60.
2. Wait for the old TTL to pass.
3. Change the record.
4. Keep the old servers running until their traffic stops.
5. Raise the TTL again.

DNS changes are not pushed out. Caches expire.
