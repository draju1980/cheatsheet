# DaemonSet

[Back to Kubernetes resources](README.md)

Runs one pod on every node: log collectors, monitoring, security agents, network plugins. Short name: `ds`.

## Example

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: log-agent
  namespace: logging
spec:
  selector:
    matchLabels: {app: log-agent}
  updateStrategy:
    type: RollingUpdate
    rollingUpdate: {maxUnavailable: 10%}
  template:
    metadata:
      labels: {app: log-agent}
    spec:
      priorityClassName: system-node-critical
      tolerations:
        - operator: Exists
      containers:
        - name: agent
          image: registry.example.com/log-agent:3.2.0
          resources:
            requests: {cpu: 50m, memory: 128Mi}
            limits: {memory: 128Mi}
          volumeMounts:
            - {name: logs, mountPath: /var/log, readOnly: true}
      volumes:
        - name: logs
          hostPath: {path: /var/log}
```

| Setting | Why |
|---|---|
| `tolerations: Exists` | Runs on nodes with any taint too. Needed for security agents, or some nodes have no eyes |
| `priorityClassName` | Is not pushed out when the node is full |
| Small requests | You pay for them on **every** node |

## Commands

| Command | Use |
|---|---|
| `kubectl get ds -A` | `DESIRED` and `READY` should be equal |
| `kubectl rollout status ds/log-agent -n logging` | Follow an update |
| `kubectl get pods -n logging -o wide` | Which node is missing? |

## Security

Agents often have `hostPath`, `hostNetwork` or root. A hole in one gives an attacker **every node**.

- Mount only the folders it needs, read only.
- Keep it in its own namespace. That namespace needs the `privileged` level, so give few people access.
- Its service account should not be able to read all Secrets.
- Pin and scan the image like your own.
