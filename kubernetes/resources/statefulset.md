# StatefulSet

[Back to Kubernetes resources](README.md)

For apps that need a fixed name and their own disk: databases, Kafka. Short name: `sts`.

## Compared with a Deployment

| | Deployment | StatefulSet |
|---|---|---|
| Pod names | Random | `db-0`, `db-1`, `db-2` |
| Disk | Shared or none | One for each pod, stays with it |
| Start and stop | All at once | In order, one at a time |
| DNS for one pod | no | `db-0.db.NS.svc.cluster.local` |

## Example

```yaml
apiVersion: v1
kind: Service
metadata:
  name: db
spec:
  clusterIP: None
  selector: {app: db}
  ports:
    - {name: postgres, port: 5432}
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: db
spec:
  serviceName: db
  replicas: 3
  selector:
    matchLabels: {app: db}
  persistentVolumeClaimRetentionPolicy:
    whenDeleted: Retain
    whenScaled: Retain
  template:
    metadata:
      labels: {app: db}
    spec:
      terminationGracePeriodSeconds: 60
      containers:
        - name: postgres
          image: postgres:17
          ports:
            - {name: postgres, containerPort: 5432}
          volumeMounts:
            - {name: data, mountPath: /var/lib/postgresql/data}
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: [ReadWriteOncePod]
        storageClassName: fast-retain
        resources:
          requests: {storage: 20Gi}
```

This gives three separate databases. It does not set up replication, failover or backup. For that, use a managed service or an operator such as CloudNativePG.

## Good to know

| Point | Detail |
|---|---|
| Needs a headless Service | `clusterIP: None`. Gives `db-0.db.NS.svc.cluster.local` |
| Volumes stay | Deleting or scaling down keeps the claims. Delete them yourself |
| Updates | From the highest number down, one at a time |
| Test on some pods first | `updateStrategy.rollingUpdate.partition: 2` changes only pods 2 and up |

## Commands

| Command | Use |
|---|---|
| `kubectl rollout status sts/db` | Follow an update |
| `kubectl scale sts/db --replicas=2` | Removes the highest number first. The disk stays |
| `kubectl delete sts db --cascade=orphan` | Delete the object, keep the pods. To change a fixed field |
| `kubectl get pvc -l app=db` | The disks |

## Problem to fix

| Problem | Fix |
|---|---|
| `db-1` never starts | It waits for `db-0` to be ready. Look at `db-0` |
| `updates to statefulset spec ... are forbidden` | Most fields are fixed, such as the disk size. Grow the PVCs, then use `--cascade=orphan` and apply again |
| Pod stuck on a dead node | Kubernetes will not start a second copy, to protect the data. Make sure the node is off, then `kubectl delete node NODE` |
