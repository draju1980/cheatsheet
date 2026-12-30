# PersistentVolume, claim and StorageClass

[Back to Kubernetes resources](README.md)

| Object | Is |
|---|---|
| PersistentVolume (PV) | The real disk |
| PersistentVolumeClaim (PVC) | A request for a disk: size and access mode |
| StorageClass | Creates disks on demand, through a CSI driver |

## Example

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-retain
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  encrypted: "true"
reclaimPolicy: Retain
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data
spec:
  accessModes: [ReadWriteOnce]
  storageClassName: fast-retain
  resources:
    requests:
      storage: 20Gi
```

| Setting | Why |
|---|---|
| `reclaimPolicy: Retain` | Deleting the claim keeps the disk. The default for most classes is **`Delete`** |
| `WaitForFirstConsumer` | Creates the disk in the zone where the pod runs |
| `encrypted: "true"` | Encryption at rest |
| `allowVolumeExpansion` | Lets you grow it later. Shrinking is not possible |

| Access mode | Means |
|---|---|
| `ReadWriteOnce` | One **node**. Two pods on the same node can both write |
| `ReadWriteOncePod` | One pod only. Safest for a database |
| `ReadWriteMany` | Many nodes. Needs NFS, EFS, Azure Files |
| `ReadOnlyMany` | Many nodes, read only |

## Commands

| Command | Use |
|---|---|
| `kubectl get pvc,pv` | Claims and disks |
| `kubectl describe pvc data` | Why is it `Pending`? |
| `kubectl get sc` | Classes. One is marked as default |
| `kubectl patch pvc data -p '{"spec":{"resources":{"requests":{"storage":"50Gi"}}}}'` | Grow it |
| `kubectl patch pv PV -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'` | Protect an existing disk |
| `kubectl delete pvc data` | **Destructive** if the policy is `Delete` |

Check what a namespace would lose before you delete it:

```bash
kubectl get pv -o custom-columns='PV:.metadata.name,NS:.spec.claimRef.namespace,CLAIM:.spec.claimRef.name,POLICY:.spec.persistentVolumeReclaimPolicy'
```

## Snapshots and backup

```yaml
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata:
  name: data-before-upgrade
spec:
  volumeSnapshotClassName: csi-aws
  source:
    persistentVolumeClaimName: data
```

| | Protects from | Not from |
|---|---|---|
| Persistent volume | A pod or node that dies | Deletion, corruption |
| Snapshot | Mistakes in the app | A lost cloud account |
| Velero, to another account | All of the above, with the manifests | Nothing, if you never test a restore |

For databases use the database's own backup as well. A disk snapshot may catch it in the middle of a write.

## Other volume types

| Type | Lives as long as | Use for |
|---|---|---|
| `emptyDir` | The pod | Temporary files. Set `sizeLimit`, or it can fill the node |
| `emptyDir` with `medium: Memory` | The pod | Secrets at run time. Counts as memory |
| `configMap`, `secret` | | Files from those objects |
| `hostPath` | The node | **Avoid** |

## Problem to fix

| Problem | Fix |
|---|---|
| PVC `Pending`, `waiting for first consumer` | Normal. It is created when a pod uses it |
| PVC `Pending`, no such class | Wrong `storageClassName`, or there is no default class |
| `Multi-Attach error` | The disk is still on the old node. Wait, or remove the dead node. Use `Recreate` for one-replica apps |
| `volume node affinity conflict` | The disk is in another zone. The pod must run there |
| `permission denied` when writing | Set `fsGroup` in the pod's security context |
| PV is `Released`, not reusable | Data is kept. Remove `spec.claimRef` to use it again |

Avoid `hostPath`. It ties the pod to one node, and it is a common way to break out. The `restricted` and `baseline` levels both forbid it.
