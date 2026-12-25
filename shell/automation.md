# Automation

[Back to Shell scripting](README.md)

## Cron

Schedules and timers are in [linux/services.md](../linux/services.md#cron). For a script that cron can run:

```bash
#!/usr/bin/env bash
set -euo pipefail
export PATH=/usr/local/bin:/usr/bin:/bin
cd "$(dirname "$0")"                     # do not rely on the current folder
```

Log the output: `>> /var/log/job.log 2>&1`. For long jobs, add a [lock](safety.md#one-copy-at-a-time).

## Many servers

```bash
while IFS= read -r host; do
  echo "== $host"
  ssh -n -o BatchMode=yes -o ConnectTimeout=5 "$host" 'openssl version' || echo "failed: $host" >&2
done < hosts.txt
```

| Option | Why |
| --- | --- |
| `-n` | Stops `ssh` from eating the rest of `hosts.txt` |
| `BatchMode=yes` | Fail instead of asking for a password |
| `ConnectTimeout=5` | A dead server does not block the loop |

Use this for quick, read-only checks. Use Ansible for changes.

## Run jobs in parallel

```bash
pids=()
for region in eu-west-1 us-east-1 ap-south-1; do
  ./warm-cache.sh "$region" &
  pids+=("$!")
done

failed=0
for pid in "${pids[@]}"; do
  wait "$pid" || failed=1                # collect each exit code
done
exit "$failed"
```

A plain `wait` loses the exit codes. Run long-lived services with systemd, not `nohup`.

## find and xargs

| Command | Use |
| --- | --- |
| `find DIR -name '*.log' -exec gzip {} +` | Many files per run: fast |
| `find DIR -name '*.log' -exec gzip {} \;` | One process per file: slow |

```bash
find DIR -name '*.log' -print0 | xargs -0 -r -P 4 -n 50 gzip      # 4 at a time
```

`-print0` with `-0` handles spaces in file names. Check the list before you give it to `rm`.

## Runbook: works locally, fails in CI

| Check | How |
| --- | --- |
| File not executable in Git | `git ls-files -s deploy.sh` shows `100644` |
| Windows line endings | `file deploy.sh` mentions CRLF |
| Tool missing or another version | `command -v aws` and `aws --version` in the job |
| Different user, folder or `PATH` | `id; pwd; echo "$PATH"` in the job |
| Script waits for input | CI has no terminal |

```bash
git update-index --chmod=+x deploy.sh    # fix the mode in Git, not in the pipeline
git commit -m "Make deploy.sh executable"
```

Then add `set -x` to the failing step. To prevent it, run the same container image locally and in CI.
