# PodDisruptionBudget

[Back to Kubernetes resources](README.md)

How many pods may be away during planned work, such as a node drain. Short name: `pdb`.

## Example

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web
spec:
  maxUnavailable: 1
  unhealthyPodEvictionPolicy: AlwaysAllow
  selector:
    matchLabels: {app: web}
```

| Setting | Means |
|---|---|
| `maxUnavailable: 1` | One at a time. Works for any number of replicas |
| `minAvailable: 2` | At least two stay. With two replicas, **no** drain can ever finish |
| `unhealthyPodEvictionPolicy: AlwaysAllow` | Broken pods do not block a drain |

## It covers

| Covered | Not covered |
|---|---|
| `kubectl drain`, node upgrades | A node that crashes |
| Cluster Autoscaler, Karpenter | Rolling updates. They follow the Deployment's own settings |
| | `kubectl delete pod` |

## Commands

| Command | Use |
|---|---|
| `kubectl get pdb -A` | `ALLOWED DISRUPTIONS` 0 means a drain will wait |
| `kubectl describe pdb web` | Why? |

```bash
# Budgets that block every drain
kubectl get pdb -A -o json | jq -r '.items[] | select(.status.disruptionsAllowed==0 and .status.expectedPods>0)
  | "\(.metadata.namespace)/\(.metadata.name)\t\(.status.currentHealthy)/\(.status.desiredHealthy) healthy"'
```

A budget for an app with **one** replica either does nothing or blocks everything. Run two.
