# Safe scripts

[Back to Shell scripting](README.md)

## Strict mode

```bash
set -euo pipefail
```

| Option | Effect |
| --- | --- |
| `-e` | Stop when a command fails |
| `-u` | Stop when a variable is not set |
| `-o pipefail` | A pipe fails if any part of it fails |

It has gaps and side effects:

| Case | What happens | Do this |
| --- | --- | --- |
| `grep` finds nothing | Script stops | `grep x FILE \|\| true` |
| `((n++))` when `n` is 0 | Script stops | `n=$((n + 1))` |
| `local v=$(cmd)` | Failure is hidden | `local v`, then `v=$(cmd)` |
| Command inside `if`, `&&` or `!` | Does not stop the script | Check the result yourself |
| `cmd \| head` with `pipefail` | Can fail with code 141 | Add `\|\| true` |

Test old scripts before adding strict mode to them.

## Clean up with trap

```bash
tmp=$(mktemp -d)
cleanup() { rm -rf -- "$tmp"; }
trap cleanup EXIT                                    # success, failure or Ctrl+C
trap 'echo "failed on line $LINENO" >&2' ERR
```

`kill -9` cannot be trapped.

## Debug

| Command | Use |
| --- | --- |
| `bash -n script.sh` | Check syntax without running |
| `shellcheck script.sh` | Find quoting and logic bugs |
| `bash -x script.sh` | Print each command with its real values |
| `set -x` / `set +x` | Trace one part of a script |
| `PS4='+ ${BASH_SOURCE}:${LINENO}: ' bash -x script.sh` | Trace with line numbers |

Turn tracing off around secrets: `-x` prints them.

## Log

```bash
log() { printf '%s [%s] %s\n' "$(date '+%F %T')" "$1" "$2" >&2; }

log INFO "backup started"
log ERROR "dump failed"
```

## One copy at a time

```bash
exec 200> /tmp/sync.lock
flock -n 200 || { echo "already running" >&2; exit 1; }
```

Or wrap the command in cron:

```text
*/5 * * * * flock -n /tmp/sync.lock /opt/scripts/sync.sh >> /var/log/sync.log 2>&1
```

The kernel releases the lock even after a crash. Do not build locks with `touch`: they stay behind. macOS has no `flock` by default.

## Safe to run twice

| Instead of | Use |
| --- | --- |
| `mkdir DIR` | `mkdir -p DIR` |
| `ln -s A B` | `ln -sfn A B` |
| `rm FILE` | `rm -f FILE` |
| `useradd deploy` | `id deploy >/dev/null 2>&1 \|\| useradd deploy` |

Add a line to a file only once:

```bash
line="vm.swappiness=10"
grep -qxF "$line" "$file" || echo "$line" >> "$file"
```

## Secrets

- Never put them in the script or in Git. Read them at run time from a secrets manager or CI secrets.
- Do not pass them as arguments: other users can see them in `ps`.
- Keep secret files at mode 600.

```bash
DB_PASS=$(aws secretsmanager get-secret-value --secret-id prod/db --query SecretString --output text)
export DB_PASS
```

To catch leaks before they are committed, see [Gitleaks setup](../git/security.md#gitleaks-setup).

## Bash or Python

| Use Bash for | Use Python for |
| --- | --- |
| Running other commands | APIs, JSON, real data structures |
| Up to about 100 lines | Longer or long-lived code |
| No dependencies wanted | Code that needs unit tests |
