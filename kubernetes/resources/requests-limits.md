# Requests, limits and QoS

[Back to Kubernetes resources](README.md)

How much CPU and memory a container gets.

## Requests and limits

| | CPU | Memory |
|---|---|---|
| Request | Reserved. The scheduler counts this | same |
| Over the limit | Slowed down | **Killed** (`OOMKilled`, 137) |
| Units | `250m` is a quarter of a core | `256Mi`. Watch out: `256M` is less, and `256m` is almost nothing |

| Rule | Why |
|---|---|
| Always set requests | Without them, nodes are overfilled |
| Memory limit equal to the request | No surprises when the node is full |
| Often no CPU limit | It slows the app even when the node is idle |
| Base values on real use | `kubectl top`, Prometheus, VPA in recommendation mode |

## QoS: who is evicted first

| Class | When | Evicted |
|---|---|---|
| `BestEffort` | No requests or limits | First |
| `Burstable` | Some, or not equal | Next, if above the request |
| `Guaranteed` | Requests equal limits for CPU **and** memory, on every container | Last |

```bash
kubectl get pod POD -o jsonpath='{.status.qosClass}{"\n"}'
kubectl describe node NODE | sed -n '/Allocated resources/,/Events/p'
```

## Example

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app
spec:
  containers:
    - name: app
      image: registry.example.com/app:1.4.2
      resources:
        requests: {cpu: 250m, memory: 512Mi, ephemeral-storage: 200Mi}
        limits: {memory: 512Mi, ephemeral-storage: 1Gi}
```

## Runtimes need to know the limit

| Runtime | Set |
|---|---|
| Java | `-XX:MaxRAMPercentage=75` |
| Node.js | `NODE_OPTIONS=--max-old-space-size=384` for a 512 MiB limit |
| Go | `GOMEMLIMIT=460MiB` for a 512 MiB limit |
| Python with gunicorn | Fewer workers. Each one is a full copy |

## Related

[Limits for a namespace](resource-quota.md), [OOMKilled](../troubleshooting.md#runbook-oomkilled)
