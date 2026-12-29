# Team workflow and CI/CD

[Back to Git](README.md)

## Branching strategies

| Strategy | How it works | Fits |
| --- | --- | --- |
| GitHub flow | Short branches from an always-deployable `main`, merged by pull request | Most web apps |
| Trunk-based | Small merges to `main` at least daily, unfinished work behind feature flags | Strong CI, many deploys |
| Git flow | Long-lived `main` and `develop`, plus feature, release and hotfix branches | Planned, versioned releases |

## Pull request merge buttons

| Button | Result on `main` | Good for |
| --- | --- | --- |
| Create a merge commit | All commits plus a merge commit | Full history |
| Squash and merge | One commit per pull request | Clean history, easy revert |
| Rebase and merge | Each commit replayed with a new hash | Straight line, every commit kept |

Keep pull requests small. A green pipeline does not replace reading the change.

## Protect main

- Require a pull request with at least one approval
- Require status checks: build, tests, security scan
- Require conversations to be resolved
- Block force pushes and deletion
- Add code owners as reviewers
- Apply the rules to admins too

## From push to deploy

A complete pipeline with security checks is in [cicd/github-actions.md](../cicd/github-actions.md#complete-secure-pipeline).

| Event | Typical pipeline |
| --- | --- |
| Pull request | Build, test, scan |
| Merge to `main` | Same, then deploy to dev |
| Version tag | Promote to staging, then production after approval |

Build the image once and promote the same image through every environment. The pipeline runs the pushed commit, so uncommitted changes are never included.

```yaml
# .github/workflows/ci.yml
on:
  pull_request:
    branches: [main]
  push:
    branches: [main]
    tags: ["v*"]
```

## GitOps

Git holds the desired state. A controller such as Argo CD or Flux pulls it and keeps the cluster matching.

| Task | How |
| --- | --- |
| Deploy | Pull request that changes the image tag in the config repo |
| Roll back | `git revert` that commit |
| Manual `kubectl edit` | Shows as drift; undone when self-heal is enabled |

Never store plain-text secrets in the config repo. Use Sealed Secrets or External Secrets.

## Runbook: green on the pull request, red on main

Usually another change merged in between, and the two clash even without a Git conflict.

1. Revert quickly so `main` is green again.
2. Reproduce it: `git fetch origin`, then `git merge origin/main` on the branch and run the tests.
3. Prevent it: require branches to be up to date, or use a merge queue.

Other causes: flaky tests, or steps and secrets that only run on `main`.
