# HTTP and TLS

[Back to Networking](README.md)

## Methods

| Method | Does | Safe to retry |
| --- | --- | --- |
| GET, HEAD | Read | Yes |
| PUT | Replace | Yes |
| DELETE | Remove | Yes |
| PATCH | Change part | Not always |
| POST | Create or trigger | No, unless the API supports an idempotency key |

## Status codes

| Code | Meaning | Look at |
| --- | --- | --- |
| 301 / 302 | Moved permanently / temporarily | Redirect rules |
| 400 | Bad request | The client's request |
| 401 | Not logged in | Token or credentials |
| 403 | Logged in, not allowed | Permissions, WAF |
| 404 | Not found | Path, routing rule |
| 429 | Too many requests | Rate limit |
| 500 | The app failed | App logs |
| 502 | Bad answer from the app | App down, crashed or closed the connection |
| 503 | No healthy backend, or overloaded | Health checks, capacity |
| 504 | The app did not answer in time | Slow query, proxy timeout |

## HTTP versions

| Version | Runs on | Notes |
| --- | --- | --- |
| HTTP/1.1 | TCP | One request at a time per connection |
| HTTP/2 | TCP | Many requests on one connection; used by gRPC |
| HTTP/3 | QUIC over UDP | Open UDP 443 in the firewall |

## Debug with curl

| Command | Use |
| --- | --- |
| `curl -v URL` | Every step: DNS, TCP, TLS, headers |
| `curl -I URL` | Headers only |
| `curl -L URL` | Follow redirects |
| `curl -s -o /dev/null -w '%{http_code}\n' URL` | Status code only |
| `curl --resolve NAME:443:IP https://NAME/` | Test one backend, skipping DNS |
| `curl -H 'Host: NAME' http://IP/` | Test a virtual host by IP |
| `curl --max-time 5 URL` | Do not hang |
| `curl -X POST -H 'Content-Type: application/json' -d '{"a":1}' URL` | Send JSON |
| `curl --http2 -I URL` | Try HTTP/2 |

Do not use `-k` in scripts: it hides certificate problems.

```bash
curl -s -o /dev/null -w 'dns %{time_namelookup}  tcp %{time_connect}  tls %{time_appconnect}  first byte %{time_starttransfer}  total %{time_total}\n' URL
```

The times add up from left to right. The biggest jump is the slow step.

## Check a certificate

```bash
host=example.com
echo | openssl s_client -connect "$host:443" -servername "$host" 2>/dev/null |
  openssl x509 -noout -subject -issuer -enddate -ext subjectAltName

# is the full chain sent? look for "Verify return code: 0 (ok)"
echo | openssl s_client -connect "$host:443" -servername "$host" -showcerts 2>/dev/null |
  grep -E ' s:| i:|Verify return code'

# exits 1 if it expires within 14 days: good for a cron alert
echo | openssl s_client -connect "$host:443" -servername "$host" 2>/dev/null |
  openssl x509 -noout -checkend $((14 * 86400))
```

| Problem | Fix |
| --- | --- |
| Expired | Renew, and check that the server loaded the new file |
| Name mismatch | The name must be in the Subject Alternative Names |
| Browsers work, other clients fail | Server is not sending the intermediate certificate |
| Private CA | Install the CA on the client; do not turn verification off |

Check that a certificate and key belong together; the two hashes must match:

```bash
openssl x509 -in cert.pem -noout -pubkey | sha256sum
openssl pkey -in key.pem -pubout | sha256sum
```

## Renewal

Automate it with ACM, cert-manager or Certbot. Public certificates are getting shorter, so yearly renewal by hand no longer works:

| Issued from | Longest lifetime |
| --- | --- |
| 15 March 2026 | 200 days |
| 15 March 2027 | 100 days |
| 15 March 2029 | 47 days |

## TLS handshake

1. The client says hello and names the host it wants (SNI).
2. The server sends its certificate chain.
3. The client checks the chain, the name and the dates.
4. Both sides create a shared session key, and all data is encrypted with it.

Allow only TLS 1.2 and 1.3. The private key never leaves the server.
