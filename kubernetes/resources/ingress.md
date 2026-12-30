# Ingress and Gateway API

[Back to Kubernetes resources](README.md)

One entry point for many HTTP services: rules by host and path, with TLS.

> The community **ingress-nginx** controller was retired in March 2026 and gets no security fixes. Move to the Gateway API or another maintained controller. The Ingress resource itself still works. How to run it until then, and how to move: [ingress-controller.md](../ingress-controller.md).

## Ingress or Gateway API

| | Ingress | Gateway API |
|---|---|---|
| State | Still there, no new features | The successor |
| Objects | One | `GatewayClass`, `Gateway`, `HTTPRoute` |
| Who owns what | All in one object | Platform team owns the Gateway, app teams own the routes |
| Weights, headers, redirects | Only with annotations, different for each product | Part of the standard |

Both need a **controller** to do anything: Envoy Gateway, Cilium, Istio, Traefik, Contour, NGINX Gateway Fabric, or the one from your cloud.

## Gateway API

The platform team:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: public
  namespace: gateway
spec:
  gatewayClassName: envoy
  listeners:
    - name: https
      protocol: HTTPS
      port: 443
      hostname: "*.example.com"
      tls:
        mode: Terminate
        certificateRefs:
          - name: wildcard-tls
      allowedRoutes:
        namespaces:
          from: Selector
          selector:
            matchLabels: {gateway-access: "true"}
```

The app team, with 10% on the new version:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: shop
  namespace: shop
spec:
  parentRefs:
    - {name: public, namespace: gateway}
  hostnames: [shop.example.com]
  rules:
    - matches:
        - path: {type: PathPrefix, value: /api}
      backendRefs:
        - {name: api, port: 80, weight: 90}
        - {name: api-next, port: 80, weight: 10}
    - backendRefs:
        - {name: web, port: 80}
```

## Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: shop
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt
spec:
  ingressClassName: traefik
  tls:
    - hosts: [shop.example.com]
      secretName: shop-tls
  rules:
    - host: shop.example.com
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: api
                port: {number: 80}
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port: {number: 80}
```

cert-manager sees the annotation, gets the certificate and renews it.

## Commands

| Command | Use |
|---|---|
| `kubectl get ingress -A` | Hosts and addresses |
| `kubectl get ingressclass` | Installed controllers |
| `kubectl get gateway,httproute -A` | Gateway API objects |
| `kubectl describe httproute shop` | `Accepted` and `ResolvedRefs` should be `True` |
| `kubectl get certificate,order,challenge -A` | cert-manager progress |
| `kubectl get pods -A -l app.kubernetes.io/name=ingress-nginx` | Do you still run the retired one? |

## Security

- Limit who may use a host name. Without a rule, one team can take the traffic of another.
- Do not allow free-text settings in annotations ("snippets"). They let app teams change the shared proxy.
- TLS 1.2 or newer, redirect HTTP, set security headers at the gateway.
- Put a WAF and rate limits in front of public sites.
- The controller can read TLS Secrets. Keep it in its own namespace.

## Problem to fix

| Problem | Fix |
|---|---|
| No address | No controller, or the wrong `ingressClassName` |
| 404 from the proxy | Host or path does not match |
| 502, 503 | The Service has no ready pods |
| Default or wrong certificate | TLS Secret missing, or in another namespace |
| Certificate stays `False` | `kubectl describe challenge`: DNS or port 80 is not reachable |
