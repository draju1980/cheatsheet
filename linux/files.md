# Files and text

[Back to Linux](README.md)

## Where things live

| Path | Holds |
| --- | --- |
| `/etc` | Configuration |
| `/var/log` | Logs |
| `/usr/bin` | Commands |
| `/opt` | Third-party apps |
| `/tmp` | Temporary; may be cleared on reboot |
| `/proc`, `/sys` | Live kernel and process data, not on disk |
| `/dev` | Devices |
| `/boot` | Kernel and GRUB |

## Move, inspect and link

| Command | Use |
| --- | --- |
| `pwd` | Current folder |
| `cd -` | Back to the previous folder |
| `cd ..` / `cd ~` | Up one level / home |
| `ls -l` | First character is the type: `-` file, `d` dir, `l` link, `b`/`c` device, `s` socket, `p` pipe |
| `ls -lhS` | Largest files first |
| `ls -li` | Show inode numbers |
| `stat FILE` | Inode, size, owner, timestamps |
| `ln FILE HARDLINK` | Same inode; survives deleting the original; same filesystem only |
| `ln -s TARGET LINK` | Stores a path; breaks if the target goes |
| `ln -sfn /opt/app/releases/2.3 /opt/app/current` | Switch a release link, for deploy or rollback |

Use absolute paths in scripts, cron jobs and systemd units.

## View files

| Command | Use |
| --- | --- |
| `ls -lh FILE` | Check the size before opening |
| `wc -l FILE` | Count lines |
| `cat FILE` | Small files only |
| `less FILE` | Big files: `/text` searches, `q` quits |
| `head -n 3 FILE` / `tail -n 3 FILE` | First / last lines |
| `tail -f FILE` | Follow live, for example during a deploy |

## Find files

| Command | Use |
| --- | --- |
| `find /etc -name nginx.conf` | By name |
| `find / -type f -size +500M 2>/dev/null` | Files over 500 MB, errors hidden |
| `find /etc -type f -mtime -1` | Changed in the last day |
| `find /tmp -type f -mtime +7` | Preview files older than 7 days |
| `find /tmp -type f -mtime +7 -delete` | **Destructive.** Run the preview first |
| `locate FILE` | Instant, but reads a database that can be a day old |
| `sudo updatedb` | Refresh that database |

## Search text with grep

More examples: [grep](../shell/grep.md).

| Command | Use |
| --- | --- |
| `grep -i timeout app.log` | Ignore case |
| `grep -c ERROR app.log` | Count matching lines |
| `grep -n ERROR app.log` | Show line numbers |
| `grep -r DB_HOST /etc/myapp` | Search a folder |
| `grep -v INFO app.log` | Exclude lines |
| `grep -A 5 Traceback app.log` | 5 lines after (`-B` before, `-C` both) |

## Pipes and redirection

Streams: 0 = stdin, 1 = stdout, 2 = stderr.

```bash
cmd > out.log          # stdout to file, overwrites
cmd >> out.log         # append
cmd > out.log 2>&1     # stdout and stderr; the order matters
cmd 2>/dev/null        # drop errors
grep ERROR app.log | grep -i database | wc -l
```

## Edit a config safely

```bash
sudo cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf.bak
sudo vim /etc/nginx/nginx.conf      # vim +42 FILE opens at line 42
sudo nginx -t                       # test before touching the service
sudo systemctl reload nginx         # reload, not restart
```

| Vim key | Action |
| --- | --- |
| `i` / `Esc` | Insert mode / normal mode |
| `:wq` / `:q!` | Save and quit / quit without saving |
| `/text` | Search |
| `gg` / `G` | Top / bottom |
| `dd` / `u` | Delete line / undo |
| `:set nu` / `:42` | Line numbers / go to line 42 |

## Archives

| Command | Use |
| --- | --- |
| `tar czf backup.tar.gz /etc/nginx` | Create |
| `tar tzf backup.tar.gz` | List; always do this before extracting |
| `tar xzf backup.tar.gz -C /tmp/restore` | Extract into an existing folder |

## Runbook: errors in a huge log

```bash
grep -c ERROR app.log
grep ERROR app.log | cut -d' ' -f4- | sort | uniq -c | sort -rn | head   # top errors
grep -i "database timeout" app.log | cut -c1-13 | sort | uniq -c         # per hour
grep -i deploy app.log                                                   # what changed?
tail -f app.log | grep ERROR                                             # confirm the fix
```

Adjust `-f4-` and `-c1-13` to your log format. The hourly count assumes lines start with `YYYY-MM-DD HH`.
