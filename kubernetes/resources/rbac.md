# RBAC and ServiceAccount

[Back to Kubernetes resources](README.md)

| Object | Is | Reaches |
|---|---|---|
| Role | A list of rights | One namespace |
| ClusterRole | A list of rights | The whole cluster, or reused in namespaces |
| RoleBinding | Gives a role to someone | One namespace |
| ClusterRoleBinding | Gives a role to someone | **Every namespace** |

There is no "deny". Rights only add up, so check everything a user has.

A RoleBinding may point to a ClusterRole. The rights then count in that one namespace. This is the best way to reuse `view` and `edit`.

## Service accounts

People sign in with single sign-on. Service accounts are for pods and automation.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: ci-deployer
  namespace: shop
automountServiceAccountToken: false
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: deployer
  namespace: shop
rules:
  - apiGroups: [apps]
    resources: [deployments]
    verbs: [get, list, watch, patch]
  - apiGroups: [apps]
    resources: [replicasets]
    verbs: [get, list, watch]
  - apiGroups: [""]
    resources: [pods, events]
    verbs: [get, list, watch]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: ci-deployer
  namespace: shop
subjects:
  - kind: ServiceAccount
    name: ci-deployer
    namespace: shop
roleRef:
  kind: Role
  name: deployer
  apiGroup: rbac.authorization.k8s.io
```

`roleRef` cannot be changed. Delete the binding and create it again.

```bash
kubectl -n shop create token ci-deployer --duration=1h      # short-lived token, stored nowhere
```

- One service account for each app. Leave `default` without rights.
- `automountServiceAccountToken: false` unless the app calls the Kubernetes API.
- Do not create Secrets of type `kubernetes.io/service-account-token`. Those tokens never expire.

## Check rights

| Command | Use |
|---|---|
| `kubectl auth whoami` | Who am I, and in which groups? |
| `kubectl auth can-i --list -n shop` | All my rights |
| `kubectl auth can-i delete pods -n shop --as=system:serviceaccount:shop:ci-deployer` | Test someone else |
| `kubectl auth can-i '*' '*' --all-namespaces --as=USER` | Is this an admin? |
| `kubectl get rolebindings,clusterrolebindings -A -o wide` | Who has what |
| `kubectl create role NAME --verb=get,list --resource=pods --dry-run=client -o yaml` | Start a role |

`--as` needs the right to impersonate. If you add `--as-group`, also give `--as`.

## Rights that lead to full control

| Right | Why it is dangerous |
|---|---|
| `*` on `*` | It is cluster admin |
| `get`, `list` or `watch` on `secrets` | `list` alone returns the values |
| `create` on `pods` or Deployments | Can mount any Secret and use **any service account** in the namespace |
| `create` on `pods/exec` | Runs commands in any pod. `get` on it works too, for some clients |
| `escalate`, `bind` on roles | Can give itself more rights |
| `impersonate` | Can become anyone |
| `create` on `serviceaccounts/token` | Can take the identity of any service account |
| `nodes/proxy` | Talks to the kubelet directly and skips admission and audit |
| `patch` on webhook configurations | Can switch off your policies |

```bash
# Who is cluster admin?
kubectl get clusterrolebindings -o json | jq -r '.items[]
  | select(.roleRef.name=="cluster-admin")
  | .metadata.name as $b | .subjects[]? | "\($b)\t\(.kind)\t\(.namespace // "-")\t\(.name)"'

# Who can read secrets? Roles that allow it
kubectl get clusterroles,roles -A -o json | jq -r '.items[]
  | select(any(.rules[]?; ((.resources // []) | any(. == "secrets" or . == "*"))
      and ((.verbs // []) | any(. == "get" or . == "list" or . == "watch" or . == "*"))))
  | "\(.kind)\t\(.metadata.namespace // "-")\t\(.metadata.name)"'

# Anonymous or all signed-in users with rights? Expect only discovery and basic roles
kubectl get clusterrolebindings -o json | jq -r '.items[]
  | select(any(.subjects[]?; .name=="system:anonymous" or .name=="system:unauthenticated" or .name=="system:authenticated"))
  | "\(.metadata.name)\t\(.roleRef.name)"'
```

## People

| Platform | Map single sign-on groups with |
|---|---|
| EKS | Access entries: `aws eks create-access-entry`. The `aws-auth` ConfigMap is the old way |
| AKS | Entra ID groups, local accounts off |
| GKE | Google Groups for RBAC |
| Self-managed | OIDC settings on the API server |

A sensible start: everyone gets `view` in their namespaces, `edit` outside production, and in production changes come only from GitOps. Keep one emergency admin account. Alert when it is used.

`view` does not include Secrets. `edit` does, and it can run pods as any service account in the namespace.

## Cloud rights for pods

| Cloud | Use | Not |
|---|---|---|
| EKS | EKS Pod Identity, or IRSA | Access keys in a Secret, the node's role |
| AKS | Workload Identity | Client secrets |
| GKE | Workload Identity Federation | JSON key files |

See [aws/iam.md](../../aws/iam.md#roles-for-eks-pods). Also block pods from the node's metadata address, or they can take the node's role.

## Runbook: Forbidden

```text
User "system:serviceaccount:shop:ci-deployer" cannot patch resource "deployments" in API group "apps" in the namespace "prod"
```

1. The message has all you need: **who**, **verb**, **resource**, **API group**, **namespace**.
2. Check it: `kubectl auth can-i patch deployments.apps -n prod --as=system:serviceaccount:shop:ci-deployer`
3. Common causes: the binding is in another namespace, the API group is wrong (`""` for pods, `apps` for Deployments), or a sub-resource is missing (`pods/log`, `pods/exec`, `deployments/scale`).
4. Add **that one right**. Do not reach for `cluster-admin`.

## Runbook: a token or kubeconfig leaked

1. Service account: remove the binding, then delete and recreate the account. This makes all its tokens invalid.

   ```bash
   kubectl -n shop delete rolebinding ci-deployer
   kubectl -n shop delete serviceaccount ci-deployer
   ```

2. A user in single sign-on: disable the user and end the sessions there.
3. A client certificate **cannot be revoked**. Remove every binding for that user name and group. If it was in `system:masters`, you must replace the cluster CA. This is why nobody should have one.
4. Look in the audit log for what it did: Secrets read, pods created, bindings added.
5. Rotate each Secret it could read.
