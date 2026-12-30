# Kubernetes troubleshooting

[Back to Kubernetes](README.md)

If production is down after a release, **roll back first**: `kubectl rollout undo deploy/APP`, or revert in Git.

## Always start here

```bash
kubectl config current-context
kubectl -n NS get pods -o wide
kubectl -n NS describe pod POD | sed -n '/^Events/,$p'
kubectl -n NS logs POD --all-containers --tail=50
kubectl -n NS get events --sort-by=.lastTimestamp | tail -20
```

## Runbook: CrashLoopBackOff

The container starts, ends, and starts again with longer and longer breaks. It is a sign, not a cause.

```bash
kubectl logs POD --previous                                                   # 1. what did it say before it died?
kubectl get pod POD -o jsonpath='{.status.containerStatuses[*].lastState.terminated}{"\n"}'   # 2. exit code and reason
kubectl describe pod POD | grep -iE 'liveness|back-off|mount|killing'         # 3. was it killed from outside?
```

| Exit code | Usual cause |
|---|---|
| 0 | The program ended. A service must keep running in the foreground |
| 1, 2 | Missing setting, no database, wrong argument |
| 126, 127 | Command not found or not executable |
| 137 with `OOMKilled` | [Out of memory](#runbook-oomkilled) |
| 137 without it | Failed liveness probe, or it did not stop in time |
| 139 | Crash in native code, wrong CPU type |
| 143 | Was asked to stop. Often the liveness probe |

No log at all? Start the image with another command and look around:

```bash
kubectl debug POD -it --copy-to=debug --container=APP -- sh      # a copy, with a shell in place of the app
kubectl delete pod debug
```

## Runbook: Pending

```bash
kubectl describe pod POD | sed -n '/^Events/,$p'
```

| Message | Fix |
|---|---|
| `Insufficient cpu` or `memory` | Lower the [request](resources/requests-limits.md), or add nodes. Look for typing errors such as `8Gi` for `800Mi` |
| `untolerated taint` | Add a [toleration](resources/scheduling.md), or use other nodes |
| `didn't match Pod's node affinity/selector` | The label is missing: `kubectl get nodes --show-labels` |
| `unbound immediate PersistentVolumeClaims` | [Storage](resources/storage.md#problem-to-fix) |
| `volume node affinity conflict` | The disk is in another zone |
| `didn't satisfy ... topology spread` | `whenUnsatisfiable: ScheduleAnyway`, or add nodes |
| `Too many pods` | The node is at its pod limit |
| No events | The scheduler is not running, or `schedulerName` is wrong |

With an autoscaler, look at why it adds nothing: its maximum, quota in the cloud account, or no machine type that fits.

## Runbook: ImagePullBackOff

```bash
kubectl describe pod POD | grep -A3 -iE 'failed|pull'
```

| Message | Fix |
|---|---|
| `not found`, `manifest unknown` | Wrong name or tag, or the pipeline did not push it |
| `unauthorized`, `denied`, `403` | Pull rights. EKS: ECR rights on the node role. AKS: [attach ACR](../azure/aks.md#runbook-imagepullbackoff-from-acr). GKE: [reader role for the node account](../gcp/gke.md#runbook-imagepullbackoff). Others: `imagePullSecrets` |
| `no match for platform` | Built for another CPU |
| `toomanyrequests` | Docker Hub limit. Use your own registry or a proxy |
| `x509` | The node does not trust the registry's certificate |
| `i/o timeout`, `no such host` | Network, DNS or private endpoint |

```bash
kubectl create secret docker-registry regcred --docker-server=HOST --docker-username=USER --docker-password="$TOKEN"
kubectl patch serviceaccount default -p '{"imagePullSecrets":[{"name":"regcred"}]}'
sudo crictl pull IMAGE          # test on the node
```

The secret must be in the **same namespace** as the pod.

## Runbook: OOMKilled

```bash
kubectl get pod POD -o jsonpath='{range .status.containerStatuses[*]}{.name} {.lastState.terminated.reason} {.lastState.terminated.exitCode}{"\n"}{end}'
kubectl top pod POD --containers
```

| Memory over time | Means | Do |
|---|---|---|
| Climbs slowly until it is killed | Leak | Take a heap dump. A higher limit only delays it |
| Jumps at some requests | Large input | Work in smaller pieces, limit the size |
| Flat, just above the limit | Limit too low | Raise request and limit |
| Killed at start | The runtime ignores the limit | [Tell it](resources/requests-limits.md#runtimes-need-to-know-the-limit) |

`Evicted` is different: the **node** was full. Set requests that match real use, then delete the old records:

```bash
kubectl delete pods -A --field-selector=status.phase=Failed
```

## Runbook: Service not reachable

Work from the Service towards the pod.

```bash
kubectl get endpointslices -l kubernetes.io/service-name=SVC       # 1. any addresses?
kubectl get svc SVC -o jsonpath='{.spec.selector}{"\n"}{.spec.ports}{"\n"}'     # 2. selector and ports
kubectl get pods -l app=APP --show-labels                          # 3. labels, and are they READY?
kubectl run tmp --rm -it --restart=Never --image=busybox:1.37 -- wget -qO- -T 3 http://SVC.NS/health    # 4. from inside
kubectl get networkpolicy                                          # 5. blocked?
```

| Finding | Cause |
|---|---|
| No addresses, pods are ready | Selector does not match the labels |
| No addresses, pods not ready | Readiness probe fails |
| Refused | `targetPort` is wrong, or the app listens on `127.0.0.1` |
| Timeout | Network policy, or the CNI |
| Name not found | Wrong namespace, or [CoreDNS](../networking/kubernetes.md#dns) |
| Inside works, outside does not | [Ingress or Gateway](resources/ingress.md#problem-to-fix) |

## Runbook: Node NotReady

```bash
kubectl describe node NODE | sed -n '/^Conditions/,/^Addresses/p'
```

| Condition | Do |
|---|---|
| `DiskPressure` | Images and logs. `sudo crictl rmi --prune` |
| `MemoryPressure` | Pods without limits |
| `PIDPressure` | Something starts too many processes |
| All `Unknown` | The kubelet does not report: machine off, network, or kubelet stopped |

On the node:

```bash
sudo systemctl status kubelet containerd
sudo journalctl -u kubelet -n 50 --no-pager
df -h /var/lib; free -h
sudo crictl ps | head
```

In the cloud, replace the node and look for the cause afterwards: `cordon`, `drain`, delete the machine. After about five minutes its pods start on other nodes by themselves.

If **many** nodes fail at once, look at what they share: network, DNS, an expired certificate, a DaemonSet that was just updated.

## Runbook: no pods are created

The Deployment is there, but `kubectl get pods` shows nothing. The ReplicaSet knows why:

```bash
kubectl describe rs -l app=APP | sed -n '/^Events/,$p'
```

| Message | Fix |
|---|---|
| `exceeded quota` | [Quota](resources/resource-quota.md) |
| `violates PodSecurity` | [Harden the pod](security.md#hardened-pod) |
| `admission webhook ... denied` | [Policy](../devsecops/kyverno.md#runbook-policy-blocks-a-deployment) |
| `failed calling webhook` | The policy tool itself is down |
| `serviceaccount "X" not found` | Create it |

## Runbook: stuck in Terminating

A finalizer waits for a clean-up that never happens.

```bash
kubectl get ns NS -o jsonpath='{range .status.conditions[?(@.status=="True")]}{.type}: {.message}{"\n"}{end}'
kubectl get KIND NAME -o jsonpath='{.metadata.finalizers}{"\n"}'
```

1. The message names the objects that are left. Often their controller was deleted first.
2. Install the controller again, and it cleans up. This is the clean way.
3. Not possible? Remove the finalizer from **that object**:

   ```bash
   kubectl patch KIND NAME --type=merge -p '{"metadata":{"finalizers":null}}'
   ```

   **Destructive.** What it protected, such as a cloud disk or load balancer, may stay behind and cost money. Check the cloud console.

4. A pod on a dead node: `kubectl delete pod POD --grace-period=0 --force`. Never do this for a database pod unless you know the node is off. Two copies could write to the same data.

## Runbook: kubectl does not work

| Message | Cause |
|---|---|
| `connection refused`, `i/o timeout` | Wrong context, VPN, or the API server is down |
| `Unauthorized` | Login expired. `aws eks update-kubeconfig`, `az aks get-credentials` |
| `Forbidden` | [Rights](resources/rbac.md#runbook-forbidden) |
| `x509: certificate has expired` | Cluster certificates, or the clock on your machine |
| `the server doesn't have a resource type` | CRD missing, or a typing error |
| Slow, `Throttling request` | Too many calls, or too many CRDs |

```bash
kubectl get --raw='/readyz?verbose' | tail -5
```

Running apps keep running when the API server is down. Only changes, restarts on other nodes and scaling stop.
