# sed

[Back to Shell scripting](README.md) · See also: [grep](grep.md), [awk](awk.md)

Edits text line by line. Lines starting with `#=>` show the output.

By default sed prints the result and **does not change the file**. Add `-i` to change it.

## Commands and options

| Form | Use |
| --- | --- |
| `s/old/new/` | Replace the first match on each line |
| `s/old/new/g` | Replace every match |
| `s/old/new/2` | Replace only the 2nd match |
| `s/old/new/I` | Ignore case (GNU sed) |
| `d` | Delete the line |
| `p` | Print the line; use with `-n` |
| `q` | Stop here |
| `-n` | Print only what you ask for |
| `-E` | Extended patterns: `+ ? \| ( ) { }` without backslashes |
| `-e` | Add another command |
| `-i.bak` | Change the file, keep a copy as `FILE.bak` |

| Which lines | Example |
| --- | --- |
| One line | `3d` |
| A range | `2,4d` |
| The last line | `$d` |
| From line 5 to the end | `5,$d` |
| Lines that match | `/debug/d` |
| Lines that do not match | `/debug/!d` |
| From one match to another | `/BEGIN/,/END/d` |

## Sample files

Paste this to try the examples:

```bash
cat > deploy.yaml <<'YAML'
# web deployment
name: shop
image: registry.local/shop:1.4
replicas: 2

env: dev
path: /opt/shop/dev
YAML
cat > app.conf <<'CONF'
# main settings
port=8080
debug=true

host = localhost
CONF
```

## Replace

Change an image tag, whatever the old one is:

```bash
sed 's/shop:[0-9.]*/shop:1.5/' deploy.yaml | grep image
#=> image: registry.local/shop:1.5
```

Change every match on the line:

```bash
echo "dev-db dev-web" | sed 's/dev/prod/g'
#=> prod-db prod-web
```

Use another separator when the text has slashes:

```bash
sed -n 's#/opt/shop/dev#/srv/shop/prod#p' deploy.yaml
#=> path: /srv/shop/prod
```

Only on lines that match something:

```bash
sed '/^env:/s/dev/prod/' deploy.yaml | tail -n 2
#=> env: prod
#=> path: /opt/shop/dev
```

Set a value in a config file:

```bash
sed 's/^port=.*/port=9090/' app.conf | grep port
#=> port=9090
```

Use a shell variable (double quotes):

```bash
tag=2.0; sed "s/shop:.*/shop:${tag}/" deploy.yaml | grep image
#=> image: registry.local/shop:2.0
```

Keep part of the match with `( )` and `\1`:

```bash
echo "2026-12-27" | sed -E 's/([0-9]+)-([0-9]+)-([0-9]+)/\3.\2.\1/'
#=> 27.12.2026
```

Put something around the match; `&` is the matched text:

```bash
echo "port 8080" | sed 's/[0-9][0-9]*/[&]/'
#=> port [8080]
```

## Delete

Remove comments and blank lines:

```bash
sed -E '/^[[:space:]]*(#|$)/d' app.conf
#=> port=8080
#=> debug=true
#=> host = localhost
```

Remove the first line, for example a CSV header:

```bash
sed '1d' app.conf | head -n 2
#=> port=8080
#=> debug=true
```

Remove spaces at the start and end of each line:

```bash
echo "   hello   " | sed -E 's/^[[:space:]]+//; s/[[:space:]]+$//'
#=> hello
```

## Print

Lines 2 to 3:

```bash
sed -n '2,3p' deploy.yaml
#=> name: shop
#=> image: registry.local/shop:1.4
```

From one match to another:

```bash
sed -n '/^image/,/^replicas/p' deploy.yaml
#=> image: registry.local/shop:1.4
#=> replicas: 2
```

Get one value:

```bash
sed -n 's/^replicas: //p' deploy.yaml
#=> 2
```

## Several edits at once

```bash
sed -e 's/1\.4/1.5/' -e 's/replicas: 2/replicas: 5/' -e '/^#/d' -e '/^$/d' deploy.yaml
#=> name: shop
#=> image: registry.local/shop:1.5
#=> replicas: 5
#=> env: dev
#=> path: /opt/shop/dev
```

## Change the file

Look first, then change, then check:

```bash
sed 's/debug=true/debug=false/' app.conf | diff app.conf - || true
sed -i.bak 's/debug=true/debug=false/' app.conf
grep debug app.conf app.conf.bak
#=> 3c3
#=> < debug=true
#=> ---
#=> > debug=false
#=> app.conf:debug=false
#=> app.conf.bak:debug=true
```

`-i.bak` works on Linux and macOS.

| Task | Command |
| --- | --- |
| Change several files | `sed -i.bak 's/old-host/new-host/g' *.conf` |
| Change every file that contains the text (GNU) | `grep -rlZ 'old-host' DIR \| xargs -0 -r sed -i.bak 's/old-host/new-host/g'` |
| Comment out a line | `sed -i.bak 's/^debug/#&/' app.conf` |
| Add a line after a match (GNU) | `sed -i.bak '/^port=/a timeout=30' app.conf` |
| Add a line before a match (GNU) | `sed -i.bak '/^port=/i # network' app.conf` |
| Fix Windows line endings (GNU) | `sed -i.bak 's/\r$//' script.sh` |

Never run the second one on a folder that contains `.git`. Use `git grep -lz` there instead of `grep -rlZ`.

## Linux and macOS

| | Linux (GNU) | macOS (BSD) |
| --- | --- | --- |
| Change a file, no backup | `sed -i 's/a/b/' FILE` | `sed -i '' 's/a/b/' FILE` |
| Works on both | `sed -i.bak 's/a/b/' FILE` | Same |
| `\n`, `\t`, `\U` in the replacement, one-line `a` and `i` | Yes | Not reliably; `brew install gnu-sed` gives you `gsed` |

## Common mistakes

| Mistake | Do this |
| --- | --- |
| `sed 's/a/b/' FILE > FILE` | This empties the file. Use `-i.bak` |
| `-i` before testing | Run it without `-i` first |
| Only the first match changes | Add `g` |
| A variable does not expand | Use double quotes |
| The variable contains `/` or `&` | Use another separator; write `&` as `\&` |
| `1.4` also matches `1x4` | Escape the dot: `1\.4` |
| Editing YAML or JSON with nested values | Use `yq` or `jq` |
