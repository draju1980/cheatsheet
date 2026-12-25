# Control flow

[Back to Shell scripting](README.md)

## Tests

Use `[[ ]]` in Bash. Use `[ ]` only for scripts that must run in plain `sh`, and quote every variable in it. Keep the spaces inside the brackets.

| Test | True when |
| --- | --- |
| `-e PATH` | It exists |
| `-f FILE` / `-d DIR` | It is a regular file / a directory |
| `-s FILE` | It exists and is not empty |
| `-r` / `-w` / `-x` | It is readable / writable / executable |
| `-z "$v"` / `-n "$v"` | The string is empty / not empty |
| `"$a" == "$b"` | Strings match |
| `"$a" == release/*` | Matches a pattern (`[[ ]]` only) |
| `"$a" =~ ^v[0-9]+` | Matches a regular expression (`[[ ]]` only) |
| `"$n" -eq 5` | Numbers: `-eq -ne -lt -le -gt -ge` |

Inside `[[ ]]`, `>` compares text, so `[[ 10 > 9 ]]` is false. Use `-gt` for numbers.

Checks before a deployment:

```bash
[[ -f config/app.yml ]] || { echo "missing config" >&2; exit 1; }
[[ -n "${TAG:-}" ]]     || { echo "TAG is required" >&2; exit 1; }
```

## Loops

```bash
for host in web1 web2 web3; do
  echo "restarting $host"
done

for i in {1..5}; do echo "$i"; done

for file in /var/log/myapp/*.log; do
  [[ -e "$file" ]] || continue           # no match: skip
  gzip -- "$file"
done

while IFS= read -r line; do              # read a file line by line
  echo "$line"
done < hosts.txt

tries=0
until curl -sf --max-time 5 http://localhost:8080/health >/dev/null; do
  (( ++tries >= 10 )) && { echo "gave up" >&2; exit 1; }
  sleep 3
done
```

- `break` leaves the loop, `continue` skips to the next round.
- `for line in $(cat FILE)` splits on spaces, not lines. Use `while read`.
- Give every waiting loop a limit.

## Case

```bash
case "${1:-}" in
  start)        echo "starting" ;;
  stop|down)    echo "stopping" ;;
  *)            echo "usage: $0 start|stop" >&2; exit 1 ;;
esac
```

## Functions

```bash
get_version() {
  local file="$1"
  cat "$file"                            # "return" data by printing it
}

is_up() {
  curl -sf --max-time 5 "$1" >/dev/null  # the exit code is the answer
}

version=$(get_version VERSION)
if is_up http://localhost:8080/health; then echo "healthy"; fi
```

- `return` sets an exit code from 0 to 255. It cannot return text.
- Variables are global unless you use `local`.
- Print log messages to stderr, or they end up in the captured value.
- `local v=$(cmd)` hides a failure of `cmd`. Write `local v`, then `v=$(cmd)`.

## Maths

```bash
total=$(( 5 * 3 ))
(( count += 1 ))
(( count > 5 )) && echo "too many"
awk -v e=40 -v t=300 'BEGIN { printf "%.2f\n", e * 100 / t }'    # 13.33
```

Bash works in whole numbers only: `$(( 40 * 100 / 300 ))` is 13. Use `awk` or `bc` for decimals.

## Arrays

```bash
regions=(eu-west-1 us-east-1)
regions+=(ap-south-1)
echo "${regions[0]}"                     # first item
echo "${#regions[@]}"                    # count
for r in "${regions[@]}"; do echo "$r"; done

declare -A replicas=([dev]=1 [prod]=5)   # key to value, Bash 4+
echo "${replicas[prod]}"
for env in "${!replicas[@]}"; do echo "$env"; done

mapfile -t hosts < hosts.txt             # file lines into an array, Bash 4+
```

The Bash that ships with macOS (3.2) has no `declare -A` or `mapfile`.

## Flags with getopts

```bash
usage() { echo "usage: $0 -e ENV -v VERSION [-d]" >&2; }

dry_run=false
while getopts ":e:v:dh" opt; do
  case "$opt" in
    e) env="$OPTARG" ;;
    v) version="$OPTARG" ;;
    d) dry_run=true ;;
    h) usage; exit 0 ;;
    *) usage; exit 2 ;;
  esac
done
shift $((OPTIND - 1))                    # $1 is now the first non-flag argument
```

A colon after a letter means it takes a value. `getopts` handles short flags only, not `--env`.
