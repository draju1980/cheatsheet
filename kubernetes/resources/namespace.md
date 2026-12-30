# Namespace

[Back to Kubernetes resources](README.md)

Divides a cluster by team, app or environment. Short name: `ns`.

A namespace is not a strong wall. Without RBAC, network policies and Pod Security it separates only names.

## A new namespace, done right

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: shop
  labels:
    team: shop
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/warn: restricted
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: default-deny, namespace: shop}
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
---
apiVersion: v1
kind: ResourceQuota
metadata: {name: team, namespace: shop}
spec:
  hard: {requests.cpu: "20", requests.memory: 40Gi, pods: "100"}
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: {name: team-view, namespace: shop}
subjects:
  - {kind: Group, name: team-shop, apiGroup: rbac.authorization.k8s.io}
roleRef: {kind: ClusterRole, name: view, apiGroup: rbac.authorization.k8s.io}
```

Let GitOps or a Kyverno `GeneratingPolicy` create all of this for each new namespace.

## Commands

| Command | Use |
|---|---|
| `kubectl get ns --show-labels` | All, with their security level |
| `kubectl config set-context --current --namespace=shop` | Make it the default |
| `kubectl api-resources --verbs=list --namespaced -o name \| xargs -n1 kubectl get -n shop --ignore-not-found --show-kind` | Really everything in it. `get all` leaves out a lot |
| `kubectl delete ns shop` | **Destructive.** Deletes everything in it |

## What is not in a namespace

Nodes, PersistentVolumes, StorageClasses, ClusterRoles, CRDs and namespaces themselves.

## Related

[Stuck in Terminating](../troubleshooting.md#runbook-stuck-in-terminating), [Pod Security levels](../../devsecops/kyverno.md#start-with-what-is-built-in)
