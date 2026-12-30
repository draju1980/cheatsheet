# Probes

[Back to Kubernetes resources](README.md)

How Kubernetes finds out if a container works.

## Three kinds

| Probe | Question | If it fails |
|---|---|---|
| Startup | Has it finished starting? | Container restarts after all tries. The other probes wait until it passes |
| Readiness | Can it take traffic now? | Removed from the Service. **No restart** |
| Liveness | Is it stuck for good? | Container restarts |

## Example

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: probes
spec:
  containers:
    - name: app
      image: registry.example.com/app:1.4.2
      ports:
        - {name: http, containerPort: 8080}
      startupProbe:
        httpGet: {path: /healthz, port: http}
        periodSeconds: 5
        failureThreshold: 30
      readinessProbe:
        httpGet: {path: /ready, port: http}
        periodSeconds: 5
        timeoutSeconds: 3
      livenessProbe:
        httpGet: {path: /healthz, port: http}
        periodSeconds: 10
        timeoutSeconds: 3
        failureThreshold: 3
```

The app gets 5 x 30 = 150 seconds to start.

## Ways to check

| Type | Example | Use for |
|---|---|---|
| HTTP | `httpGet: {path: /ready, port: 8080}` | Web apps. Any code from 200 to 399 is good |
| gRPC | `grpc: {port: 9090}` | gRPC services with the health protocol |
| TCP | `tcpSocket: {port: 5432}` | Says only that the port is open |
| Command | `exec: {command: [pg_isready]}` | Databases. Starts a process each time, so not too often |

## Common mistakes

| Mistake | Result |
|---|---|
| Liveness checks the database | A short database problem restarts **every** pod |
| No startup probe on a slow app | Killed before it is up, again and again |
| No readiness probe | Traffic arrives too early, and broken versions roll out |
| `timeoutSeconds` left at 1 | Restarts under load. Use 3 to 5 |

## Security

The kubelet calls these addresses without a login. Return only `ok`. Do not show versions, settings or a list of dependencies on a public path.

## Find problems

```bash
kubectl describe pod POD | grep -iE 'liveness|readiness|startup|unhealthy'
kubectl get events --field-selector reason=Unhealthy --sort-by=.lastTimestamp
```

`Readiness probe failed` means no traffic. `Liveness probe failed` followed by `Killing` means a restart.
