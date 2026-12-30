# Scheduling: affinity, taints, spreading

[Back to Kubernetes resources](README.md)

Which node does a pod run on?

## Choose the node

| Tool | Set on | Effect |
|---|---|---|
| `nodeSelector` | Pod | Only nodes with this label |
| Node affinity | Pod | The same, with "required" and "preferred" |
| Pod anti-affinity | Pod | Away from other pods |
| Topology spread | Pod | Even over zones or nodes. **Best for replicas** |
| Taint | Node | Keeps pods away |
| Toleration | Pod | Allows the pod on a tainted node. **Does not pull it there** |

```bash
kubectl label node NODE disk=ssd
kubectl taint node NODE dedicated=gpu:NoSchedule
kubectl taint node NODE dedicated=gpu:NoSchedule-        # the minus sign removes it
kubectl get nodes -o custom-columns='NAME:.metadata.name,TAINTS:.spec.taints[*].key'
```

| Taint effect | Does |
|---|---|
| `NoSchedule` | No new pods |
| `PreferNoSchedule` | Avoid if possible |
| `NoExecute` | Also removes running pods |

## Dedicated nodes need both

The taint keeps others out. The affinity brings yours in.

```yaml
spec:
  tolerations:
    - key: dedicated
      operator: Equal
      value: gpu
      effect: NoSchedule
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - {key: dedicated, operator: In, values: [gpu]}
```

Use separate nodes for risky workloads too, such as CI jobs or code from customers.

## Spread replicas

```yaml
spec:
  topologySpreadConstraints:
    - maxSkew: 1
      topologyKey: topology.kubernetes.io/zone
      whenUnsatisfiable: ScheduleAnyway
      labelSelector:
        matchLabels: {app: web}
    - maxSkew: 1
      topologyKey: kubernetes.io/hostname
      whenUnsatisfiable: DoNotSchedule
      labelSelector:
        matchLabels: {app: web}
```

`DoNotSchedule` is strict. Pods stay `Pending` if there is no good place.

## Priority

A pod with a higher PriorityClass can push out lower ones when the cluster is full. Give security agents and ingress a high class, and batch jobs a low one.
