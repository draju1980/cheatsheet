# Shell scripting

For Bash. Examples assume Bash 4 or newer on Linux; macOS ships Bash 3.2 and BSD tools, and the differences are noted.

## Files

| File | What it covers |
| --- | --- |
| [basics.md](basics.md) | Running scripts, shebang, variables, quoting, arguments, exit codes |
| [control-flow.md](control-flow.md) | Tests, if, loops, case, functions, maths, arrays |
| [text-processing.md](text-processing.md) | Redirection, pipes, jq, log analysis, heredocs |
| [grep.md](grep.md) | Find lines: options, patterns, examples with output |
| [sed.md](sed.md) | Change text: replace, delete, print, edit files, Linux and macOS differences |
| [awk.md](awk.md) | Work with columns: filter, add up, group, format, compare files |
| [safety.md](safety.md) | Strict mode, cleanup, debugging, locking, secrets, repeatable scripts |
| [automation.md](automation.md) | Cron, many servers, parallel jobs, xargs, CI failures |
| [scripts.md](scripts.md) | Ready-to-use scripts: template, disk alert, backup, health check, deploy with rollback |

## Problem to fix

| Problem | Likely cause | More |
| --- | --- | --- |
| `Permission denied` running a script | Not executable: `chmod +x FILE` | [basics](basics.md#run-a-script) |
| `^M: bad interpreter`, or `required file not found` | Windows line endings: `sed -i 's/\r$//' FILE` | [basics](basics.md#shebang) |
| `[[: not found` or a syntax error near `(` | Bash script run with `sh` | [basics](basics.md#shebang) |
| Child program cannot see a variable | Not exported | [basics](basics.md#variables) |
| Breaks on file names with spaces | Variable not quoted | [basics](basics.md#quoting) |
| `unary operator expected` | Empty, unquoted variable in `[ ]` | [control-flow](control-flow.md#tests) |
| Carries on after an error | No strict mode | [safety](safety.md#strict-mode) |
| Exits for no clear reason | `set -e` with `grep` or `((n++))` | [safety](safety.md#strict-mode) |
| Pipeline is green but the step failed | Script exits 0, or a pipe hid the error | [basics](basics.md#exit-codes) |
| Works by hand, fails in cron | Small `PATH`, other folder, no profile | [automation](automation.md#cron) |
| Works locally, fails in CI | Different user, tools or file mode | [automation](automation.md#runbook-works-locally-fails-in-ci) |
| Loop over SSH stops after one server | `ssh` without `-n` | [automation](automation.md#many-servers) |
| Two copies run at once | No lock | [safety](safety.md#one-copy-at-a-time) |

## Rules for every script

1. Start with `#!/usr/bin/env bash` and `set -euo pipefail`.
2. Quote every variable: `"$var"`.
3. Exit non-zero on failure. Printing an error is not enough.
4. Run [ShellCheck](https://www.shellcheck.net) before you commit.
5. Never put a secret in the script.
