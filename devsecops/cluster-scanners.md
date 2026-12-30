# Cluster scanners: kube-bench, Kubescape, KubeLinter

[Back to DevSecOps](README.md)

| Tool | Looks at | When |
|---|---|---|
| **KubeLinter** | YAML and Helm charts | Pull request |
| **Kubescape** | YAML, and the running cluster, with RBAC | Pull request, and every week |
| **kube-bench** | Settings of nodes and control plane, against the CIS benchmark | After each upgrade |
| **Trivy** (`trivy k8s`) | Images and settings of a cluster | Every week |
| `kubeconform` | Is the YAML valid at all? | Pull request |

Do not start with `kube-hunter` or Terrascan. They are no longer developed.

## KubeLinter

```bash
kube-linter lint manifests/
helm template shop ./chart -f values-prod.yaml | kube-linter lint -
kube-linter checks list
```

`.kube-linter.yaml`:

```yaml
checks:
  addAllBuiltIn: false
  include:
    - run-as-non-root
    - no-read-only-root-fs
    - unset-memory-requirements
    - latest-tag
    - privileged-container
    - host-network
    - env-var-secret
    - no-liveness-probe
    - no-readiness-probe
  exclude:
    - unset-cpu-requirements
```

An exception, with a reason, on the object itself:

```yaml
metadata:
  annotations:
    ignore-check.kube-linter.io/no-read-only-root-fs: "Old app writes to its folder. SEC-170, until 2027-03-31"
```

## Kubescape

```bash
kubescape scan                                            # the cluster of the current context
kubescape scan framework nsa --exclude-namespaces kube-system,falco
kubescape scan framework cis-v1.12.0
kubescape scan manifests/ --severity-threshold high       # exit code 1 from this level on
kubescape scan control C-0016 -v                          # one check, with all objects
kubescape scan --format sarif --output results.sarif manifests/
```

It reports to nobody unless you add an account. `--keep-local` makes sure of it.

## kube-bench

Runs on the node, as a Job:

```bash
kubectl apply -f https://raw.githubusercontent.com/aquasecurity/kube-bench/v0.17.0/job.yaml
kubectl wait --for=condition=complete job/kube-bench --timeout=120s
kubectl logs job/kube-bench | grep -E '^\[FAIL\]|^== Summary'
kubectl delete job kube-bench
```

For managed clusters use the right file: `job-eks.yaml`, `job-aks.yaml`, `job-gke.yaml`. There you cannot see or change the control plane.

Read the job before you apply it. It mounts folders of the node.

| Result | Means |
|---|---|
| `[PASS]` | Good |
| `[FAIL]` | Fix it. The text under "Remediations" says how |
| `[WARN]` | A person must look |

## Trivy

```bash
trivy k8s --report summary --severity CRITICAL,HIGH
trivy k8s --include-namespaces shop --report all
```

The Trivy Operator does this all the time and saves the results as objects: `kubectl get vulnerabilityreports -A`.

## What to fix first

1. Who has [cluster admin](../kubernetes/resources/rbac.md#rights-that-lead-to-full-control)?
2. Privileged pods and `hostPath`
3. API server or kubelet open to the world
4. Namespaces without Pod Security and without a network policy
5. Images with critical holes that can be fixed
6. All the rest

A score of 100% is not the goal. System agents will always "fail" some checks. Write the exceptions down.

## In a pull request

```yaml
name: manifests
on:
  pull_request:
    paths: ["manifests/**"]
permissions:
  contents: read
jobs:
  scan:
    runs-on: ubuntu-24.04
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - run: docker run --rm -v "$PWD:/w" ghcr.io/yannh/kubeconform:v0.8.0 -strict -summary -ignore-missing-schemas /w/manifests
      - run: docker run --rm -v "$PWD:/w" stackrox/kube-linter:v0.8.3 lint /w/manifests --config /w/.kube-linter.yaml
```

Scanners find the problem. [Kyverno](kyverno.md) stops it.
