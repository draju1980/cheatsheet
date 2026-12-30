# Workflow scanners: actionlint, zizmor

[Back to DevSecOps](README.md)

Your workflow files are programs with access to all secrets. Test them like code.

| Tool | Finds |
|---|---|
| **actionlint** | Mistakes: wrong keys, wrong expressions, shell errors (with shellcheck) |
| **zizmor** | Security: script injection, tags instead of SHAs, too many rights, leaked tokens |
| Checkov, framework `github_actions` | Some of the same |
| CodeQL, language `actions` | Data that flows from a pull request into a script |

## actionlint

```bash
actionlint                                  # all files in .github/workflows
actionlint -format '{{json .}}' | jq
```

## zizmor

```bash
pipx install zizmor
zizmor .github/workflows                    # asks GitHub too, if GH_TOKEN is set
zizmor --offline .github/workflows
zizmor --min-severity medium .
zizmor --persona pedantic .                 # everything it knows
zizmor --fix=safe .                         # repairs what it can
zizmor --format sarif . > zizmor.sarif
```

| Finding | Fix |
|---|---|
| `template-injection` | Pass it through `env:`. [Example](supply-chain.md#script-injection) |
| `unpinned-uses` | Commit SHA |
| `excessive-permissions` | `permissions: contents: read` at the top |
| `artipacked` | `persist-credentials: false` on checkout |
| `dangerous-triggers` | No `pull_request_target`, or no code from the pull request |
| `cache-poisoning` | No cache in release workflows |
| `secrets-inherit` | Name each secret |
| `github-env` | Text from outside is written to `GITHUB_ENV` |

Accept one, with a reason:

```yaml
- uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # zizmor: ignore[artipacked] we push a tag below
```

## In CI

```yaml
name: workflows
on:
  pull_request:
    paths: [".github/**"]
permissions:
  contents: read
jobs:
  lint:
    runs-on: ubuntu-24.04
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - run: docker run --rm -v "$PWD:/repo" -w /repo rhysd/actionlint:1.7.12 -color
      - run: pipx run zizmor==1.34.0 --offline .github/workflows
```

Add `.github/` to `CODEOWNERS`, so that a change to the checks needs a review.

## Before the push

`.pre-commit-config.yaml`:

```yaml
repos:
  - repo: https://github.com/rhysd/actionlint
    rev: v1.7.12
    hooks:
      - id: actionlint
  - repo: https://github.com/zizmorcore/zizmor-pre-commit
    rev: v1.34.0
    hooks:
      - id: zizmor
```

## Other systems

| System | Tool |
|---|---|
| GitLab CI | `glab ci lint`, Checkov `gitlab_ci` |
| Azure Pipelines | Checkov `azure_pipelines` |
| Jenkins | [Validate the Jenkinsfile](../cicd/jenkins.md#operate) |
| Several | `poutine`, by BoostSecurity |

## What runs in CI? Harden-Runner

Step Security's Harden-Runner watches network calls of a job. First in `audit` mode, then allow only the addresses you know. This stops a bad package from sending your secrets away. A proxy or firewall does the same for your own runners.
