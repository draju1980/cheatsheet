# Secret

[Back to Kubernetes resources](README.md)

Passwords, tokens and certificates.

> A Secret is only **base64**. That is not encryption. Anyone who can read the object, or the YAML in Git, has the password.

## Example

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app
spec:
  automountServiceAccountToken: false
  securityContext: {fsGroup: 10001}
  containers:
    - name: app
      image: registry.example.com/app:1.4.2
      volumeMounts:
        - {name: db, mountPath: /run/secrets/db, readOnly: true}
  volumes:
    - name: db
      secret:
        secretName: db
        defaultMode: 0440
```

Files are better than environment variables. Variables show up in crash reports and are passed on to child processes.

## Commands

| Command | Use |
|---|---|
| `kubectl create secret generic db --from-file=password=./password.txt` | From a file, so not in shell history |
| `kubectl create secret tls web --cert=tls.crt --key=tls.key` | Certificate |
| `kubectl create secret docker-registry reg --docker-server=HOST --docker-username=USER --docker-password="$TOKEN"` | Registry login |
| `kubectl get secret db -o jsonpath='{.data.password}' \| base64 -d` | Read a value |
| `kubectl describe secret db` | Keys and sizes, without values |

## Types

| Type | For |
|---|---|
| `Opaque` | Anything. The default |
| `kubernetes.io/tls` | Certificates |
| `kubernetes.io/dockerconfigjson` | Registry login |
| `kubernetes.io/service-account-token` | **Avoid.** A token that never expires |

## Do it right

1. Keep the real value in Vault or a cloud store and sync it: [External Secrets](../../devsecops/secrets.md#secrets-in-kubernetes).
2. If it must be in Git, encrypt it: [SOPS or Sealed Secrets](../../devsecops/sops.md).
3. [Encrypt etcd](../security.md#protect-secrets).
4. [Find out who can read them](rbac.md#rights-that-lead-to-full-control). `list` is enough to see all values.
5. Whoever can create pods in the namespace can read its Secrets. Keep different teams in different namespaces.

## Rotate

A mounted file changes by itself after a minute or so. A variable does not, so restart the pods. For passwords without downtime: allow two valid ones, switch the app, then remove the old one.
