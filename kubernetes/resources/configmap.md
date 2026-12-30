# ConfigMap

[Back to Kubernetes resources](README.md)

Settings and config files, outside the image. Short name: `cm`. For passwords use a [Secret](secret.md).

## Example

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app
data:
  LOG_LEVEL: info
  app.yaml: |
    server:
      port: 8080
---
apiVersion: v1
kind: Pod
metadata:
  name: app
spec:
  containers:
    - name: app
      image: registry.example.com/app:1.4.2
      envFrom:
        - configMapRef: {name: app}
      volumeMounts:
        - {name: config, mountPath: /etc/app, readOnly: true}
  volumes:
    - name: config
      configMap: {name: app}
```

`envFrom` takes all keys. Names that are not valid variables, such as `app.yaml`, may be skipped or look odd, so keep files and variables in separate ConfigMaps.

## Commands

| Command | Use |
|---|---|
| `kubectl create configmap app --from-literal=LOG_LEVEL=info` | From a value |
| `kubectl create configmap app --from-file=app.yaml` | From a file |
| `kubectl create configmap app --from-env-file=app.env --dry-run=client -o yaml` | From a list, as YAML |
| `kubectl get configmap app -o yaml` | Show it |

## When does a change arrive?

| Used as | Updates in a running pod |
|---|---|
| Mounted file | Yes, after up to a minute or so |
| Mounted file with `subPath` | **No** |
| Environment variable | **No.** Needs new pods |

## Restart when the config changes

| Way | How |
|---|---|
| Kustomize | `configMapGenerator` puts a hash in the name |
| Helm | An annotation with a checksum of the file |
| Any | The Reloader controller |
| By hand | `kubectl rollout restart deploy/web` |

`immutable: true` on a ConfigMap or Secret stops changes. Create a new one with a new name instead.

## Limits

At most 1 MiB. A pod does not start if its ConfigMap is missing (`CreateContainerConfigError`), unless you set `optional: true`.
