# HorizontalPodAutoscaler and node scaling

[Back to Kubernetes resources](README.md)

Short name: `hpa`.

## Tools and example

| Tool | Changes | When |
|---|---|---|
| HPA | Number of pods | CPU, memory, own metrics |
| VPA | Requests | Learns from real use. Start with recommendations only |
| KEDA | Number of pods, also to zero | Queue length, events, schedules |
| Cluster Autoscaler, Karpenter | Number of nodes | Pods are `Pending` for lack of room |

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web
spec:
  scaleTargetRef: {apiVersion: apps/v1, kind: Deployment, name: web}
  minReplicas: 3
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target: {type: Utilization, averageUtilization: 70}
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
```

```bash
kubectl get hpa -w
kubectl describe hpa web | sed -n '/Conditions/,$p'
kubectl autoscale deploy/web --min=3 --max=20 --cpu=70%
```

| Problem | Cause |
|---|---|
| `TARGETS` shows `<unknown>` | metrics-server missing, or the pods have **no requests**. The percentage is of the request |
| Scales, but pods stay `Pending` | No node autoscaler, or its maximum is reached |
| Replicas jump up and down | Longer stabilization, or a better metric |
| Git and HPA fight | Remove `replicas` from the manifest |
| HPA and VPA fight | Do not let both act on CPU |

Set a sensible `maxReplicas`. An attack or a loop should not empty your budget.
