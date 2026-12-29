# Kyverno and Pod Security

[Back to DevSecOps](README.md)

Admission control: the cluster itself refuses what breaks the rules. It is the last check, and it also covers people who use `kubectl` directly and skip the pipeline.

## Start with what is built in

Pod Security Admission needs no installation. Set labels on the namespace:

```bash
# 1. See what would break. Changes nothing
kubectl label --dry-run=server --overwrite ns shop pod-security.kubernetes.io/enforce=restricted

# 2. Warn and audit first
kubectl label --overwrite ns shop \
  pod-security.kubernetes.io/warn=restricted \
  pod-security.kubernetes.io/audit=restricted

# 3. Enforce
kubectl label --overwrite ns shop pod-security.kubernetes.io/enforce=restricted
```

| Level | Allows |
|---|---|
| `privileged` | Everything. For system namespaces only |
| `baseline` | Blocks the known ways to break out |
| `restricted` | Non-root, no extra rights, seccomp on. **Use it for your apps** |

Use Kyverno for what this cannot do: allowed registries, signatures, required labels, automatic changes.

## Kyverno policy types

`ClusterPolicy` and `Policy` are deprecated since Kyverno 1.17. Write new policies with the types below. Their rules are written in CEL, the language Kubernetes itself uses.

| Kind (`policies.kyverno.io/v1`) | Does |
|---|---|
| `ValidatingPolicy` | Allow or refuse |
| `MutatingPolicy` | Change a resource, such as adding defaults |
| `GeneratingPolicy` | Create a resource, such as a NetworkPolicy for each new namespace |
| `ImageValidatingPolicy` | Check image signatures |
| `DeletingPolicy` | Clean up on a schedule |

| `validationActions` | Effect |
|---|---|
| `Audit` | Allow it, write a report |
| `Warn` | Allow it, show a warning in `kubectl` |
| `Deny` | Refuse it |

## Only our registry, never latest

```yaml
apiVersion: policies.kyverno.io/v1
kind: ValidatingPolicy
metadata:
  name: allowed-images
spec:
  validationActions: [Deny]
  matchConstraints:
    resourceRules:
      - apiGroups: [""]
        apiVersions: [v1]
        operations: [CREATE, UPDATE]
        resources: [pods]
  variables:
    - name: allContainers
      expression: >-
        object.spec.containers +
        object.spec.?initContainers.orValue([]) +
        object.spec.?ephemeralContainers.orValue([])
  validations:
    - expression: >-
        variables.allContainers.all(c, c.image.startsWith('registry.example.com/'))
      message: "Images must come from registry.example.com/"
    - expression: >-
        variables.allContainers.all(c, c.image.contains('@sha256:') ||
        (c.image.matches('.*:[^/]+$') && !c.image.endsWith(':latest')))
      message: "Use a fixed tag or a digest, not latest"
```

Keep the `/` at the end of the registry name. Without it, `registry.example.com.evil.io/app` also passes.

Check init and ephemeral containers too. A rule that reads only `containers` is easy to get around.

## Limits and non-root

```yaml
apiVersion: policies.kyverno.io/v1
kind: ValidatingPolicy
metadata:
  name: safe-pods
spec:
  validationActions: [Audit]
  matchConstraints:
    resourceRules:
      - apiGroups: [""]
        apiVersions: [v1]
        operations: [CREATE, UPDATE]
        resources: [pods]
  validations:
    - expression: >-
        object.spec.containers.all(c,
        has(c.resources) && has(c.resources.limits) && 'memory' in c.resources.limits)
      message: "Every container needs a memory limit"
    - expression: >-
        object.spec.?securityContext.?runAsNonRoot.orValue(false) ||
        object.spec.containers.all(c, c.?securityContext.?runAsNonRoot.orValue(false))
      message: "Set runAsNonRoot: true"
```

## Only signed images

```yaml
apiVersion: policies.kyverno.io/v1
kind: ImageValidatingPolicy
metadata:
  name: signed-images
spec:
  validationActions: [Deny]
  matchConstraints:
    resourceRules:
      - apiGroups: [""]
        apiVersions: [v1]
        operations: [CREATE, UPDATE]
        resources: [pods]
  matchImageReferences:
    - glob: "registry.example.com/*"
  attestors:
    - name: pipeline
      cosign:
        keyless:
          identities:
            - subject: https://github.com/ACME/shop/.github/workflows/release.yml@refs/heads/main
              issuer: https://token.actions.githubusercontent.com
        ctlog:
          url: https://rekor.sigstore.dev
  validations:
    - expression: >-
        images.containers.map(image, verifyImageSignatures(image, [attestors.pipeline])).all(e, e > 0)
      message: "Image is not signed by the release workflow"
```

In the cluster, Kyverno looks up the tag and replaces it with the digest. The `kyverno` command does not, so test this policy with an image given by digest.

This checks only images that match the glob, so use it together with the registry policy above.

## Test before the cluster

```bash
kyverno apply policies/ --resource manifests/                 # exit code 1 on a violation. Run it in CI
kyverno apply policies/ --resource pod.yaml --detailed-results
kyverno test tests/                                           # expected results in kyverno-test.yaml
helm template shop ./chart | kyverno apply policies/ --resource -
```

## See results in the cluster

```bash
kubectl get validatingpolicies,imagevalidatingpolicies
kubectl get policyreports -A                                  # pass and fail for each resource
kubectl get policyreports -A -o json \
  | jq -r '.items[] | .scope as $s | .results[]? | select(.result=="fail")
           | "\($s.namespace)/\($s.name)\t\(.policy)\t\(.message)"'
kubectl get events -A --field-selector reason=PolicyViolation
```

## Roll out a policy

1. Write it, with tests, in Git.
2. Deploy it as `Audit`.
3. Read the reports for a week or two. Fix the workloads, or the policy.
4. Add `Warn`, so developers see it.
5. Switch to `Deny`, one namespace at a time, production last.
6. Keep exceptions in Git too, with an owner and an end date (`PolicyException`).

## Runbook: policy blocks a deployment

The Deployment exists but has no pods. The error is on the ReplicaSet, not the Deployment:

```bash
kubectl -n shop get events --sort-by=.lastTimestamp | grep -iE 'denied|forbidden|violat' | tail
kubectl -n shop describe rs -l app=shop | tail -20
```

1. Read the message. It names the policy and the rule.
2. Fix the manifest. This is nearly always the right answer.
3. Is the policy wrong? Change it in Git, with a review.
4. A real emergency: a `PolicyException` for that one workload. Do not delete the policy.

## Runbook: nothing can be created in the cluster

If the Kyverno pods are down and the webhook fails closed, the cluster refuses everything it matches.

```bash
kubectl -n kyverno get pods
kubectl get validatingwebhookconfigurations,mutatingwebhookconfigurations | grep kyverno
kubectl -n kyverno rollout restart deployment kyverno-admission-controller
```

- Prevent it: three replicas of the admission controller, spread over nodes.
- Leave `kube-system` and `kyverno` out of the webhook, so the cluster can repair itself.
- Last resort: delete the Kyverno webhook configurations. Kyverno creates them again when it starts. Until then **no policy is enforced**.

## Runtime: Falco

Admission checks what starts. Falco watches what running containers do, such as a shell in a container, a write to `/etc`, or a call to an unknown address.

```bash
kubectl -n falco logs -l app.kubernetes.io/name=falco --tail=50 | grep -E 'Warning|Error|Critical'
```

Start with a few rules that should never fire in your apps. Send them to a channel somebody reads.
