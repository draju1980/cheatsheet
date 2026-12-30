# Service

[Back to Kubernetes resources](README.md)

A fixed name and address for a group of pods that come and go. Short name: `svc`.

## Example

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  type: ClusterIP
  selector: {app: web}
  ports:
    - name: http
      port: 80
      targetPort: http
```

`port` is what callers use. `targetPort` is the port or port name in the container.

## Types

| Type | Reachable from | Use |
|---|---|---|
| `ClusterIP` | Inside the cluster | Nearly always |
| Headless (`clusterIP: None`) | Inside. DNS returns the pod addresses | StatefulSets |
| `NodePort` | Every node, ports 30000 to 32767 | Rarely |
| `LoadBalancer` | Outside, own load balancer | The gateway, and things that are not HTTP |
| `ExternalName` | DNS alias to an outside name | Rarely |

## Commands

| Command | Use |
|---|---|
| `kubectl get svc -A` | All Services |
| `kubectl get endpointslices -l kubernetes.io/service-name=web` | Pods behind it. **Look here first** |
| `kubectl describe svc web` | Selector and ports |
| `kubectl port-forward svc/web 8080:80` | Reach it from your machine |
| `kubectl expose deploy/web --port=80 --target-port=8080` | Create one |

## Useful settings

| Setting | Does |
|---|---|
| `externalTrafficPolicy: Local` | Keeps the visitor's address, and skips one hop |
| `internalTrafficPolicy: Local` | Only pods on the same node. For node agents |
| `trafficDistribution: PreferSameZone` | Prefers the same zone. Cheaper and faster |
| `sessionAffinity: ClientIP` | The same visitor goes to the same pod |
| `loadBalancerSourceRanges` | Only these addresses get in |

## Security

- A `LoadBalancer` is **public** on many clouds unless you say otherwise. On AWS: `service.beta.kubernetes.io/aws-load-balancer-scheme: internal`. On Azure: `service.beta.kubernetes.io/azure-load-balancer-internal: "true"`.
- Limit who may create one, with a [quota](resource-quota.md) (`services.loadbalancers: "0"`) or a policy.
- A Service protects nothing. Use a [NetworkPolicy](network-policy.md).

```bash
# What is open to the outside?
kubectl get svc -A -o json | jq -r '.items[] | select(.spec.type=="LoadBalancer" or .spec.type=="NodePort")
  | "\(.metadata.namespace)/\(.metadata.name)\t\(.spec.type)\t\([.status.loadBalancer.ingress[]? | .hostname // .ip] | join(","))"'
```

## Related

[Service not reachable](../troubleshooting.md#runbook-service-not-reachable), [DNS and the network model](../../networking/kubernetes.md)
