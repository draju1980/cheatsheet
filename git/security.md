# Secrets, hooks and history cleanup

[Back to Git](README.md)

Where secrets belong and how to rotate a leaked key: [devsecops/secrets.md](../devsecops/secrets.md).

## Runbook: secret committed and pushed

The order matters. Treat the secret as compromised, even in a private repo.

1. **Revoke and rotate it now**, wherever it lives.
2. Remove it from the code. Load it from a secrets manager or CI secrets instead.
3. Check access logs for misuse, and tell the security team.
4. If needed, [remove it from history](#runbook-remove-a-file-from-all-history).

Deleting the file in a new commit is not enough: the secret is still in the old commits.

## Prevent it

| Tool | Where it runs |
| --- | --- |
| `.gitignore` for `.env` and key files | Your laptop |
| [Gitleaks](#gitleaks-setup) pre-commit hook | Your laptop |
| [Gitleaks in CI](#5-run-it-in-ci) | The pipeline; cannot be skipped with `--no-verify` |
| GitHub secret scanning and push protection | The server |

## Hooks

Hooks are scripts Git runs at set moments. A non-zero exit stops the action.

| Hook | Runs | Use for |
| --- | --- | --- |
| `pre-commit` | Before a commit is created | Formatting, linting, secret scan |
| `commit-msg` | On the message | Message format |
| `pre-push` | Before a push | Quick tests |
| `pre-receive` | On the Git server | Reject for everyone |

Files in `.git/hooks` are not shared through the repo. The [pre-commit](https://pre-commit.com) framework solves this: the config file is committed, and each person runs `pre-commit install` once per clone.

| Command | Use |
| --- | --- |
| `pre-commit install` | Turn the hooks on in this clone |
| `pre-commit run --all-files` | Run every hook now |
| `pre-commit autoupdate` | Move hooks to their latest versions |
| `SKIP=gitleaks git commit` | Skip one hook |
| `git commit --no-verify` | Skip all hooks |

Because anyone can skip local hooks, run the same checks in CI.

## Gitleaks setup

[Gitleaks](https://gitleaks.io/index.html) scans commits and files for passwords, API keys and tokens.

### 1. Install

```bash
brew install gitleaks pre-commit     # macOS
gitleaks version
```

On Linux, download Gitleaks from its [releases page](https://github.com/gitleaks/gitleaks/releases) and install pre-commit with `pipx install pre-commit`.

### 2. Add the hook

Create `.pre-commit-config.yaml` in the root of the repo:

```yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.30.1
    hooks:
      - id: gitleaks
```

```bash
pre-commit install                   # everyone runs this once per clone
git add .pre-commit-config.yaml
git commit -m "Add Gitleaks pre-commit hook"
```

The first commit takes longer while pre-commit builds Gitleaks.

To use the copy you installed instead, the `gitleaks-system` hook needs `pass_filenames: false`. Without it, v8.30.1 **passes every commit, secrets included**:

```yaml
      - id: gitleaks-system
        pass_filenames: false
```

### 3. Check that it blocks

Use a made-up token, never a real one:

```bash
echo "token = \"ghp_$(openssl rand -hex 18)\"" > leak-test.txt
git add leak-test.txt
git commit -m "test"                 # must fail with "leaks found: 1"
git restore --staged leak-test.txt && rm leak-test.txt
```

### 4. Scan what is already there

The hook checks **staged changes only**. `pre-commit run --all-files` passes even if a secret is already committed, so scan the history once:

| Command | Use |
| --- | --- |
| `gitleaks git -v --redact` | Scan the full history of this repo |
| `gitleaks git --staged -v --redact` | Scan staged changes, as the hook does |
| `gitleaks dir . -v --redact` | Scan files on disk, including untracked ones |
| `gitleaks git --redact --report-path report.json` | Save a report |

`--redact` hides the secret in the output. If a finding is real, [rotate it first](#runbook-secret-committed-and-pushed).

### 5. Run it in CI

```yaml
# .github/workflows/gitleaks.yml
name: gitleaks
on: [push, pull_request]
permissions:
  contents: read
jobs:
  scan:
    runs-on: ubuntu-latest
    env:
      VERSION: 8.30.1
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0             # full history, not just the last commit
      - name: Install Gitleaks
        run: |
          curl -sSfL "https://github.com/gitleaks/gitleaks/releases/download/v${VERSION}/gitleaks_${VERSION}_linux_x64.tar.gz" | tar xz -C /tmp gitleaks
      - name: Scan
        run: /tmp/gitleaks git -v --redact
```

Then make it a required check in [branch protection](workflow.md#protect-main). The official [Gitleaks Action](https://github.com/gitleaks/gitleaks-action) also works, but repos owned by a GitHub organization need a free licence key.

### 6. Handle false positives

| Method | Use for |
| --- | --- |
| Add the comment `gitleaks:allow` to the line | One known test value |
| Add the finding's `Fingerprint` to `.gitleaksignore` | One old finding in history |
| `gitleaks git --baseline-path baseline.json` | Report only findings that are not in the baseline |

Create the baseline with `gitleaks git --report-path baseline.json`. Do not add `--redact`, or old findings will not match. The file then contains the secrets in plain text, so **never commit it**.

Gitleaks is feature complete and now gets security patches only. Its author has moved to [Betterleaks](https://github.com/betterleaks/betterleaks), so consider that for new long-term setups.

## Runbook: remove a file from all history

**Destructive.** This rewrites every later commit hash. Agree a time with the team, freeze merges, and keep a backup clone. Needs [git-filter-repo](https://github.com/newren/git-filter-repo).

```bash
git clone --mirror URL repo-clean.git
cd repo-clean.git
git filter-repo --invert-paths --path secrets.env
git log --all --oneline -- secrets.env      # must print nothing
git push --force --all URL
git push --force --tags URL
```

Afterwards:

- Everyone deletes their clone and clones again. An old clone can push the file back.
- Ask GitHub support to clear cached views. Forks keep their own copy.
