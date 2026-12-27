# grep

[Back to Shell scripting](README.md) · See also: [sed](sed.md), [awk](awk.md)

Finds lines that match a pattern. Lines starting with `#=>` show the output.

## Options

| Option | Use |
| --- | --- |
| `-i` | Ignore case |
| `-v` | Lines that do **not** match |
| `-c` | Count matching lines |
| `-n` | Show line numbers |
| `-w` | Whole words only |
| `-x` | The whole line must match |
| `-o` | Print only the matching part |
| `-E` | Extended patterns: `+ ? \| ( ) { }` without backslashes |
| `-F` | Plain text, no pattern characters |
| `-r` | Search a folder |
| `-l` / `-L` | Names of files that match / do not match |
| `-A 2` / `-B 2` / `-C 2` | 2 lines after / before / both |
| `-m 1` | Stop after 1 match |
| `-q` | Print nothing, only set the exit code |
| `-e` | Add another pattern |
| `-f FILE` | Read patterns from a file |
| `-h` / `-H` | Hide / show the file name |

## Pattern characters

| Pattern | Matches |
| --- | --- |
| `^` / `$` | Start / end of the line |
| `.` | Any one character |
| `[abc]` / `[^abc]` | One of these / none of these |
| `[0-9]` | A digit |
| `[[:space:]]` | A space or tab |
| `*` | The item before it, 0 or more times |
| `+` / `?` | 1 or more / 0 or 1 (with `-E`) |
| `{2,4}` | 2 to 4 times (with `-E`) |
| `a\|b` | a or b (with `-E`) |
| `\.` | A real dot |

## Sample file

Paste this to try the examples:

```bash
cat > app.log <<'LOG'
2026-12-27 10:00:01 INFO web-1 started
2026-12-27 10:00:05 ERROR web-1 db timeout after 30s
2026-12-27 10:01:12 WARN web-2 disk at 85%
2026-12-27 10:02:30 error web-2 payment failed order=1042
2026-12-27 10:02:31 INFO web-2 retry ok order=1042
2026-12-27 10:03:00 ERROR web-10 no route to 10.0.3.12
LOG
```

## Everyday examples

Find a word, in any case:

```bash
grep -i error app.log
#=> 2026-12-27 10:00:05 ERROR web-1 db timeout after 30s
#=> 2026-12-27 10:02:30 error web-2 payment failed order=1042
#=> 2026-12-27 10:03:00 ERROR web-10 no route to 10.0.3.12
```

Count the matches:

```bash
grep -c ERROR app.log
#=> 2
```

Show line numbers:

```bash
grep -n timeout app.log
#=> 2:2026-12-27 10:00:05 ERROR web-1 db timeout after 30s
```

Hide lines you do not want:

```bash
grep -v INFO app.log
#=> 2026-12-27 10:00:05 ERROR web-1 db timeout after 30s
#=> 2026-12-27 10:01:12 WARN web-2 disk at 85%
#=> 2026-12-27 10:02:30 error web-2 payment failed order=1042
#=> 2026-12-27 10:03:00 ERROR web-10 no route to 10.0.3.12
```

Match either word:

```bash
grep -E 'ERROR|WARN' app.log
#=> 2026-12-27 10:00:05 ERROR web-1 db timeout after 30s
#=> 2026-12-27 10:01:12 WARN web-2 disk at 85%
#=> 2026-12-27 10:03:00 ERROR web-10 no route to 10.0.3.12
```

Both words, in any order:

```bash
grep web-2 app.log | grep order
#=> 2026-12-27 10:02:30 error web-2 payment failed order=1042
#=> 2026-12-27 10:02:31 INFO web-2 retry ok order=1042
```

See what happened around a match:

```bash
grep -B 1 -A 1 WARN app.log
#=> 2026-12-27 10:00:05 ERROR web-1 db timeout after 30s
#=> 2026-12-27 10:01:12 WARN web-2 disk at 85%
#=> 2026-12-27 10:02:30 error web-2 payment failed order=1042
```

Whole words only, so `web-1` does not match `web-10`:

```bash
grep -w web-1 app.log
#=> 2026-12-27 10:00:01 INFO web-1 started
#=> 2026-12-27 10:00:05 ERROR web-1 db timeout after 30s
```

## Extract text

Print only the matching part:

```bash
grep -o 'order=[0-9]*' app.log
#=> order=1042
#=> order=1042
```

All IP addresses:

```bash
grep -oE '([0-9]{1,3}\.){3}[0-9]{1,3}' app.log
#=> 10.0.3.12
```

Count each log level:

```bash
grep -oE 'INFO|WARN|ERROR' app.log | sort | uniq -c
#=>       2 ERROR
#=>       2 INFO
#=>       1 WARN
```

## Lines by position

Lines from one minute:

```bash
grep '^2026-12-27 10:02' app.log
#=> 2026-12-27 10:02:30 error web-2 payment failed order=1042
#=> 2026-12-27 10:02:31 INFO web-2 retry ok order=1042
```

Lines that end with `%`:

```bash
grep '%$' app.log
#=> 2026-12-27 10:01:12 WARN web-2 disk at 85%
```

## Configs and folders

| Command | Use |
| --- | --- |
| `grep -vE '^[[:space:]]*(#\|$)' nginx.conf` | Settings only: no comments, no blank lines |
| `grep -rn 'DB_HOST' /etc/myapp` | Search a folder, with file and line number |
| `grep -rl 'old-host' .` | Only the names of files that contain it |
| `grep -rL 'set -euo' --include='*.sh' .` | Scripts that are missing strict mode |
| `grep -rn 'TODO' --include='*.py' --exclude-dir=.git .` | Some file types, skip a folder |
| `grep -F '10.0.3.12' app.log` | Plain text: dots are real dots |
| `zgrep ERROR app.log.2.gz` | Search a compressed log |
| `tail -f app.log \| grep --line-buffered ERROR` | Follow live, also when you pipe it further |

## In scripts

| Exit code | Meaning |
| --- | --- |
| 0 | Found |
| 1 | Not found |
| 2 | Error, for example a missing file |

```bash
if grep -q ERROR app.log; then echo "errors found"; fi
#=> errors found
```

With `set -e`, "not found" stops the script. Allow it when that is fine:

```bash
count=$(grep -c FATAL app.log || true); echo "$count"
#=> 0
```

## Common mistakes

| Mistake | Do this |
| --- | --- |
| `cat FILE \| grep x` | `grep x FILE` |
| `grep x FILE \| wc -l` | `grep -c x FILE` |
| Pattern without quotes | Always quote it: `'a b'` |
| `grep 10.0.3.12` | The dot matches any character. Use `-F` |
| `grep -v grep` after `ps` | `pgrep -af nginx` |
| Pattern starts with a dash | `grep -- '-Xmx' FILE` |
| `grep -P` on macOS | Not available there. Use `-E` |
