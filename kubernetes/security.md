# Kubernetes security

[Back to Kubernetes](README.md)

## In order of value

1. No cluster admin for people or pipelines ([RBAC](resources/rbac.md)).
2. API server not open to the internet.
3. Application namespaces at the `restricted` level.
4. Network policies: deny by default.
5. Cloud identity instead of keys, metadata address blocked.
6. Secrets encrypted in etcd, or outside the cluster.
7. Only signed images from your registry ([Kyverno](../devsecops/kyverno.md)).
8. Audit log on, and someone reads the alerts.
9. Patched nodes and a supported version.

## Hardened pod

```yaml
spec:
  automountServiceAccountToken: false
  hostUsers: false
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    runAsGroup: 10001
    fsGroup: 10001
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: app
      image: registry.example.com/app@sha256:DIGEST
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop: [ALL]
```

| Setting | Stops |
|---|---|
| `runAsNonRoot` | Starting as root, even if the image says so |
| `hostUsers: false` | Root in the container is an ordinary user on the node. Needs a recent kernel and runtime |
| `allowPrivilegeEscalation: false` | Gaining rights through setuid programs |
| `readOnlyRootFilesystem` | Writing tools into the container. Give it an `emptyDir` for `/tmp` |
| `drop: [ALL]` | Special kernel rights |
| `seccompProfile` | Rarely used, risky system calls |

## Settings that break the isolation

| Setting | Gives the pod |
|---|---|
| `privileged: true` | Root on the node, in practice |
| `hostPath` | Files of the node. `/` or the runtime socket means full control |
| `hostPID` | Sees and can read the processes of the node |
| `hostNetwork` | The node's network, and it skips network policies |
| Added `SYS_ADMIN`, `NET_ADMIN`, `SYS_PTRACE` | Several known ways out |

Find them:

```bash
kubectl get pods -A -o json | jq -r '.items[] | . as $p
  | [ (if .spec.hostNetwork then "hostNetwork" else empty end),
      (if .spec.hostPID then "hostPID" else empty end),
      (if any(.spec.volumes[]?; .hostPath) then "hostPath" else empty end),
      (if any(.spec.containers[]; .securityContext.privileged == true) then "privileged" else empty end) ]
  | select(length > 0) | "\($p.metadata.namespace)/\($p.metadata.name)\t\(join(","))"'
```

System agents need some of these. Your apps do not.

## Lock a namespace

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: shop
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/warn: restricted
    pod-security.kubernetes.io/audit: restricted
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: shop
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
```

Then allow what is needed, DNS first: [networking/kubernetes.md](../networking/kubernetes.md#network-policies). Policies do nothing if the CNI does not support them. Test one.

A namespace is **not** a strong wall. All pods share the nodes and the kernel. For customers who must not trust each other, use separate clusters, or at least separate nodes with gVisor or Kata Containers.

## Protect Secrets

| Do | How |
|---|---|
| Keep them outside | External Secrets with Vault or a cloud store: [secrets.md](../devsecops/secrets.md#secrets-in-kubernetes) |
| Encrypt etcd | Managed clusters: a KMS key. Self-managed: below |
| Few readers | [Find them](resources/rbac.md#rights-that-lead-to-full-control) |
| Mount as files | Environment variables end up in logs and crash reports |

Self-managed, `--encryption-provider-config` on the API server:

```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources: [secrets]
    providers:
      - kms:
          apiVersion: v2
          name: kms
          endpoint: unix:///var/run/kms.sock
          timeout: 3s
      - identity: {}
```

```bash
kubectl get secrets -A -o json | kubectl replace -f -      # existing Secrets are encrypted only when written again
```

The first provider writes. `identity` last means old, plain values can still be read. Remove it when all are rewritten.

## Control plane and nodes

| Check | Good |
|---|---|
| API endpoint | Private, or limited to your addresses |
| Anonymous access | Off, or only for health checks |
| kubelet | `--anonymous-auth=false`, `--authorization-mode=Webhook`, read-only port 0 |
| etcd | TLS on both sides, reachable only from the API servers |
| Nodes | Small image such as Bottlerocket or Talos, no SSH, replaced often |
| Metadata address | Blocked for pods. AWS: IMDSv2 with hop limit 1 |
| Dashboard | Not installed, or never public |

Check all of this with [kube-bench and Kubescape](../devsecops/cluster-scanners.md).

## Audit log

On managed clusters, turn it on and send it to your log system. Self-managed, a small policy:

```yaml
apiVersion: audit.k8s.io/v1
kind: Policy
omitStages: [RequestReceived]
rules:
  - level: Metadata
    resources:
      - {group: "", resources: [secrets, configmaps, serviceaccounts/token]}
  - level: RequestResponse
    verbs: [create, update, patch, delete]
    resources:
      - {group: rbac.authorization.k8s.io}
  - level: Metadata
    resources:
      - {group: "", resources: [pods/exec, pods/attach, pods/portforward]}
  - level: None
    users: [system:kube-proxy]
  - level: Metadata
```

Use `Metadata` for Secrets. A higher level writes the secret values into the log.

Alert on:

| Event | May mean |
|---|---|
| `exec` into a production pod | Someone works by hand, or an attacker does |
| New ClusterRoleBinding to `cluster-admin` | Rights taken over |
| One identity reads many Secrets | Collecting credentials |
| `system:anonymous` gets a 200 | The cluster is open |
| Many `Forbidden` from one service account | Somebody tries what a stolen token can do |
| Policy or webhook deleted | Protection switched off |

## Runbook: a pod is compromised

1. **Do not delete it.** Cut its network and take it out of the Service:

   ```bash
   kubectl -n shop label pod POD quarantine=true app-        # the Service and ReplicaSet let go of it
   kubectl -n shop apply -f - <<'YAML'
   apiVersion: networking.k8s.io/v1
   kind: NetworkPolicy
   metadata: {name: quarantine}
   spec:
     podSelector: {matchLabels: {quarantine: "true"}}
     policyTypes: [Ingress, Egress]
   YAML
   ```

   Other policies that still match the pod add rights, so remove their labels too. Open connections may survive, depending on the CNI.

2. Stop new pods on that node: `kubectl cordon NODE`
3. Save the evidence:

   ```bash
   kubectl -n shop get pod POD -o yaml > pod.yaml
   kubectl -n shop logs POD --all-containers > pod.log
   kubectl -n shop describe pod POD > pod.txt
   ```

   Take a disk snapshot of the node in the cloud console.

4. Rotate what the pod could reach: its Secrets, its service account, its cloud role.
5. Look at the audit log for that service account.
6. Was it privileged, or did it have `hostPath`? Then treat the **whole node** as lost: keep the snapshot, then replace the node.
7. Find the way in, fix it, deploy again. More in [incident-response.md](../devsecops/incident-response.md).
