# Argo CD

[Back to Kubernetes](README.md)

Git says what should run. Argo CD lives in the cluster, compares, and fixes the difference. CI never needs access to the cluster.

Install it, log in, add repositories and clusters: [argocd-setup.md](argocd-setup.md).

## Application

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: shop-prod
  namespace: argocd
spec:
  project: shop
  source:
    repoURL: https://github.com/ACME/config.git
    targetRevision: main
    path: apps/shop/overlays/prod
  destination:
    server: https://kubernetes.default.svc
    namespace: shop-prod
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - ServerSideApply=true
    retry:
      limit: 3
```

| Setting | Does | Without it |
|---|---|---|
| `automated` | Applies new commits | Someone presses Sync |
| `selfHeal` | Undoes changes made by hand | They stay |
| `prune` | Deletes what was removed from Git | Old objects stay |

Protect one object from `prune` with the annotation `argocd.argoproj.io/sync-options: Prune=false`. Use it for volumes and namespaces.

## Commands

| Command | Use |
|---|---|
| `argocd login HOST --sso` | Sign in |
| `argocd app list` | All apps |
| `argocd app get APP` | State and errors |
| `argocd app diff APP` | Git against the cluster |
| `argocd app sync APP` | Apply now |
| `argocd app sync APP --prune --dry-run` | What would be deleted? |
| `argocd app wait APP --sync --health --timeout 300` | Wait, for pipelines |
| `argocd app history APP` | Versions |
| `argocd app rollback APP ID` | Only when automatic sync is off |
| `argocd app get APP --hard-refresh` | Read Git and templates again |
| `argocd admin settings rbac can ROLE sync applications 'shop/*' --policy-file policy.csv` | Test access rules |

With automatic sync, rolling back is `git revert`.

## States

| Sync | Means |
|---|---|
| `Synced` | The cluster equals Git |
| `OutOfSync` | Someone changed one of them |

| Health | Means |
|---|---|
| `Healthy` | Works |
| `Progressing` | Still rolling out |
| `Degraded` | Failed. Look at the pods |
| `Missing` | Not created yet |

`Synced` with `Degraded` means Git was applied, and what is in Git does not work.

## Order

Lower waves go first. Hooks run at a certain moment.

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: migrate
  annotations:
    argocd.argoproj.io/hook: PreSync
    argocd.argoproj.io/hook-delete-policy: BeforeHookCreation
    argocd.argoproj.io/sync-wave: "-1"
spec:
  backoffLimit: 0
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: migrate
          image: registry.example.com/shop-api:1.4.2
          args: [migrate, up]
```

## Many apps

| Way | Is |
|---|---|
| App of apps | One Application that points to a folder of Applications |
| ApplicationSet | Makes Applications from a list, folders or clusters |

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: shop
  namespace: argocd
spec:
  goTemplate: true
  goTemplateOptions: ["missingkey=error"]
  generators:
    - git:
        repoURL: https://github.com/ACME/config.git
        revision: main
        directories:
          - path: apps/*/overlays/prod
  template:
    metadata:
      name: "{{ index .path.segments 1 }}-prod"
    spec:
      project: shop
      source:
        repoURL: https://github.com/ACME/config.git
        targetRevision: main
        path: "{{ .path.path }}"
      destination:
        server: https://kubernetes.default.svc
        namespace: "{{ index .path.segments 1 }}-prod"
```

Deleting an ApplicationSet deletes its Applications and, by default, **everything they run**. Set `syncPolicy.preserveResourcesOnDeletion: true` for production.

## Security

Argo CD usually has full rights in the cluster. **Who can write to the config repository can change production.**

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: shop
  namespace: argocd
spec:
  sourceRepos:
    - https://github.com/ACME/config.git
  destinations:
    - server: https://kubernetes.default.svc
      namespace: shop-*
  clusterResourceWhitelist: []
  namespaceResourceBlacklist:
    - {group: "", kind: ResourceQuota}
    - {group: rbac.authorization.k8s.io, kind: RoleBinding}
```

| Do | Why |
|---|---|
| A project for each team | The `default` project allows every repository, namespace and kind |
| No cluster-wide objects for teams | Or they can make themselves admin |
| Single sign-on, then switch off `admin` | `admin.enabled: "false"` in `argocd-cm` |
| `policy.default: role:readonly`, or empty | Empty gives no rights without a rule |
| Protect the config branch | Reviews and [CODEOWNERS](../git/workflow.md#protect-main) |
| Not on the internet | It is a door to all clusters |
| No secrets in Git | [External Secrets or SOPS](../devsecops/sops.md) |
| Update quickly | It has had serious holes before |

## Problem to fix

| Problem | Fix |
|---|---|
| Always `OutOfSync` | Something changes the object: HPA, a webhook, defaults. Use `ServerSideApply`, remove the field from Git, or `ignoreDifferences` |
| `ComparisonError` | The YAML or chart does not build. Run `kustomize build` or `helm template` yourself |
| `is not permitted in project` | Add the repository, namespace or kind to the project |
| Change in Git is not seen | It checks every few minutes. Use a webhook, or `--refresh` |
| Sync hangs on a hook | The Job failed. Read its log |
| App cannot be deleted | A finalizer waits for a cluster that is gone. Remove the finalizer |
| Two apps fight | Both own the same object: `SharedResourceWarning` |
