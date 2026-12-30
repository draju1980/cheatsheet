# Ingress controller: NGINX

[Back to Kubernetes](README.md)

An Ingress is only a rule. The **controller** is the program that does the work: a reverse proxy in the cluster, with one public address for many services.

```text
Internet -> DNS -> cloud load balancer -> ingress controller pods -> your pods
```

The Ingress and Gateway API objects themselves: [resources/ingress.md](resources/ingress.md).

## Read this first: which NGINX?

| Project | State |
|---|---|
| **ingress-nginx** (`kubernetes/ingress-nginx`), this page | **Retired since March 2026.** Last versions: chart 4.15.1, controller 1.15.1. It still runs, but nobody fixes security holes |
| NGINX Ingress Controller (`nginx/kubernetes-ingress`), by F5 | Maintained. **Other annotations**, so not a simple exchange |
| NGINX Gateway Fabric, by F5 | Maintained. For the Gateway API |

- **New cluster:** do not start with ingress-nginx. Take a controller for the Gateway API: Envoy Gateway, NGINX Gateway Fabric, Traefik, Cilium, Istio, or the one from your cloud.
- **Already there:** use this page to run it as safely as possible, and [plan the move](#move-to-the-gateway-api).

Do you have it? `kubectl get pods -A -l app.kubernetes.io/name=ingress-nginx`

## Install

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update
```

`values.yaml`:

```yaml
controller:
  replicaCount: 2
  config:
    use-forwarded-headers: "false"
    allow-snippet-annotations: "false"
    annotations-risk-level: High
    ssl-protocols: TLSv1.2 TLSv1.3
    proxy-body-size: 10m
  service:
    externalTrafficPolicy: Local
  publishService:
    enabled: true
  metrics:
    enabled: true
  podAnnotations:
    k8s.grafana.com/scrape: "true"
    k8s.grafana.com/metrics.portNumber: "10254"
    k8s.grafana.com/metrics.path: /metrics
  resources:
    requests: {cpu: 200m, memory: 256Mi}
    limits: {memory: 512Mi}
  topologySpreadConstraints:
    - maxSkew: 1
      topologyKey: kubernetes.io/hostname
      whenUnsatisfiable: ScheduleAnyway
      labelSelector:
        matchLabels:
          app.kubernetes.io/name: ingress-nginx
          app.kubernetes.io/component: controller
```

```bash
helm upgrade --install nginx-ingress ingress-nginx/ingress-nginx --version 4.15.1 \
  --namespace ingress-nginx --create-namespace -f values.yaml --wait
```

The same with `--set`, for a quick test. Dots in names need a backslash:

```bash
helm upgrade --install nginx-ingress ingress-nginx/ingress-nginx --version 4.15.1 \
  --namespace ingress-nginx --create-namespace \
  --set controller.service.externalTrafficPolicy=Local \
  --set controller.publishService.enabled=true \
  --set controller.metrics.enabled=true \
  --set-string controller.podAnnotations."k8s\.grafana\.com/scrape"=true \
  --set-string controller.podAnnotations."k8s\.grafana\.com/metrics\.portNumber"=10254 \
  --set-string controller.podAnnotations."k8s\.grafana\.com/metrics\.path"=/metrics
```

A file is better: it is in Git, and others can review it.

| Setting | Does |
|---|---|
| `externalTrafficPolicy: Local` | The app sees the **real address of the visitor**. The load balancer sends only to nodes that have a controller pod, so have at least two, on different nodes |
| `publishService.enabled` | Writes the public address into each Ingress. ExternalDNS and Argo CD need it |
| `metrics.enabled` | Prometheus metrics on port 10254, `/metrics` |
| `podAnnotations` with `k8s.grafana.com/...` | Grafana's collector finds the pods by them. With the Prometheus Operator use `metrics.serviceMonitor.enabled: true` |
| `use-forwarded-headers` | See below |

### use-forwarded-headers

| In front of the controller | Set |
|---|---|
| Only a network load balancer, or nothing | `"false"` |
| A proxy that writes `X-Forwarded-For`: Cloudflare, an application load balancer | `"true"`, **and** `proxy-real-ip-cidr` with the addresses of this proxy |

With `"true"` alone, everybody is believed. A visitor can then send any address in `X-Forwarded-For`, and get past allowlists and rate limits.

### Settings that do nothing

These are in many guides. Helm takes them **without an error**, but they have no effect:

| Setting | Why | Right |
|---|---|---|
| `controller.config.affinity=cookie` | There is no such global setting | Annotations on each Ingress: [sticky sessions](#sticky-sessions) |
| `controller.config.session-cookie-name=route` | The same | The same |
| `metrics.autoDiscover.enabled=true` | Not in this chart | `controller.metrics.enabled`, with the annotations above |

Is a setting real? `helm show values ingress-nginx/ingress-nginx | grep -n NAME`. For `controller.config`, the list is in the "ConfigMap" page of the documentation.

## Address and DNS

```bash
kubectl get svc -n ingress-nginx
```

```text
NAME                                               TYPE           CLUSTER-IP     EXTERNAL-IP    PORT(S)                      AGE
nginx-ingress-ingress-nginx-controller             LoadBalancer   10.245.38.10   203.0.113.10   80:32190/TCP,443:31436/TCP   17h
nginx-ingress-ingress-nginx-controller-admission   ClusterIP      10.245.141.2   <none>         443/TCP                      17h
nginx-ingress-ingress-nginx-controller-metrics     ClusterIP      10.245.128.8   <none>         10254/TCP                    17h
```

Point the DNS name to `EXTERNAL-IP`: an `A` record, and `AAAA` for IPv6. Some clouds give a name, then use `CNAME`.

Test before DNS is ready:

```bash
curl -v --resolve app.example.com:443:203.0.113.10 https://app.example.com/
```

`EXTERNAL-IP` stays `<pending>`: the cluster has no load balancer. On bare metal install MetalLB, or use the load balancer of Cilium or kube-vip.

## An Ingress with TLS

The certificate, for example an origin certificate from Cloudflare. It must be in the **same namespace** as the Ingress:

```bash
kubectl -n shop create secret tls origin-cert --cert=fullchain.pem --key=privkey.pem
```

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api
  namespace: shop
  annotations:
    nginx.ingress.kubernetes.io/force-ssl-redirect: "true"
    nginx.ingress.kubernetes.io/backend-protocol: HTTP
spec:
  ingressClassName: nginx
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: api
                port:
                  number: 3000
  tls:
    - hosts:
        - api.example.com
      secretName: origin-cert
```

- `secretName` is the Secret with the certificate and key.
- A Cloudflare **origin** certificate is trusted only by Cloudflare. Browsers that come directly get a warning. So set the DNS record to "proxied", the mode to "Full (strict)", and let only the addresses of Cloudflare in: `controller.service.loadBalancerSourceRanges`.
- Let's Encrypt with cert-manager does it by itself: annotation `cert-manager.io/cluster-issuer: letsencrypt`.

## Sticky sessions

One visitor always gets the same pod:

```yaml
metadata:
  annotations:
    nginx.ingress.kubernetes.io/affinity: cookie
    nginx.ingress.kubernetes.io/session-cookie-name: route
    nginx.ingress.kubernetes.io/session-cookie-max-age: "3600"
    nginx.ingress.kubernetes.io/session-cookie-secure: "true"
    nginx.ingress.kubernetes.io/session-cookie-samesite: Lax
    nginx.ingress.kubernetes.io/affinity-mode: persistent
```

Check: `curl -skI https://app.example.com/ | grep -i set-cookie`. When the pod dies, the session is lost. It is better to keep sessions in Redis, then you do not need this.

## Often used annotations

All start with `nginx.ingress.kubernetes.io/`:

| Annotation | Use |
|---|---|
| `proxy-body-size: 50m` | Large uploads. Otherwise `413` |
| `proxy-read-timeout: "300"` | Slow answers, WebSockets. In seconds |
| `backend-protocol: GRPC` or `HTTPS` | When the app does not speak HTTP |
| `whitelist-source-range: 203.0.113.0/24` | Only these addresses |
| `limit-rps: "10"` | Requests per second, for each address and **each controller pod** |
| `rewrite-target: /$2` | With `path: /api(/\|$)(.*)` and `pathType: ImplementationSpecific` |
| `enable-cors`, `cors-allow-origin` | CORS |
| `canary: "true"`, `canary-weight: "10"` | A second Ingress gets 10% |
| `auth-url`, `auth-signin` | Login with oauth2-proxy |

## Look

```bash
kubectl get ingress -A
kubectl describe ingress NAME                                                     # events, backends
kubectl logs -n ingress-nginx deploy/nginx-ingress-ingress-nginx-controller --tail=100
kubectl exec -n ingress-nginx deploy/nginx-ingress-ingress-nginx-controller -- nginx -T | grep -A30 'server_name app.example.com'
kubectl get --raw "/api/v1/namespaces/ingress-nginx/services/nginx-ingress-ingress-nginx-controller-metrics:10254/proxy/metrics" | head
```

| Metric | Watch |
|---|---|
| `nginx_ingress_controller_requests` | By `status`: share of 5xx |
| `nginx_ingress_controller_request_duration_seconds_bucket` | How slow? |
| `nginx_ingress_controller_ssl_expire_time_seconds` | Certificate runs out |
| `nginx_ingress_controller_config_last_reload_successful` | 0 means that a new rule is broken |

## Problem to fix

| Problem | Cause |
|---|---|
| `404 Not Found` from nginx | No rule fits: host, path, or wrong `ingressClassName` |
| `503 Service Temporarily Unavailable` | The Service has no ready pods: `kubectl get endpointslices -l kubernetes.io/service-name=NAME` |
| `502 Bad Gateway` | Wrong port, app crashes, or it speaks HTTPS |
| `504 Gateway Time-out` | Too slow: `proxy-read-timeout`, or a network policy blocks the controller |
| `413 Request Entity Too Large` | `proxy-body-size` |
| Endless redirects | Something in front does TLS and speaks HTTP to nginx. Set `use-forwarded-headers` as above. With Cloudflare: "Full (strict)", not "Flexible" |
| Certificate "Kubernetes Ingress Controller Fake Certificate" | Secret is missing, in another namespace, or the host is not under `tls` |
| All visitors have an address of the cluster | `externalTrafficPolicy: Local` |
| Some requests hang after `Local` | The load balancer still sends to nodes without a pod. Look at its health check |
| `failed calling webhook "validate.nginx.ingress.kubernetes.io"` | The admission pod is not reachable. On private GKE: open port 8443 from the control plane |

## Run it safely until you move

- **Only the latest version**, 1.15.1. Older ones have known holes. In 2025 "IngressNightmare" let anybody in the pod network take over the controller through the admission webhook.
- Close the admission webhook with a [NetworkPolicy](resources/network-policy.md): only the API server may reach port 8443.
- `allow-snippet-annotations: "false"`. Snippets let app teams change nginx, and read secrets.
- The controller can read **all** TLS Secrets. With `controller.scope.enabled: true` it sees only one namespace.
- Who may create Ingress objects, is nearly an admin of the proxy. Limit it with RBAC and [Kyverno](../devsecops/kyverno.md).
- A WAF in front: Cloudflare, or that of your cloud.
- Scanners do not warn about "no longer maintained". Write down an end date yourself.

## Move to the Gateway API

1. List what you have, and which annotations are used:

   ```bash
   kubectl get ingress -A -o json \
     | jq -r '.items[].metadata.annotations // {} | keys[] | select(startswith("nginx."))' | sort | uniq -c | sort -rn
   ```

2. Install the new controller **next to** the old one. It gets its own address.
3. Translate the rules, and read the warnings:

   ```bash
   ingress2gateway print --providers=ingress-nginx --all-namespaces > gateway.yaml
   ingress2gateway print --providers=ingress-nginx --input-file=ingress.yaml
   ```

   What it does not know, you must do by hand. Mostly: login (`auth-url`), rate limits, snippets, sticky sessions.

4. Test on the new address with `curl --resolve`.
5. Lower the time to live of the DNS record to 60 seconds, then point one host name to the new address. Watch, then the next one.
6. Keep the old one for some days, for the way back. Then `helm uninstall nginx-ingress -n ingress-nginx`.

Do you want to keep the Ingress objects for now? Traefik understands many of the `nginx.ingress.kubernetes.io` annotations with its `kubernetesIngressNGINX` provider. This is the smaller step.
