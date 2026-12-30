# Deployments

[Back to CI/CD](README.md)

## Promotion

```text
build once -> image@sha256:abc -> QA -> staging -> production
                                  only the configuration changes
```

If you rebuild for production, you ship something nobody has tested. Pass the **digest** along, not a tag.

Check that two environments run the same thing:

```bash
for ctx in qa production; do
  kubectl --context "$ctx" -n shop get pods -l app=shop-api \
    -o jsonpath='{range .items[*]}{.status.containerStatuses[0].imageID}{"\n"}{end}' | sort -u
done
```

## Strategies

| Strategy | How | Undo | Cost | Choose when |
|---|---|---|---|---|
| Recreate | Stop old, start new | Slow | none | Two versions cannot run together, downtime is fine |
| **Rolling** | Replace a few pods at a time | A few minutes | little | The normal case |
| **Blue-green** | A full second copy, then switch the traffic | Seconds | double | You need an instant switch back |
| **Canary** | 5% of users first, then more | Seconds | little | High risk, enough traffic to measure |
| Feature flag | Code is live but switched off | Seconds | code to clean up | You want to separate deploy from release |

With rolling, blue-green and canary, old and new run **at the same time**. Database and API must work with both.

## Rolling update without lost requests

```yaml
spec:
  replicas: 3
  minReadySeconds: 10
  progressDeadlineSeconds: 300
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  template:
    spec:
      terminationGracePeriodSeconds: 45
      containers:
        - name: api
          image: registry.example.com/shop-api@sha256:DIGEST
          readinessProbe:
            httpGet: {path: /ready, port: 8080}
            periodSeconds: 5
          lifecycle:
            preStop:
              sleep: {seconds: 10}
```

| Setting | Why |
|---|---|
| `maxUnavailable: 0` | Never fewer pods than wanted |
| `readinessProbe` | Without it, traffic arrives before the app is ready |
| `preStop` sleep | Gives the load balancer time to stop sending traffic |
| `progressDeadlineSeconds` | A bad rollout is reported as failed |

Add a PodDisruptionBudget for node maintenance. More in [kubernetes/](../kubernetes/resources/deployment.md).

## Commands

| Command | Use |
|---|---|
| `kubectl -n NS set image deploy/APP CONTAINER=IMAGE@DIGEST` | Deploy an image |
| `kubectl -n NS rollout status deploy/APP --timeout=5m` | Wait. Exit code 1 if it fails |
| `kubectl -n NS rollout history deploy/APP` | Earlier versions |
| `kubectl -n NS rollout undo deploy/APP` | Back to the one before |
| `kubectl -n NS rollout undo deploy/APP --to-revision=4` | Back to a chosen one |
| `kubectl -n NS rollout pause deploy/APP` | Stop halfway |
| `kubectl -n NS rollout restart deploy/APP` | New pods, same version |
| `kubectl diff -f manifests/` | What would change |
| `helm upgrade --install APP ./chart -n NS --atomic --timeout 5m` | Deploy, and undo by itself if it fails. In Helm 4 the flag is `--rollback-on-failure` |
| `helm history APP -n NS` | Releases |
| `helm rollback APP 4 -n NS --wait` | Back to release 4 |

A pipeline that ends with `kubectl apply` is green even if every pod crashes. Always wait for `rollout status`.

## Push or GitOps

Argo CD setup and access rules: [kubernetes/argocd.md](../kubernetes/argocd.md).

| | Push: CI runs `kubectl` | GitOps: Argo CD pulls from Git |
|---|---|---|
| Who has cluster access | The CI system | Only the tool inside the cluster |
| What is deployed? | Look in the CI log | Read the Git repository |
| Someone changes it by hand | Nobody notices | Shown, and corrected |
| Undo | `rollout undo` | `git revert` |

The GitOps step in CI changes one line in the config repository:

```bash
git clone --depth 1 "$CONFIG_REPO" config && cd config
(cd apps/shop/qa && kustomize edit set image "shop-api=$IMAGE@$DIGEST")
git commit -am "shop-api qa: $DIGEST"
git push
```

| Command | Use |
|---|---|
| `argocd app list` | Apps and their state |
| `argocd app get APP` | Health, sync, errors |
| `argocd app diff APP` | Git against cluster |
| `argocd app sync APP` | Apply now |
| `argocd app wait APP --health --timeout 300` | Wait until healthy |
| `argocd app history APP` | Earlier versions |

Keep app code and config in separate repositories. Otherwise each deploy commit starts the build again.

## Canary with Argo Rollouts

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: shop-api
spec:
  strategy:
    canary:
      steps:
        - setWeight: 5
        - pause: {duration: 10m}
        - analysis:
            templates:
              - templateName: error-rate
        - setWeight: 25
        - pause: {duration: 10m}
        - setWeight: 50
        - pause: {duration: 10m}
```

```bash
kubectl argo rollouts get rollout shop-api -n shop --watch
kubectl argo rollouts promote shop-api -n shop
kubectl argo rollouts abort shop-api -n shop
```

This is only the strategy part. Without a traffic router (Ingress or service mesh), the weight is approximate, set by the number of pods.

## Database changes

You can undo code in seconds. You cannot undo a dropped column. So every change must work with the old **and** the new code. This is called **expand and contract**.

To rename `name` to `full_name`:

| Release | Database | Code |
|---|---|---|
| 1. Expand | Add `full_name`, empty allowed | Writes both, reads `name` |
| 2. Fill | Copy old rows, in small batches | same |
| 3. Switch | | Reads `full_name`, still writes both |
| 4. Stop | | Uses `full_name` only |
| 5. Contract | Drop `name`, days later | |

Rules:

- Migrations live in Git and run with a tool: Flyway, Liquibase, Alembic, Prisma.
- Run them **once**, as a separate job before the rollout. Not when each pod starts.
- Never change a migration that has already run. Add a new one.
- Set a lock timeout, so a migration fails instead of blocking the whole table.
- Test on a copy with the real size. Take a backup first, and know how long a restore takes.

```sql
SET lock_timeout = '5s';
ALTER TABLE users ADD COLUMN full_name text;
CREATE INDEX CONCURRENTLY idx_users_full_name ON users (full_name);   -- PostgreSQL, not inside a transaction
```

| Flyway command | Use |
|---|---|
| `flyway info` | What has run, what is waiting |
| `flyway validate` | Do the files match what has run? |
| `flyway migrate` | Run what is waiting |
| `flyway repair` | Clean the history after a failed run |
| `flyway clean` | Drops everything. **Destructive.** Keep it disabled |

## Runbook: roll back

Restore the service first. Look for the cause later.

1. **Did a deploy cause it?** Compare the start time with the deploy time.

   ```bash
   kubectl -n shop rollout history deploy/shop-api
   ```

2. **Did a migration run?** If the old code cannot work with the new schema, do not roll back. Fix forward or switch the feature off.
3. **Roll back:**

   | You use | Do |
   |---|---|
   | Feature flag | Switch it off |
   | Argo CD | `git revert` in the config repository, then `argocd app sync APP` |
   | Helm | `helm rollback APP REVISION -n NS --wait` |
   | `kubectl` | `kubectl -n NS rollout undo deploy/APP` |
   | Blue-green | Switch the Service back |

   With Argo CD automatic sync on, `kubectl rollout undo` is reversed within minutes. Revert in Git.

4. **Check:** `rollout status`, error rate, a real request.
5. **Stop the bad version from coming back:** revert the commit on `main` too.
6. Write down what happened, and which test would have caught it.

## Runbook: rollout is stuck

```bash
kubectl -n shop rollout status deploy/shop-api --timeout=10s
kubectl -n shop get pods -l app=shop-api
kubectl -n shop describe pod POD | sed -n '/Events/,$p'
kubectl -n shop logs POD --previous
```

| State | Cause |
|---|---|
| `ImagePullBackOff` | Wrong name or tag, no registry access, or not pushed for this CPU |
| `CrashLoopBackOff` | The app fails: `logs --previous`. Often a missing variable |
| `Pending` | No room, quota, or a volume that cannot attach |
| `Running` but not ready | Readiness check fails: wrong path, port, or a dependency is down |
| `CreateContainerConfigError` | A ConfigMap or Secret does not exist |
| No new pods at all | Quota, or [a policy refuses them](../devsecops/kyverno.md#runbook-policy-blocks-a-deployment) |

Old pods keep serving traffic as long as `maxUnavailable` is 0. There is time to look.

## Before and after

| Before | After |
|---|---|
| Same digest passed QA | `rollout status` is green |
| Migration works with the old code | A smoke test of a real user action |
| Someone knows how to undo it | Error rate and latency for 15 to 30 minutes |
| Dashboards are open | Marked on the dashboard: version and time |
| Not Friday evening | Old version kept until you are sure |
