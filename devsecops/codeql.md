# CodeQL

[Back to DevSecOps](README.md)

Follows data through the code, over many files: from the request, through three functions, into an SQL query. It finds things that pattern tools miss, and needs more time.

Free for public repositories. Private ones need GitHub Code Security. For private code without it, use [Semgrep](semgrep.md).

## Turn it on

The easy way: Settings, Advanced Security, CodeQL, **Default setup**. It finds the languages by itself.

Own workflow, when you need special build steps or queries:

```yaml
name: codeql
on:
  pull_request:
    branches: [main]
  push:
    branches: [main]
  schedule:
    - cron: "23 4 * * 1"

permissions:
  contents: read

jobs:
  analyze:
    runs-on: ubuntu-24.04
    timeout-minutes: 60
    permissions:
      contents: read
      security-events: write
    strategy:
      fail-fast: false
      matrix:
        include:
          - {language: javascript-typescript, build-mode: none}
          - {language: actions, build-mode: none}
          - {language: go, build-mode: autobuild}
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: github/codeql-action/init@536ab0cf61cdc964bbc218ac93b5274e7c297b2c # v4.39.7
        with:
          languages: ${{ matrix.language }}
          build-mode: ${{ matrix.build-mode }}
          queries: security-extended
      - uses: github/codeql-action/autobuild@536ab0cf61cdc964bbc218ac93b5274e7c297b2c # v4.39.7
        if: matrix.build-mode == 'autobuild'
      - uses: github/codeql-action/analyze@536ab0cf61cdc964bbc218ac93b5274e7c297b2c # v4.39.7
        with:
          category: ${{ matrix.language }}
```

The language `actions` checks your workflow files too.

| Query set | Is |
|---|---|
| default | Few false alarms |
| `security-extended` | More findings, a little less sure |
| `security-and-quality` | Also code quality. Loud |

## Block a merge

In the rules for the branch: "Require code scanning results", for example `High or higher`. Only findings that are **new** in the pull request count.

## Handle a finding

| Decision | When |
|---|---|
| Fix it | Real. The page shows the whole way of the data |
| Dismiss: false positive | The data is checked in a way that CodeQL does not know |
| Dismiss: used in tests | |
| Dismiss: won't fix | Real, but accepted. Write the reason and a ticket |

```bash
gh api "repos/ACME/shop/code-scanning/alerts?state=open&severity=high" --paginate \
  --jq '.[] | [.number, .rule.id, .most_recent_instance.location.path] | @tsv'
```

## Results from other tools

Trivy, Semgrep, Checkov and others can write SARIF. Then all findings are in one place:

```yaml
- uses: github/codeql-action/upload-sarif@536ab0cf61cdc964bbc218ac93b5274e7c297b2c # v4.39.7
  if: ${{ !cancelled() }}
  with:
    sarif_file: trivy.sarif
    category: trivy
```

## Problem to fix

| Problem | Fix |
|---|---|
| `CodeQL detected code written in ... but could not process any of it` | The build did not compile anything. Use `build-mode: manual` with your own command |
| `Resource not accessible by integration` | `security-events: write` is missing |
| `Code scanning is not enabled for this repository` | A private repository without the licence |
| Very slow | Leave out generated code with `paths-ignore`, a bigger runner |
