# kubectl

[Back to Kubernetes](README.md)

## Know where you are

Many outages start with the right command on the wrong cluster.

| Command | Use |
|---|---|
| `kubectl config current-context` | Which cluster? |
| `kubectl config get-contexts` | List them |
| `kubectl config use-context NAME` | Switch |
| `kubectl config set-context --current --namespace=shop` | Set the default namespace |
| `kubectl --context staging -n shop get pods` | Name both. **Best for scripts** |
| `kubectl auth whoami` | Who does the cluster think I am? |

`kubectx` and `kubens` switch faster. Show the context in your shell prompt, with production in red.

## Look

| Command | Use |
|---|---|
| `kubectl get pods -A -o wide` | All pods, with node and IP |
| `kubectl get deploy,sts,ds,svc -n NS` | Several kinds |
| `kubectl get pods -l app=web --show-labels` | Filter by label |
| `kubectl get pods -A --field-selector=status.phase!=Running,status.phase!=Succeeded` | Pods with a problem |
| `kubectl get pods -w` | Watch changes |
| `kubectl describe pod POD` | Settings, state, events |
| `kubectl get events --sort-by=.lastTimestamp` | Recent events |
| `kubectl events --for deployment/web` | Events of one object |
| `kubectl top pods --containers --sort-by=memory` | Usage now |
| `kubectl explain deployment.spec.strategy --recursive` | Documentation of a field |
| `kubectl api-resources --namespaced=true` | All kinds, with short names |

## Logs and shell

| Command | Use |
|---|---|
| `kubectl logs -f deploy/web` | Follow one pod of a Deployment |
| `kubectl logs POD -c CONTAINER --previous` | The container before the crash |
| `kubectl logs -l app=web --all-containers --prefix --tail=50` | All pods with a label |
| `kubectl logs POD --since=15m --timestamps` | By time |
| `kubectl exec -it POD -- sh` | Shell |
| `kubectl debug -it POD --image=busybox:1.37 --target=CONTAINER` | Shell for an image without one |
| `kubectl debug node/NODE -it --image=busybox:1.37` | Shell on a node. The disk is under `/host` |
| `kubectl port-forward svc/web 8080:80` | Reach a Service from your machine |
| `kubectl cp NS/POD:/path ./file` | Copy a file. Needs `tar` in the image |

## Change

| Command | Use |
|---|---|
| `kubectl diff -f app.yaml` | What would change. Exit code 1 means a difference |
| `kubectl apply --dry-run=server -f app.yaml` | Full check by the cluster, with admission |
| `kubectl apply -f app.yaml` | Create or update |
| `kubectl apply -k overlays/prod` | Apply a Kustomize folder |
| `kubectl scale deploy/web --replicas=5` | Scale |
| `kubectl set image deploy/web web=IMAGE` | New image |
| `kubectl rollout restart deploy/web` | New pods, same settings |
| `kubectl label pod POD debug=true` | Add a label. `debug-` removes it |
| `kubectl delete pod POD` | The controller starts a new one |
| `kubectl delete ns NS` | **Destructive.** Deletes everything in it, volumes too if they are set to `Delete` |

With GitOps, change Git. The tool undoes changes made by hand.

## Output for scripts

```bash
# Every image that runs
kubectl get pods -A -o jsonpath='{range .items[*].spec.containers[*]}{.image}{"\n"}{end}' | sort -u

# Own columns
kubectl get pods -A -o custom-columns='NS:.metadata.namespace,NAME:.metadata.name,NODE:.spec.nodeName,IMAGE:.spec.containers[*].image'

# Pods that restarted more than 5 times
kubectl get pods -A -o json | jq -r '.items[]
  | select(any(.status.containerStatuses[]?; .restartCount > 5))
  | "\(.metadata.namespace)/\(.metadata.name)"'

# Containers without a memory limit
kubectl get pods -A -o json | jq -r '.items[] | .metadata as $m | .spec.containers[]
  | select(.resources.limits.memory == null) | "\($m.namespace)/\($m.name) \(.name)"'
```

## Wait instead of sleep

```bash
kubectl -n shop rollout status deploy/web --timeout=5m
kubectl -n shop wait --for=condition=Ready pod -l app=web --timeout=120s
kubectl -n shop wait --for=condition=complete job/migrate --timeout=10m
```

## Start a file quickly

```bash
kubectl create deployment web --image=nginx:1.29 --replicas=3 --dry-run=client -o yaml > web.yaml
kubectl create job migrate --image=registry.example.com/app:1.4.2 --dry-run=client -o yaml -- ./migrate up
kubectl create cronjob backup --image=IMAGE --schedule="0 2 * * *" --dry-run=client -o yaml -- ./backup.sh
```

These have no probes, limits or security settings. Add them.
