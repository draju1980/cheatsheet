# Upgrades and maintenance

[Back to Kubernetes](README.md)

## Versions

A new minor version comes about three times a year. Each one gets fixes for around 14 months. Plan at least one or two upgrades a year, because old versions get no security fixes. Managed clusters charge more for old versions, or upgrade them for you.

| Rule | Detail |
|---|---|
| Control plane first, nodes after | Nodes may be up to three minor versions behind, never ahead |
| One minor version at a time | You cannot skip versions of the control plane |
| No way back | The control plane cannot be downgraded. Test on another cluster |

```bash
kubectl version
kubectl get nodes -o custom-columns='NAME:.metadata.name,KUBELET:.status.nodeInfo.kubeletVersion,OS:.status.nodeInfo.osImage'
```

## Before an upgrade

- [ ] Read the "urgent upgrade notes" of the new version
- [ ] Find old API versions
- [ ] Check the add-ons: CNI, CSI, ingress or gateway, cert-manager, Kyverno, metrics-server
- [ ] No [disruption budget](resources/pod-disruption-budget.md#commands) blocks drains
- [ ] Two replicas of everything important
- [ ] Back up etcd, or take a Velero backup
- [ ] Upgrade a test cluster first

```bash
# Is something still calling old APIs?
kubectl get --raw /metrics | grep '^apiserver_requested_deprecated_apis'

# What do the manifests in Git use?
pluto detect-files -d manifests/
```

## Upgrade

| Platform | Command |
|---|---|
| EKS | `aws eks update-cluster-version --name C --kubernetes-version 1.37`, then node groups and add-ons |
| AKS | `az aks upgrade -g RG -n C --kubernetes-version 1.37.X` |
| GKE | `gcloud container clusters upgrade C --region=R --master --cluster-version=1.37`, then each node pool: [gke.md](../gcp/gke.md#node-pools-and-upgrades) |
| kubeadm | `sudo kubeadm upgrade plan`, then `sudo kubeadm upgrade apply v1.37.X` on the first control plane node |

Then replace the nodes. New nodes are cleaner than changed ones.

## Drain a node

```bash
kubectl cordon NODE                                                      # no new pods
kubectl drain NODE --ignore-daemonsets --delete-emptydir-data --timeout=10m
# do the work, or delete the machine
kubectl uncordon NODE                                                    # use it again
```

| Flag | Means |
|---|---|
| `--ignore-daemonsets` | Leave those pods. They belong to the node |
| `--delete-emptydir-data` | Accept that temporary data is lost |
| `--dry-run=server` | Only show which pods would move |
| `--disable-eviction` | **Ignores disruption budgets.** Only in an emergency |
| `--force` | Also deletes bare pods. Nobody starts them again |

## Runbook: a drain hangs

1. The output says it: `Cannot evict pod as it would violate the pod's disruption budget`.
2. `kubectl get pdb -A`: which one allows 0?
3. Are its pods unhealthy? Fix them first. They block the budget.
4. One replica only? Scale to two, wait until the second is ready, and the drain goes on.
5. `minAvailable` equal to the number of replicas? The budget is wrong. Change it to `maxUnavailable: 1`.

## etcd backup, self-managed only

```bash
export ETCDCTL_ENDPOINTS=https://127.0.0.1:2379
export ETCDCTL_CACERT=/etc/kubernetes/pki/etcd/ca.crt
export ETCDCTL_CERT=/etc/kubernetes/pki/etcd/server.crt
export ETCDCTL_KEY=/etc/kubernetes/pki/etcd/server.key

sudo -E etcdctl endpoint health
sudo -E etcdctl snapshot save /backup/etcd-$(date +%F).db
etcdutl snapshot status /backup/etcd-$(date +%F).db -w table
```

- Copy it off the machine, **encrypted**. It holds every Secret of the cluster.
- Keep `/etc/kubernetes/pki` too, and the encryption keys. Without them the backup is useless.
- Practise the restore: stop the API server, `etcdutl snapshot restore`, start again.

A full etcd disk stops all changes, while running apps go on. Watch its size (`etcdctl endpoint status -w table`) and disk speed.

## Certificates, kubeadm only

```bash
sudo kubeadm certs check-expiration
sudo kubeadm certs renew all        # then restart the control plane pods
```

They last one year. An upgrade renews them. A cluster that nobody touches for a year stops working.

## Regular work

| How often | What |
|---|---|
| Weekly | New node images, or let Karpenter replace nodes by age |
| Monthly | Add-ons, unused resources, [cluster scan](../devsecops/cluster-scanners.md) |
| Every quarter | Who has cluster admin? Restore a backup as a test |
| Twice a year or more | Minor version upgrade |
