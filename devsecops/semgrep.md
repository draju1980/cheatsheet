# Semgrep

[Back to DevSecOps](README.md)

Finds insecure patterns in source code. Fast, no build needed, and you can write your own rules in YAML.

## Commands

| Command | Use |
|---|---|
| `semgrep scan --config p/default` | Good general rules |
| `semgrep scan --config p/owasp-top-ten` | OWASP Top 10 |
| `semgrep scan --config p/ci` | Few false alarms, made for blocking |
| `semgrep scan --config p/python --config rules/` | A rule pack plus your own rules |
| `semgrep scan --config p/ci --error` | Exit code 1 if anything is found |
| `semgrep scan --config p/ci --severity ERROR` | Only the worst findings |
| `semgrep scan --config p/ci --baseline-commit origin/main` | Only problems that are **new** in this branch |
| `semgrep scan --config p/ci --sarif --output semgrep.sarif` | Report for GitHub code scanning |
| `semgrep scan --validate --config rules/` | Check your own rules |
| `semgrep scan --test rules/` | Run the tests for your rules |
| `semgrep scan --metrics=off ...` | Send no usage data |

Without `--error` the exit code is 0 even when there are findings. This is the most common mistake in CI.

## In CI

```yaml
semgrep:
  runs-on: ubuntu-24.04
  permissions:
    contents: read
  steps:
    - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      with:
        fetch-depth: 0
        persist-credentials: false
    - run: pipx install semgrep==1.190.0
    - run: semgrep scan --config p/ci --error --metrics=off --baseline-commit "$BASE"
      env:
        BASE: ${{ github.event.pull_request.base.sha }}
```

## Write a rule

`rules/subprocess-shell.yaml`:

```yaml
rules:
  - id: subprocess-shell-true
    languages: [python]
    severity: ERROR
    message: >-
      shell=True runs the text through a shell. User input can add commands.
      Pass a list of arguments instead.
    patterns:
      - pattern: subprocess.$FUNC(..., shell=True, ...)
      - pattern-not: subprocess.$FUNC("...", shell=True, ...)
    metadata:
      cwe: "CWE-78"
```

`rules/subprocess-shell.py` holds the test for it:

```python
import subprocess

def run(name):
    # ruleid: subprocess-shell-true
    subprocess.run(f"ls {name}", shell=True)
    # ok: subprocess-shell-true
    subprocess.run(["ls", name])
    # ok: subprocess-shell-true
    subprocess.run("ls /tmp", shell=True)
```

| In a pattern | Matches |
|---|---|
| `$X` | Any one expression. The same name must match the same code |
| `...` | Any number of arguments or statements |
| `"..."` | Any fixed text |
| `pattern-either` | One of several patterns |
| `pattern-not` | Leaves out safe cases |
| `pattern-inside` | Only inside this block, such as a web handler |
| `mode: taint` | Follows data from a source (request) to a sink (SQL) |

Write a rule after every incident or repeated review comment. Then nobody has to remember it.

## Ignore a finding

```python
subprocess.run(cmd, shell=True)  # nosemgrep: subprocess-shell-true -- cmd comes from a fixed list, SEC-142
```

- Always name the rule. A bare `nosemgrep` hides every rule on that line.
- Put generated code and test data in `.semgrepignore`.

## Common findings and fixes

| Finding | Unsafe | Safe |
|---|---|---|
| SQL injection | `f"... WHERE id={id}"` | `execute("... WHERE id=%s", (id,))` |
| Command injection | `shell=True` with input | A list of arguments |
| Cross-site scripting | `innerHTML = input` | `textContent`, or automatic template escaping |
| Path traversal | `open(base + name)` | Resolve the path, then check that it is still inside `base` |
| Unsafe loading | `pickle.loads`, `yaml.load` | `json.loads`, `yaml.safe_load` |
| SSRF | `requests.get(user_url)` | A list of allowed hosts, block private addresses |
| Weak hash for passwords | `md5`, `sha1` | `argon2`, `bcrypt` |
| Certificate check off | `verify=False` | Add your CA instead |

## Semgrep, SonarQube or CodeQL

| | Semgrep | SonarQube | CodeQL |
|---|---|---|---|
| Speed | seconds to minutes | minutes | often the slowest |
| Own rules | easy | hard | powerful, but a language to learn |
| Also does | security only | coverage, quality, history | deep data flow |
| Free for private code | yes, the command line tool | Community Build, main branch only | needs a GitHub licence |

Most teams use one for security and SonarQube for quality.
