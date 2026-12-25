# Proxies and load balancing

[Back to Networking](README.md)

## Who does what

| Component | Works for | Main job |
| --- | --- | --- |
| Forward proxy | Clients | Controls and logs outbound traffic |
| Reverse proxy | Servers | TLS, routing, caching in front of apps |
| Load balancer | Servers | Spreads traffic over healthy backends |
| API gateway | Servers | Authentication, rate limits, routing for APIs |
| CDN | Servers | Caches content close to users |

Use a forward proxy from a shell:

```bash
export HTTPS_PROXY=http://proxy.internal:3128
export NO_PROXY=localhost,127.0.0.1,.internal
```

Without `NO_PROXY`, internal calls also go to the proxy and fail.

## Layer 4 or layer 7

| | Layer 4 | Layer 7 |
| --- | --- | --- |
| Sees | IPs and ports | Host, path, headers, cookies |
| Routes by path | No | Yes |
| Good for | Databases, raw TCP, static IPs | Web apps and APIs |
| AWS | NLB | ALB |

Behind a layer 7 proxy, the app sees the proxy's IP. Read the client IP from `X-Forwarded-For` and the scheme from `X-Forwarded-Proto`, and trust them only from your own proxy.

## Balancing methods

| Method | Good for |
| --- | --- |
| Round robin | Similar requests and servers |
| Least connections | Requests that take very different times |
| Weighted | Servers of different sizes |
| Hash of client IP | Keeping a client on one server |

Prefer stateless apps with sessions in Redis over sticky sessions.

## Health checks

- Check the app, not only the port: a `/health` page that can really serve a request.
- Do not check every dependency, or one slow service takes all servers out.
- Let a server finish its open requests before removing it (connection draining).

```bash
aws elbv2 describe-target-health --target-group-arn ARN \
  --query 'TargetHealthDescriptions[].[Target.Id,TargetHealth.State,TargetHealth.Reason]' --output table
```

## Where TLS ends

| Setup | Load balancer to app | Path routing |
| --- | --- | --- |
| Termination | Plain HTTP | Yes |
| Pass-through | Encrypted; the app holds the certificate | No |
| Re-encryption | Encrypted again | Yes |

## Minimal Nginx reverse proxy

```nginx
upstream app {
    server 10.0.1.10:8080;
    server 10.0.1.11:8080;
    keepalive 32;
}

server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://app;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 60s;
    }
}
```

## CDN

| Command | Use |
| --- | --- |
| `curl -sI URL` | Look at `x-cache`, `age` and `cache-control` |
| `aws cloudfront create-invalidation --distribution-id ID --paths '/index.html'` | Remove a cached path after a deploy |

- Put a version in static file names, then cache them for a long time.
- Never cache pages with personal data.
- Block direct access to the origin, or attackers go around the CDN.

## Runbook: random 502s

About 1% of requests fail and the app logs show nothing.

1. In the load balancer log, check who made the error. In an ALB log, `elb_status_code` 502 with `target_status_code` `-` means the app never gave a valid answer.
2. Compare the times with deploys, scaling and pod restarts.
3. Fix the cause:

| Cause | Fix |
| --- | --- |
| App closes idle connections before the load balancer does | Make the app's keep-alive timeout longer: 65 s or more for an ALB at 60 s |
| Pods stop before their traffic is moved away | `preStop` sleep and connection draining |
| App crashes under load | Memory limits, app logs from before the crash |

Alert on load balancer 5xx errors, not only on app errors.
