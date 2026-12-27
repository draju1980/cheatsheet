# awk

[Back to Shell scripting](README.md) · See also: [grep](grep.md), [sed](sed.md)

Works with columns: pick them, filter on them, add them up. Lines starting with `#=>` show the output.

```text
awk 'PATTERN { ACTION }' FILE
```

For each line that matches the pattern, awk runs the action. No pattern means every line. No action means print the line.

## Building blocks

| Item | Meaning |
| --- | --- |
| `$1`, `$2` | Column 1, column 2 |
| `$0` | The whole line |
| `$NF` / `$(NF-1)` | Last column / the one before it |
| `NF` | Number of columns |
| `NR` | Line number |
| `FNR` | Line number within the current file |
| `-F,` | Columns are separated by a comma |
| `-v name=value` | Pass in a value from the shell |
| `OFS` | Separator used between printed columns |
| `BEGIN { }` / `END { }` | Run before the first line / after the last line |

| Test | True when |
| --- | --- |
| `$3 == "prod"` | Text is equal |
| `$4 > 80` | Number is bigger |
| `$7 ~ /api/` / `$7 !~ /api/` | Matches a pattern / does not |
| `a && b`, `a \|\| b`, `!a` | And, or, not |

## Sample files

Paste this to try the examples. In `access.log` the columns are IP, URL, status, bytes and seconds.

```bash
cat > access.log <<'LOG'
10.0.0.1 /api/orders 200 512 0.12
10.0.0.2 /api/orders 500 87 2.40
10.0.0.1 /login 200 1024 0.08
10.0.0.3 /api/pay 502 90 3.10
10.0.0.1 /api/orders 200 498 0.15
LOG
cat > servers.csv <<'CSV'
name,env,cpu,mem
web-1,prod,85,60
web-2,prod,40,55
db-1,prod,92,88
test-1,dev,10,20
CSV
```

## Pick columns

```bash
awk '{ print $1, $3 }' access.log
#=> 10.0.0.1 200
#=> 10.0.0.2 500
#=> 10.0.0.1 200
#=> 10.0.0.3 502
#=> 10.0.0.1 200
```

Last column:

```bash
awk '{ print $NF }' access.log
#=> 0.12
#=> 2.40
#=> 0.08
#=> 3.10
#=> 0.15
```

Another separator:

```bash
awk -F, '{ print $1 }' servers.csv
#=> name
#=> web-1
#=> web-2
#=> db-1
#=> test-1
```

Put your own text in between:

```bash
awk -F, 'NR > 1 { print $1 " uses " $3 "% cpu" }' servers.csv
#=> web-1 uses 85% cpu
#=> web-2 uses 40% cpu
#=> db-1 uses 92% cpu
#=> test-1 uses 10% cpu
```

## Filter rows

By number; this prints the whole line:

```bash
awk '$5 > 1' access.log
#=> 10.0.0.2 /api/orders 500 87 2.40
#=> 10.0.0.3 /api/pay 502 90 3.10
```

By pattern, 5xx errors only:

```bash
awk '$3 ~ /^5/ { print $2, $3 }' access.log
#=> /api/orders 500
#=> /api/pay 502
```

Several conditions; `NR > 1` skips the header:

```bash
awk -F, 'NR > 1 && $2 == "prod" && $3 > 80 { print $1, $3 }' servers.csv
#=> web-1 85
#=> db-1 92
```

Use a shell variable:

```bash
limit=80; awk -F, -v max="$limit" 'NR > 1 && $3 > max { print $1 }' servers.csv
#=> web-1
#=> db-1
```

A range of lines:

```bash
awk 'NR >= 2 && NR <= 3' access.log
#=> 10.0.0.2 /api/orders 500 87 2.40
#=> 10.0.0.1 /login 200 1024 0.08
```

## Count and add up

Total of a column:

```bash
awk '{ sum += $4 } END { print sum }' access.log
#=> 2211
```

Average:

```bash
awk '{ sum += $5 } END { if (NR) printf "%.2f\n", sum / NR }' access.log
#=> 1.17
```

Highest value, and the line it came from:

```bash
awk '$5 > max { max = $5; line = $0 } END { print line }' access.log
#=> 10.0.0.3 /api/pay 502 90 3.10
```

Count matching lines:

```bash
awk '$3 >= 500 { n++ } END { print n + 0 }' access.log
#=> 2
```

Percentage of errors:

```bash
awk '$3 >= 500 { n++ } END { if (NR) printf "%.1f%%\n", n * 100 / NR }' access.log
#=> 40.0%
```

## Group by

Like `GROUP BY` in SQL. Requests per IP:

```bash
awk '{ count[$1]++ } END { for (ip in count) print count[ip], ip }' access.log | sort -rn
#=> 3 10.0.0.1
#=> 1 10.0.0.3
#=> 1 10.0.0.2
```

Bytes per URL:

```bash
awk '{ sum[$2] += $4 } END { for (u in sum) print sum[u], u }' access.log | sort -rn
#=> 1097 /api/orders
#=> 1024 /login
#=> 90 /api/pay
```

Average response time per URL:

```bash
awk '{ t[$2] += $5; n[$2]++ } END { for (u in t) printf "%.2f %s\n", t[u] / n[u], u }' access.log | sort -rn
#=> 3.10 /api/pay
#=> 0.89 /api/orders
#=> 0.08 /login
```

The order of `for (x in array)` is not fixed, so always add `sort`.

## Remove duplicates

Keep the first line for each IP, without sorting:

```bash
awk '!seen[$1]++ { print $1 }' access.log
#=> 10.0.0.1
#=> 10.0.0.2
#=> 10.0.0.3
```

## Format and change

Line up columns:

```bash
awk -F, '{ printf "%-8s %-5s %4s\n", $1, $2, $3 }' servers.csv
#=> name     env    cpu
#=> web-1    prod    85
#=> web-2    prod    40
#=> db-1     prod    92
#=> test-1   dev     10
```

Change a column and keep the commas:

```bash
awk -F, -v OFS=, '$2 == "dev" { $2 = "test" } { print }' servers.csv
#=> name,env,cpu,mem
#=> web-1,prod,85,60
#=> web-2,prod,40,55
#=> db-1,prod,92,88
#=> test-1,test,10,20
```

Add a header and a total:

```bash
awk 'BEGIN { print "URL BYTES" } { print $2, $4; s += $4 } END { print "TOTAL", s }' access.log
#=> URL BYTES
#=> /api/orders 512
#=> /api/orders 87
#=> /login 1024
#=> /api/pay 90
#=> /api/orders 498
#=> TOTAL 2211
```

## Compare two files

Lines of `all.txt` that are missing from `done.txt`:

```bash
printf 'web-1\nweb-2\nweb-3\n' > all.txt; printf 'web-2\n' > done.txt
awk 'NR == FNR { done[$1]; next } !($1 in done)' done.txt all.txt
#=> web-1
#=> web-3
```

The first file must not be empty.

## Useful on servers

| Command | Use |
| --- | --- |
| `df -P \| awk 'NR > 1 && $5 + 0 > 80 { print $6, $5 }'` | Filesystems above 80% |
| `ps aux \| awk 'NR > 1 { m[$1] += $6 } END { for (u in m) printf "%.0f MB %s\n", m[u] / 1024, u }' \| sort -rn` | Memory per user |
| `ss -tan \| awk 'NR > 1 { s[$1]++ } END { for (x in s) print s[x], x }' \| sort -rn` | Connections by state |
| `awk -F: '$3 >= 1000 { print $1 }' /etc/passwd` | Accounts with UID 1000 and up |
| `kubectl get pods -A --no-headers \| awk '$4 != "Running" && $4 != "Completed" { print $1, $2, $4 }'` | Pods with a problem |

For real Nginx logs, where the columns are different, see [access log analysis](text-processing.md#access-log-analysis).

## Common mistakes

| Mistake | Do this |
| --- | --- |
| Double quotes around the program | Use single quotes, or the shell replaces `$1` |
| `'$1 == prod'` | Text needs quotes: `$1 == "prod"` |
| `=` in a test | `=` sets a value. Compare with `==` |
| Shell variable inside the program | Pass it with `-v` |
| An empty total prints nothing | `print sum + 0` |
| CSV with commas inside quotes | awk splits them. Use `csvkit` or Python |
| `gensub`, `strftime`, `asort` on macOS | Only in GNU awk: `brew install gawk` |
