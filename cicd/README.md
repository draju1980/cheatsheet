# CI/CD

[Back to all topics](../README.md)

## Files

| File | Covers |
|---|---|
| [github-actions.md](github-actions.md) | Workflow syntax, a complete secure pipeline, caching, reusable workflows |
| [jenkins.md](jenkins.md) | Jenkinsfile, credentials, agents, shared libraries, securing the server |
| [deployments.md](deployments.md) | Promotion, strategies, rollback, GitOps, database changes |
| [nexus.md](nexus.md) | Artifact repository: types, client setup, access, clean-up, backup |
| [troubleshooting.md](troubleshooting.md) | Runbooks: failing, flaky and slow pipelines |

Azure DevOps is in [azure/devops-pipelines.md](../azure/devops-pipelines.md). Security checks are in [devsecops/](../devsecops/README.md). Build commands are in [build-tools/](../build-tools/README.md).

## Words to know

| Word | Means |
|---|---|
| Continuous integration | Every change is merged often, built and tested automatically |
| Continuous **delivery** | Every change is ready for production. A person presses the button |
| Continuous **deployment** | Every change that passes goes to production by itself |
| Artifact | The result of a build: an image, a jar, a package |
| Promotion | The **same** artifact moves from QA to staging to production |
| Quality gate | A check that stops the pipeline |

## Order of a pipeline

Cheap and quick checks first. Nothing is pushed before it is scanned.

| Step | Tool | Blocks |
|---|---|---|
| 1. Secrets | Gitleaks | yes |
| 2. Infrastructure code, libraries | Checkov, `trivy fs` | yes |
| 3. Lint, unit tests | Your language | yes |
| 4. Code security and quality | Semgrep, SonarQube | yes, on new code |
| 5. Build the image, once | BuildKit | yes |
| 6. Scan the image | `trivy image` | yes, if fixable |
| 7. SBOM, push, sign | Syft, Cosign | yes |
| 8. Deploy to QA, smoke test | Argo CD, Helm, `kubectl` | yes |
| 9. Test the running app | ZAP baseline | on high risk |
| 10. Approval | A person | yes |
| 11. Deploy the **same digest** to production | as in 8 | yes |

Steps 2 to 4 can run at the same time.

## Which event runs what

| Event | Run |
|---|---|
| Pull request | Steps 1 to 6. No push, no deploy, no secrets for forks |
| Merge to `main` | Steps 1 to 9 |
| Approval or release tag | Steps 10 and 11. Never build again |
| Every night | Full ZAP scan, registry rescan, dependency updates |

## Problem to runbook

| Problem | Go to |
|---|---|
| The pipeline fails | [troubleshooting.md](troubleshooting.md#runbook-pipeline-fails) |
| It fails only sometimes | [troubleshooting.md](troubleshooting.md#runbook-flaky-test) |
| It is slow | [troubleshooting.md](troubleshooting.md#runbook-slow-pipeline) |
| The new version is broken | [deployments.md](deployments.md#runbook-roll-back) |
| A deploy hangs | [deployments.md](deployments.md#runbook-rollout-is-stuck) |
| 401, 403 or 400 from the registry | [nexus.md](nexus.md#what-the-error-code-means) |

## Is it getting better? DORA metrics

| Metric | Asks |
|---|---|
| Deployment frequency | How often do we release? |
| Lead time for changes | How long from commit to production? |
| Change failure rate | How many releases cause a problem? |
| Time to restore | How long until it works again? |

Look at all four. Speed without the failure rate says little.

## Rules

- Build once, deploy many times. Only configuration differs between environments.
- Tag with the commit SHA, deploy by digest, never `latest`.
- The pipeline is code: in Git, reviewed, with an owner.
- Keep the main branch working. A red `main` is fixed or reverted before anything else.
- Every deploy can be undone, and someone has tried it.
