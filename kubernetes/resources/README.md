# Kubernetes resources

[Back to Kubernetes](../README.md)

One file for each kind of object. Each has an example that you can copy, the commands, and the common mistakes.

## Run apps

| File | Resource | For |
|---|---|---|
| [pod.md](pod.md) | Pod | The basics: containers, init, sidecar, shutdown |
| [probes.md](probes.md) | Probes | Startup, readiness, liveness |
| [deployment.md](deployment.md) | Deployment, ReplicaSet | Stateless apps |
| [statefulset.md](statefulset.md) | StatefulSet | Databases, fixed names and disks |
| [daemonset.md](daemonset.md) | DaemonSet | One pod on every node |
| [job.md](job.md) | Job, CronJob | Tasks and schedules |

## Networking

| File | Resource | For |
|---|---|---|
| [service.md](service.md) | Service, EndpointSlice | A fixed address inside the cluster |
| [ingress.md](ingress.md) | Ingress, Gateway, HTTPRoute | Traffic from outside |
| [network-policy.md](network-policy.md) | NetworkPolicy | Who may talk to whom |

## Configuration and storage

| File | Resource | For |
|---|---|---|
| [configmap.md](configmap.md) | ConfigMap | Settings |
| [secret.md](secret.md) | Secret | Passwords and certificates |
| [storage.md](storage.md) | PV, PVC, StorageClass, snapshots | Data that must stay |

## Capacity

| File | Resource | For |
|---|---|---|
| [requests-limits.md](requests-limits.md) | Requests, limits, QoS | CPU and memory for a container |
| [resource-quota.md](resource-quota.md) | ResourceQuota, LimitRange | Limits for a namespace |
| [scheduling.md](scheduling.md) | Affinity, taints, spreading | Which node |
| [autoscaling.md](autoscaling.md) | HorizontalPodAutoscaler | More pods and nodes under load |
| [pod-disruption-budget.md](pod-disruption-budget.md) | PodDisruptionBudget | Planned work without downtime |

## Access

| File | Resource | For |
|---|---|---|
| [namespace.md](namespace.md) | Namespace | Teams and environments |
| [rbac.md](rbac.md) | Role, ClusterRole, bindings, ServiceAccount | Who may do what |

## Look up any field

```bash
kubectl explain deployment.spec.template.spec.containers.resources
kubectl api-resources
```
