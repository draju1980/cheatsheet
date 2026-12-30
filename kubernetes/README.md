# Kubernetes

[Back to all topics](../README.md)

You describe what you want in YAML. Controllers compare it with what exists, all the time, and fix the difference.

## Files

| Folder or file | Covers |
|---|---|
| **[resources/](resources/README.md)** | **One file for each resource:** pod, deployment, statefulset, daemonset, job, service, ingress, network policy, configmap, secret, storage, scheduling, autoscaling, RBAC and more |
| [kubectl.md](kubectl.md) | Everyday commands, contexts, output, safe habits |
| [security.md](security.md) | Hardened pods, isolation, etcd encryption, audit, checklist |
| [helm.md](helm.md) | Helm and Kustomize |
| [ingress-controller.md](ingress-controller.md) | NGINX Ingress Controller: install, TLS, sticky sessions, problems, moving to the Gateway API |
| [argocd-setup.md](argocd-setup.md) | Install Argo CD, log in, add repositories and clusters |
| [argocd.md](argocd.md) | GitOps: sync, self-heal, app of apps, access |
| [maintenance.md](maintenance.md) | Upgrades, drains, etcd backup |
| [troubleshooting.md](troubleshooting.md) | Runbooks for each error state |
| [../networking/kubernetes.md](../networking/kubernetes.md) | Network model and DNS |

Rollouts and rollback are in [cicd/deployments.md](../cicd/deployments.md). Security tools are in [devsecops/](../devsecops/README.md).

## Architecture

| Control plane | Does |
|---|---|
| API server | The only door. Everything talks to it |
| etcd | Stores all state. **Lose it and you lose the cluster** |
| Scheduler | Picks a node for each pod. Starts nothing |
| Controller manager | Runs the loops that fix differences |

| Every node | Does |
|---|---|
| kubelet | Starts containers and reports back |
| Container runtime | containerd or CRI-O |
| kube-proxy or CNI | Service networking |

On EKS, AKS and GKE the provider runs the control plane. Nodes, access and workloads are still yours to secure.

## What happens on kubectl apply

Knowing the order tells you where to look.

| Step | Who | Fails as |
|---|---|---|
| 1. Who are you? | API server, authentication | `Unauthorized` |
| 2. May you do this? | API server, RBAC | `Forbidden` |
| 3. Is it allowed here? | Admission: Pod Security, Kyverno, quota | `denied`, `violates PodSecurity`, `exceeded quota` |
| 4. Save it | etcd | Timeouts |
| 5. Create ReplicaSet and pods | Controllers | Deployment exists, but no pods. Look at the ReplicaSet |
| 6. Choose a node | Scheduler | `Pending` |
| 7. Pull and start | kubelet | `ImagePullBackOff`, `ContainerCreating`, `CrashLoopBackOff` |

## Problem to first command

| State | First command | Runbook |
|---|---|---|
| `CrashLoopBackOff` | `kubectl logs POD --previous` | [Go](troubleshooting.md#runbook-crashloopbackoff) |
| `Pending` | `kubectl describe pod POD` | [Go](troubleshooting.md#runbook-pending) |
| `ImagePullBackOff` | `kubectl describe pod POD` | [Go](troubleshooting.md#runbook-imagepullbackoff) |
| `OOMKilled` | `kubectl top pod POD --containers` | [Go](troubleshooting.md#runbook-oomkilled) |
| Service gives no answer | `kubectl get endpointslices -l kubernetes.io/service-name=SVC` | [Go](troubleshooting.md#runbook-service-not-reachable) |
| Node `NotReady` | `kubectl describe node NODE` | [Go](troubleshooting.md#runbook-node-notready) |
| `Forbidden` | `kubectl auth can-i --list` | [Go](resources/rbac.md#runbook-forbidden) |
| No pods at all | `kubectl describe rs -l app=APP` | [Go](troubleshooting.md#runbook-no-pods-are-created) |
| Namespace stuck in `Terminating` | `kubectl get ns NS -o yaml` | [Go](troubleshooting.md#runbook-stuck-in-terminating) |

## Ready for production

- [ ] Two or more replicas, spread over zones
- [ ] Requests set, memory limit set
- [ ] Readiness probe. Liveness probe checks only the app itself
- [ ] [Hardened security context](security.md#hardened-pod), namespace at `restricted`
- [ ] Own service account, no token if the app does not call the API
- [ ] Network policy: deny by default
- [ ] PodDisruptionBudget
- [ ] Image by digest, signed, from your registry
- [ ] Secrets from a vault, not from Git
- [ ] Alerts, and a rollback that someone has tried
