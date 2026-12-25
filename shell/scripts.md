# Ready-to-use scripts

[Back to Shell scripting](README.md)

Copy, change the values at the top, and test on a non-production server first. These need Linux with GNU tools.

## Script template

```bash
#!/usr/bin/env bash
# template.sh - what this script does
set -euo pipefail

usage() { echo "usage: $0 ENV" >&2; exit 2; }
log()   { printf '%s [%s] %s\n' "$(date '+%F %T')" "$1" "$2" >&2; }

[[ $# -eq 1 ]] || usage
env="$1"

tmp=$(mktemp -d)
trap 'rm -rf -- "$tmp"' EXIT
trap 'log ERROR "failed on line $LINENO"' ERR

log INFO "start env=$env"
# work goes here
log INFO "done"
```

## Disk usage alert

```bash
#!/usr/bin/env bash
# disk-alert.sh [THRESHOLD] - exits 1 if any filesystem is at or above the threshold
set -euo pipefail

threshold="${1:-80}"
alert=0

while read -r use mount; do
  use="${use%\%}"
  if [[ "$use" =~ ^[0-9]+$ ]] && (( use >= threshold )); then
    echo "WARNING: $mount is at ${use}%"
    alert=1
  fi
done < <(df -P -x tmpfs -x devtmpfs -x squashfs -x overlay | awk 'NR > 1 {print $5, $6}')

if (( alert )) && [[ -n "${SLACK_WEBHOOK:-}" ]]; then
  curl -sf --max-time 10 -H 'Content-Type: application/json' \
    -d "{\"text\":\"Disk alert on $(hostname)\"}" "$SLACK_WEBHOOK" >/dev/null
fi
exit "$alert"
```

## Health check with retries

```bash
#!/usr/bin/env bash
# health-check.sh URL [TRIES] [DELAY]
set -euo pipefail

url="${1:?usage: health-check.sh URL [TRIES] [DELAY]}"
tries="${2:-10}"
delay="${3:-3}"

for (( i = 1; i <= tries; i++ )); do
  if curl -sf --max-time 5 "$url" >/dev/null; then
    echo "healthy after $i tries"
    exit 0
  fi
  if (( i < tries )); then sleep "$delay"; fi
done

echo "unhealthy after $tries tries: $url" >&2
exit 1
```

`-f` matters: without it, a 500 page counts as success.

## Restart a service if it is down

```bash
#!/usr/bin/env bash
# service-check.sh SERVICE URL
set -euo pipefail

service="${1:?usage: service-check.sh SERVICE URL}"
url="${2:?usage: service-check.sh SERVICE URL}"

healthy() {
  systemctl is-active --quiet "$service" && curl -sf --max-time 5 "$url" >/dev/null
}

if healthy; then exit 0; fi

echo "$(date '+%F %T') $service is down, restarting"
systemctl restart "$service" || true
sleep 5

if healthy; then
  echo "$(date '+%F %T') $service recovered"
else
  echo "$(date '+%F %T') $service is still down, a person must look" >&2
  exit 1
fi
```

For new services, prefer `Restart=on-failure` in the [systemd unit](../linux/services.md#service-template). Alert on every restart, or this hides a crash loop.

## Delete old logs

```bash
#!/usr/bin/env bash
# clean-logs.sh DIR [DAYS] [--delete] - lists files; deletes only with --delete
set -euo pipefail

dir="${1:?usage: clean-logs.sh DIR [DAYS] [--delete]}"
days="${2:-7}"
mode="${3:-}"

[[ -d "$dir" && "$dir" != "/" ]] || { echo "bad folder: $dir" >&2; exit 1; }

if [[ "$mode" == "--delete" ]]; then
  find "$dir" -type f -name '*.log' -mtime +"$days" -print -delete
else
  find "$dir" -type f -name '*.log' -mtime +"$days" -print
fi
```

For logs an app is still writing to, use [logrotate](../linux/services.md#logrotate).

## Database backup

```bash
#!/usr/bin/env bash
# backup-db.sh DATABASE - PostgreSQL dump to disk and S3, keeps the newest copies
set -euo pipefail

db="${1:?usage: backup-db.sh DATABASE}"
dir="${BACKUP_DIR:-/var/backups/db}"
keep="${KEEP:-7}"
bucket="${BUCKET:-}"

umask 077                                # dumps hold private data
mkdir -p "$dir"
exec 200> "$dir/.lock"
flock -n 200 || { echo "backup already running" >&2; exit 1; }

file="$dir/$db-$(date +%Y%m%d-%H%M%S).sql.gz"
trap 'rm -f -- "$file.part"' EXIT

pg_dump "$db" | gzip > "$file.part"      # pipefail catches a failed dump
gzip -t "$file.part"
mv -- "$file.part" "$file"

if [[ -n "$bucket" ]]; then
  aws s3 cp "$file" "s3://$bucket/"
fi

# names sort by date, so the newest come first
find "$dir" -maxdepth 1 -name "$db-[0-9]*.sql.gz" | sort -r | tail -n +"$((keep + 1))" |
  while IFS= read -r old; do rm -f -- "$old"; done

echo "backup ok: $file"
```

Always set `BUCKET`: a backup on the same server is not a backup. Test a restore regularly:

```bash
createdb restore_test
gunzip -c FILE.sql.gz | psql -v ON_ERROR_STOP=1 restore_test
```

## Deploy with rollback

```bash
#!/usr/bin/env bash
# deploy.sh IMAGE:TAG - replace a container, go back if it is not healthy
set -euo pipefail

new="${1:?usage: deploy.sh IMAGE:TAG}"
name="${NAME:-shop}"
port="${PORT:-8080}"
url="http://127.0.0.1:${port}/health"

start() {
  docker rm -f "$name" >/dev/null 2>&1 || true
  docker run -d --name "$name" --restart unless-stopped \
    -p "127.0.0.1:${port}:${port}" "$1" >/dev/null
}

healthy() {
  local i
  for (( i = 1; i <= 10; i++ )); do
    if curl -sf --max-time 5 "$url" >/dev/null; then return 0; fi
    sleep 3
  done
  return 1
}

old=$(docker inspect -f '{{.Config.Image}}' "$name" 2>/dev/null || true)

docker pull "$new"                       # fails here = nothing has changed yet

if start "$new" && healthy; then
  echo "deployed $new"
  exit 0
fi

echo "$new is not healthy" >&2
if [[ -n "$old" ]]; then
  echo "rolling back to $old" >&2
  start "$old"
  healthy || echo "rollback is not healthy either" >&2
fi
exit 1                                   # the pipeline must go red
```

There is a short gap while the container is replaced. Use fixed tags, never `latest`, or the rollback starts the same image. On Kubernetes, use `kubectl rollout undo deployment/NAME`.
