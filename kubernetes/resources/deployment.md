# Deployment

[Back to Kubernetes resources](README.md)

Runs copies of a stateless app and replaces them step by step. Short name: `deploy`.

A Deployment makes a ReplicaSet for each version, and the ReplicaSet makes the pods. Never create a ReplicaSet yourself.

## Example to copy

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  labels: {app: web}
spec:
  replicas: 3
  revisionHistoryLimit: 5
  selector:
    matchLabels: {app: web}
  template:
    metadata:
      labels: {app: web}
    spec:
      serviceAccountName: web
      automountServiceAccountToken: false
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        fsGroup: 10001
        seccompProfile: {type: RuntimeDefault}
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels: {app: web}
      containers:
        - name: web
          image: registry.example.com/web:1.4.2
          ports:
            - {name: http, containerPort: 8080}
          resources:
            requests: {cpu: 100m, memory: 256Mi}
            limits: {memory: 256Mi}
          startupProbe:
            httpGet: {path: /healthz, port: http}
            periodSeconds: 5
            failureThreshold: 30
          readinessProbe:
            httpGet: {path: /ready, port: http}
            periodSeconds: 5
          livenessProbe:
            httpGet: {path: /healthz, port: http}
            periodSeconds: 10
            failureThreshold: 3
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: {drop: [ALL]}
          volumeMounts:
            - {name: tmp, mountPath: /tmp}
      volumes:
        - name: tmp
          emptyDir: {sizeLimit: 100Mi}
```

`spec.selector` cannot be changed later. Choose the labels well.

## Commands

| Command | Use |
|---|---|
| `kubectl create deploy web --image=IMAGE --dry-run=client -o yaml` | Start a file |
| `kubectl rollout status deploy/web --timeout=5m` | Wait for a rollout |
| `kubectl rollout history deploy/web --revision=3` | Look at one version |
| `kubectl rollout undo deploy/web` | Back to the version before |
| `kubectl rollout restart deploy/web` | New pods, same version |
| `kubectl scale deploy/web --replicas=5` | More copies |
| `kubectl set image deploy/web web=IMAGE` | New image |
| `kubectl get rs -l app=web` | The ReplicaSets behind it |

## Update strategy

| Setting | Does |
|---|---|
| `maxSurge: 1` | One extra pod during the update |
| `maxUnavailable: 0` | Never fewer pods than wanted |
| `minReadySeconds: 10` | A new pod must stay ready this long |
| `progressDeadlineSeconds: 300` | Reports the rollout as failed after this time. It does **not** roll back |
| `strategy.type: Recreate` | Stop all, then start. For apps that cannot run twice, or with a one-node disk |

Strategies, canary and rollback runbooks: [cicd/deployments.md](../../cicd/deployments.md).

## Problem to fix

| Problem | Fix |
|---|---|
| No pods appear | The error is on the ReplicaSet: `kubectl describe rs -l app=web` |
| `field is immutable` | You changed `selector`. Delete the Deployment and create it again |
| Rollout never ends | New pods are not ready. [Runbook](../../cicd/deployments.md#runbook-rollout-is-stuck) |
| Config changed, pods did not | [Restart on changes](configmap.md#restart-when-the-config-changes) |
| Replicas jump back | The HPA or GitOps owns the number |
