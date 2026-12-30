# Pod

[Back to Kubernetes resources](README.md)

The smallest unit. One or more containers that always run together on one node.

Short name: `po`. Never create one directly for an app. If the node dies, nobody starts a bare pod again.

## Containers in a pod

Containers in one pod share an IP address and can share volumes. They talk over `localhost`.

| Type | Runs | Use for |
|---|---|---|
| Main container | All the time | The app |
| Init container | Before the app, one after another, must succeed | Prepare files, wait for something |
| Sidecar | Beside the app | Proxy, log shipper |

A native sidecar is an init container with `restartPolicy: Always`. It starts before the app and stops after it, and it does not keep a Job running for ever.

Do not run database migrations in an init container of a Deployment with several replicas. They would all run it at once. Use a [Job before the rollout](../../cicd/deployments.md#database-changes).

## Phases and states

| Phase | Means |
|---|---|
| `Pending` | Accepted, not running yet. No node, or the image is loading |
| `Running` | At least one container runs. It may still be not ready |
| `Succeeded` | All ended with code 0 |
| `Failed` | At least one ended with an error |
| `Unknown` | The node does not answer |

| `restartPolicy` | Use |
|---|---|
| `Always` | Apps. The default |
| `OnFailure`, `Never` | Jobs |

## Commands

| Command | Use |
|---|---|
| `kubectl get pods -o wide` | State, IP, node |
| `kubectl describe pod POD` | Settings and events |
| `kubectl logs POD -c CONTAINER --previous` | Log of the container before the crash |
| `kubectl exec -it POD -- sh` | Shell inside |
| `kubectl debug -it POD --image=busybox:1.37 --target=CONTAINER` | Shell for an image without one |
| `kubectl get pod POD -o jsonpath='{.status.containerStatuses[*].lastState}'` | Why it ended last time |
| `kubectl run tmp --rm -it --restart=Never --image=busybox:1.37 -- sh` | Throwaway test pod |
| `kubectl delete pod POD` | The controller makes a new one |

## Clean shutdown

1. The pod is marked `Terminating`. Removing it from the Service happens **at the same time**, not before.
2. `preStop` runs, then SIGTERM is sent.
3. After `terminationGracePeriodSeconds` (30 by default) comes SIGKILL.

Add a short `preStop` sleep so the last requests arrive. The app must handle SIGTERM: [exec form](../../docker/dockerfile.md#exec-form-or-signals-are-lost).

## Related

[Deployment](deployment.md), [probes](probes.md), [hardened pod](../security.md#hardened-pod), [CrashLoopBackOff](../troubleshooting.md#runbook-crashloopbackoff)
