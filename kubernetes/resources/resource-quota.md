# ResourceQuota and LimitRange

[Back to Kubernetes resources](README.md)

Limits for a whole namespace, and defaults for each container.

## Example and notes

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: team
  namespace: shop
spec:
  hard:
    requests.cpu: "20"
    requests.memory: 40Gi
    limits.memory: 60Gi
    pods: "100"
    services.loadbalancers: "2"
---
apiVersion: v1
kind: LimitRange
metadata:
  name: defaults
  namespace: shop
spec:
  limits:
    - type: Container
      defaultRequest: {cpu: 100m, memory: 128Mi}
      default: {memory: 256Mi}
      max: {memory: 4Gi}
```

- With a quota on memory, a pod **without** a memory request is refused. The LimitRange fills in the default.
- The error shows on the ReplicaSet, not the Deployment.
- Quotas also protect you when an account is stolen: an attacker cannot start 500 miners.

```bash
kubectl describe quota -n shop
```
