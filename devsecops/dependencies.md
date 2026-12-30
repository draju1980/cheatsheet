# Dependency updates: Renovate, Dependabot, OSV-Scanner

[Back to DevSecOps](README.md)

Two dangers pull in different directions:

| Danger | Answer |
|---|---|
| Old packages with known holes | Update often |
| **New** packages that were taken over by an attacker | Wait a few days |

So: update by itself, every week, but only to releases that are some days old. Security fixes go at once.

## Which tool

| | Dependabot | Renovate |
|---|---|---|
| Works on | GitHub | GitHub, GitLab, Azure DevOps, Bitbucket |
| Setup | A few lines | More options |
| Finds | Usual package files | Also Helm, Terraform, Dockerfile digests, versions in any text |
| Groups, automatic merge | Simple | Very flexible |

Dependabot setup: [supply-chain.md](supply-chain.md#pin-actions-by-commit-sha).

## Renovate

`renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "config:recommended",
    "helpers:pinGitHubActionDigests",
    "docker:pinDigests",
    ":dependencyDashboard"
  ],
  "schedule": ["before 6am on monday"],
  "minimumReleaseAge": "7 days",
  "internalChecksFilter": "strict",
  "lockFileMaintenance": { "enabled": true },
  "vulnerabilityAlerts": {
    "enabled": true,
    "minimumReleaseAge": null,
    "schedule": ["at any time"],
    "labels": ["security"]
  },
  "packageRules": [
    {
      "matchUpdateTypes": ["patch", "minor"],
      "matchDepTypes": ["devDependencies"],
      "groupName": "dev tools",
      "automerge": true
    },
    {
      "matchUpdateTypes": ["major"],
      "dependencyDashboardApproval": true
    }
  ]
}
```

```bash
npx --yes --package renovate -- renovate-config-validator
```

| Setting | Does |
|---|---|
| `minimumReleaseAge` | Waits |
| `internalChecksFilter: strict` | Opens no pull request before the time is over |
| `pinDigests` | Fixes images and actions to a hash, and keeps them up to date |
| `automerge` | Only when all tests pass. **Your tests must be good** |

## The package manager can wait too

| Tool | Setting | Unit |
|---|---|---|
| npm | `min-release-age` | days |
| [pnpm](../build-tools/pnpm.md) | `minimumReleaseAge` | minutes |
| [Yarn](../build-tools/yarn.md) | `npmMinimalAgeGate` | minutes |
| [Bun](../build-tools/bun.md) | `minimumReleaseAge` | seconds |
| uv | `exclude-newer` | a date, or a time such as `7 days` |

## OSV-Scanner

Finds known holes from lock files, with the open OSV database. A good second opinion next to Trivy.

```bash
osv-scanner scan source -r .                               # all lock files below this folder
osv-scanner scan source -L package-lock.json
osv-scanner scan image shop-api:1.4.2
osv-scanner scan source -r . --format sarif --output-file osv.sarif
osv-scanner fix -L package-lock.json -M package.json       # suggests the smallest update
```

Exit code 1 means that something was found. `osv-scanner.toml`:

```toml
[[IgnoredVulns]]
id = "GHSA-35jh-r3h4-6jhm"
ignoreUntil = 2027-03-31T00:00:00Z
reason = "Template function is never called. SEC-180, owner: web team"
```

After `ignoreUntil` it is reported again.

## Before you add a package

| Look at | Bad sign |
|---|---|
| The exact name | One letter different from a known one |
| Age and downloads | Made last week |
| Who maintains it | One person, silent for years, or a new owner |
| What it brings along | 80 packages for one small function |
| Install scripts | It has some, and nobody knows why |
| Repository | None, or it does not match the package |

```bash
npm view NAME time.created maintainers repository.url scripts
scorecard --repo=github.com/OWNER/REPO         # OpenSSF Scorecard: how well is the project run?
```

AI assistants sometimes invent package names, and attackers register them. Check that a suggested package is real and is the one you mean.

## Runbook: a package was taken over

1. **Do we have it?** Search lock files and [SBOMs](sbom.md#find-a-package-in-all-your-sboms) for the exact bad versions, also in other branches.
2. Pin the last good version: `overrides`, `resolutions` or a constraint. Block the bad version in [Nexus](../cicd/nexus.md).
3. Delete `node_modules` and the caches in CI. A bad version can sit there.
4. Was it **installed** anywhere, on a laptop or in CI? Then its code has run. Change every secret that machine could read.
5. Go on with the [pipeline runbook](supply-chain.md#runbook-a-tool-in-the-pipeline-was-compromised).
