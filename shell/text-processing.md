# Text processing

[Back to Shell scripting](README.md)

## Redirection

Streams: 0 = stdin, 1 = stdout, 2 = stderr.

| Form | Effect |
| --- | --- |
| `cmd > FILE` | Write stdout, replacing the file |
| `cmd >> FILE` | Append stdout |
| `cmd 2> FILE` | Write errors only |
| `cmd > FILE 2>&1` | Write both; the order matters |
| `cmd > /dev/null 2>&1` | Discard both |
| `echo "error" >&2` | Print to stderr |

```bash
./deploy.sh 2>&1 | tee -a deploy.log                 # screen and file
echo "nameserver 10.0.0.2" | sudo tee FILE           # "sudo echo > FILE" does not work
```

## Join commands

| Form | Runs the second command |
| --- | --- |
| `a ; b` | Always |
| `a && b` | Only if `a` succeeded |
| `a \|\| b` | Only if `a` failed |
| `a \| b` | Together, with the output of `a` as input to `b` |

```bash
docker build -t shop:1.5 . && docker push shop:1.5   # never use ; here
cd "$dir" || exit 1
```

`a && b || c` is not if/else: `c` also runs when `b` fails.

## grep, sed or awk

| You want to | Use | Example |
| --- | --- | --- |
| Find lines | [grep](grep.md) | `grep -i error app.log` |
| Change text | [sed](sed.md) | `sed 's/old/new/g' FILE` |
| Work with columns or totals | [awk](awk.md) | `awk '{ print $1 }' access.log` |
| Read or change JSON | [jq](#jq) | `jq -r '.version' package.json` |

## jq

```bash
jq -r '.version' package.json
kubectl get pods -o json | jq -r '.items[] | select(.status.phase != "Running") | .metadata.name'
```

## Access log analysis

For the default Nginx format: `$1` is the IP, `$4` the time, `$7` the URL, `$9` the status. Check your format first with `head -n 1 access.log`.

```bash
# top 10 IPs
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head

# URLs with the most 5xx errors
awk '$9 ~ /^5/ {print $7}' access.log | sort | uniq -c | sort -rn | head

# 5xx errors per minute: shows when it started
awk '$9 ~ /^5/ {print substr($4, 2, 17)}' access.log | sort | uniq -c

# only the last hour (GNU date, log in local time)
awk -v h="$(date -d '1 hour ago' +%d/%b/%Y:%H:%M)" \
  'substr($4, 2, 17) == h {on = 1} on && $9 ~ /^5/ {n++} END {print n + 0}' access.log
```

- Sort before `uniq -c`: it only merges lines that are next to each other.
- The last-hour version needs at least one request logged in that exact minute.
- Do not use `grep 500`: it also matches sizes and URLs.

## Heredocs

```bash
cat > site.conf <<EOF
server_name ${domain};
EOF

cat > run.sh <<'EOF'
echo "$HOME"
EOF

read -r user host <<< "root web1"
```

- `<<EOF` expands variables. `<<'EOF'` keeps the text exactly as written.
- The closing word must be alone on its line, with no spaces before it.
- To write a root-owned file: `sudo tee /etc/app.conf > /dev/null <<EOF`.

## Command output as a file

```bash
diff <(ssh web1 'dpkg -l') <(ssh web2 'dpkg -l')     # compare two servers

count=0
while IFS= read -r f; do
  count=$((count + 1))
done < <(find . -name '*.log')
echo "$count"
```

`find | while` runs the loop in a subshell, so `count` would be lost. `< <(...)` keeps it. This is Bash only.
