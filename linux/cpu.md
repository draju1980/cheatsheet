# CPU and processes

[Back to Linux](README.md)

## Check CPU and load

| Command | Use |
| --- | --- |
| `top` | Live view |
| `top -bn1` | One snapshot, for scripts |
| `uptime` | Load average over 1, 5 and 15 minutes |
| `nproc` | Core count |

Divide load by cores: below 0.7 is comfortable, above 1 means work is queuing. On Linux, load also counts processes waiting for disk.

| `top` item | Meaning |
| --- | --- |
| `us` / `sy` / `id` / `wa` | App / kernel / idle / waiting on disk |
| `P` / `M` | Sort by CPU / memory |
| `1` / `c` | Per-core view / full command line |
| `k` / `q` | Kill by PID / quit |

## Inspect processes

| Command | Use |
| --- | --- |
| `ps aux --sort=-%cpu` | Biggest CPU users first; 100% = one core |
| `ps -eo pid,ppid,user,ni,stat,etime,%cpu,cmd --sort=-%cpu` | Adds parent, niceness, state and run time |
| `ps -fp PID` | One process in detail |
| `pstree -p` | Process family tree |
| `strace -p PID` | What a running process is doing now |

| State | Meaning |
| --- | --- |
| `R` | Running or ready |
| `S` | Sleeping; normal |
| `D` | Stuck on disk or network storage; cannot be killed |
| `Z` | Zombie; restart or fix its **parent** |
| `T` | Stopped, for example by Ctrl+Z |

```bash
ps -eo stat= | cut -c1 | sort | uniq -c            # count processes by state
ps -eo pid,ppid,stat,cmd | awk '$3 ~ /^[DZ]/'      # list D and Z processes
```

## Signals

| Command | Use |
| --- | --- |
| `kill PID` | SIGTERM (15): clean stop; always try first |
| `kill -9 PID` | SIGKILL: no cleanup; last resort after about 30 s |
| `kill -HUP PID` | SIGHUP (1): many daemons reload config |
| `pkill -u USER` | End all of a user's processes |

## Background jobs

| Command | Use |
| --- | --- |
| `CMD &` | Start in the background |
| Ctrl+Z, then `bg` / `fg` | Pause, resume in background / foreground |
| `jobs` | List this shell's jobs |
| `nohup ./migrate.sh > migrate.log 2>&1 &` | Survives logout |
| `tmux new -s work` / `tmux attach -t work` | Session you can return to |

Anything permanent belongs in a [systemd service](services.md#service-template).

## Priority

Niceness runs from -20 (highest) to 19 (lowest). It affects CPU only; use `ionice` for disk.

| Command | Use |
| --- | --- |
| `nice -n 19 CMD` | Start at lowest CPU priority |
| `sudo renice -n 10 -p PID` | Change a running process |
| `ionice -c3 CMD` | Use the disk only when it is idle |
| `sudo ionice -c3 -p PID` | Same, for a running process |

## Runbook: CPU at 100%

```bash
top -bn1 | head -15
ps -eo pid,user,etime,%cpu,cmd --sort=-%cpu | head
sudo strace -p PID                                 # silence = tight CPU loop
kill PID                                           # only once you know it is safe
```

Check that the process is not a valid job before stopping it. Guard a cron job with a time limit: `timeout 10m /opt/scripts/report.py`.

## Runbook: high load, idle CPU

This is a disk problem, not a CPU problem.

```bash
uptime; nproc
top -bn1 | head -5                                 # high wa = disk
ps -eo pid,stat,cmd | awk '$2 ~ /^D/'
iostat -x 1 3
sudo iotop -o                                      # who is doing the I/O
sudo ionice -c3 -p PID
```
