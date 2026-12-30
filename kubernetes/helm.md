# Helm and Kustomize

[Back to Kubernetes](README.md)

| | Helm | Kustomize |
|---|---|---|
| Way | Templates with values | Plain YAML with small changes on top |
| Good for | Software from others, many options | Your own apps, few differences |
| Undo | Release history | `git revert` |
| Tool | `helm` | Built into `kubectl` |

> Helm 3 gets security fixes only until February 2027. Helm 4 uses the same charts. Two flags have new names: `--atomic` is now `--rollback-on-failure`, and `--force` is `--force-replace`.

## Helm commands

| Command | Use |
|---|---|
| `helm upgrade --install web ./chart -n shop -f values-prod.yaml --rollback-on-failure --timeout 5m` | Install or update, undo by itself if it fails |
| `helm template web ./chart -f values-prod.yaml` | Show the YAML, change nothing |
| `helm lint ./chart -f values-prod.yaml` | Check the chart |
| `helm diff upgrade web ./chart -f values-prod.yaml` | What would change. Needs the `diff` plugin |
| `helm list -A` | Releases |
| `helm history web -n shop` | Versions |
| `helm rollback web 4 -n shop --wait` | Back to version 4 |
| `helm get values web -n shop` | Values you set. Add `--all` for defaults too |
| `helm get manifest web -n shop` | What was applied |
| `helm uninstall web -n shop` | **Destructive.** Deletes the release. Volumes from a StatefulSet stay |
| `helm show values oci://REGISTRY/CHART --version 1.2.3` | Options of a chart |
| `helm dependency update ./chart` | Get sub-charts, write `Chart.lock` |

If Argo CD runs the app, use Git. `helm rollback` would be undone, and Argo CD releases are not in `helm list`.

## A chart

```text
chart/
  Chart.yaml            name, version, dependencies
  Chart.lock            exact sub-chart versions, commit it
  values.yaml           defaults
  values.schema.json    which values are allowed
  templates/
```

```yaml
spec:
  replicas: {{ .Values.replicas }}
  template:
    metadata:
      annotations:
        checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
    spec:
      containers:
        - name: api
          image: "{{ .Values.image.repository }}@{{ required "image.digest is required" .Values.image.digest }}"
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
```

| Part | Does |
|---|---|
| `checksum/config` | New pods when the ConfigMap changes |
| `required` | Stops with a clear message when a value is missing |
| `nindent 12` | New line, and 12 spaces in front |
| `{{-` | Removes the space before it |

## Helm safely

| Do | Why |
|---|---|
| Fix the chart version | A new version can change everything |
| Read `helm template` before the first install | Charts can create cluster admin rights |
| No secrets in values files | They are in Git, and in the release Secret in the cluster |
| Scan what comes out | See below |
| Verify signed charts | `cosign verify` for charts in an OCI registry |

```bash
helm template web ./chart -f values-prod.yaml > out.yaml
kubeconform -strict -summary -ignore-missing-schemas out.yaml
trivy config --severity HIGH,CRITICAL --exit-code 1 out.yaml
grep -nE 'cluster-admin|privileged: true|hostPath' out.yaml
```

Helm saves each release as a Secret of type `helm.sh/release.v1`. Whoever can read Secrets can read all your values.

## Kustomize

```text
app/
  base/          deployment.yaml  service.yaml  kustomization.yaml
  overlays/
    qa/          kustomization.yaml
    prod/        kustomization.yaml
```

`overlays/prod/kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: shop-prod
resources:
  - ../../base
images:
  - name: shop-api
    newName: registry.example.com/shop-api
    digest: sha256:0000000000000000000000000000000000000000000000000000000000000000
replicas:
  - name: api
    count: 5
configMapGenerator:
  - name: app
    literals:
      - LOG_LEVEL=warn
patches:
  - target: {kind: Deployment, name: api}
    patch: |-
      - op: replace
        path: /spec/template/spec/containers/0/resources/limits/memory
        value: 1Gi
```

| Command | Use |
|---|---|
| `kubectl kustomize overlays/prod` | Show the result |
| `kubectl diff -k overlays/prod` | Compare with the cluster |
| `kubectl apply -k overlays/prod` | Apply |
| `kustomize edit set image shop-api=REGISTRY/shop-api@sha256:DIGEST` | Change the image from CI |

`configMapGenerator` adds a hash to the name, so a change makes new pods by itself.

One folder for each environment on one branch. Not one branch for each environment.

## Problem to fix

| Message | Fix |
|---|---|
| `another operation (install/upgrade/rollback) is in progress` | The last run was cut off. `helm history`, then `helm rollback` to the last good version |
| `cannot re-use a name that is still in use` | Use `helm upgrade --install` |
| `invalid ownership metadata` | The object was made without Helm. `helm upgrade --take-ownership` |
| `context deadline exceeded` | Pods did not become ready. Look at the pods, not at Helm |
| `error converting YAML to JSON` | Wrong spaces. Look at the output of `helm template --debug` |
| `no matches for kind` | A CRD is missing, or an old API version |
| CRDs are not updated | Helm installs files in `crds/` only once. Apply new ones yourself first |
