# Services, logs and scheduling

[Back to Linux](README.md)

## systemctl

| Command | Use |
| --- | --- |
| `systemctl status SERVICE` | State, since when, PID, last log lines |
| `sudo systemctl enable --now SERVICE` | Start now and at every boot |
| `sudo systemctl reload SERVICE` | Re-read config, keep connections |
| `sudo systemctl restart SERVICE` | Stop and start; drops connections |
| `systemctl is-active SERVICE` | For scripts; also `is-enabled` |
| `systemctl --failed` | Run after every reboot |
| `systemctl list-units --type=service --state=running` | Running services |
| `sudo systemctl edit SERVICE` | Create an override |
| `systemctl cat SERVICE` | Unit file plus overrides |
| `sudo systemctl daemon-reload` | After editing a unit file by hand |
| `systemd-analyze verify /etc/systemd/system/SERVICE.service` | Check unit syntax |

## Service template

```ini
# /etc/systemd/system/myapp.service
[Unit]
Description=My app
Wants=network-online.target
After=network-online.target

[Service]
User=myapp
WorkingDirectory=/opt/myapp
EnvironmentFile=/etc/myapp/env
ExecStart=/usr/bin/java -jar /opt/myapp/app.jar
Restart=on-failure
RestartSec=5
LimitNOFILE=65536
MemoryMax=2G
UMask=0027

[Install]
WantedBy=multi-user.target
```

Keep `/etc/myapp/env` owned by root with mode 600. Do not put secrets in the unit file: any user can read it.

## journalctl

| Command | Use |
| --- | --- |
| `journalctl -u SERVICE -f` | Follow one service |
| `journalctl -u SERVICE -n 50 --no-pager` | Last 50 lines |
| `journalctl --since "09:00" --until "09:30"` | Incident window |
| `journalctl -p err -b` | Errors from all services, this boot |
| `journalctl -b -1 -p warning` | Previous boot; needs a persistent journal |
| `journalctl --disk-usage` | Journal size |

The journal survives reboots if `/var/log/journal` exists. Cap it with `SystemMaxUse=1G` in `/etc/systemd/journald.conf`, then restart `systemd-journald`.

## Log files

| What | Ubuntu | Red Hat |
| --- | --- | --- |
| General | `/var/log/syslog` | `/var/log/messages` |
| Logins, sudo, SSH | `/var/log/auth.log` | `/var/log/secure` |
| Kernel | `/var/log/kern.log`, `dmesg -T` | `dmesg -T` |
| Package changes | `/var/log/apt/history.log` | `dnf history` |
| Nginx | `/var/log/nginx/error.log`, `access.log` | Same |

## logrotate

```text
# /etc/logrotate.d/myapp
/var/log/myapp/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    create 0640 myapp myapp
    postrotate
        systemctl reload myapp
    endscript
}
```

The reload makes the app open the new file, so it needs an `ExecReload` in its unit. If the app cannot reopen logs, use `copytruncate` instead of `create` and `postrotate`; it can lose a few lines.

| Command | Use |
| --- | --- |
| `sudo logrotate -d /etc/logrotate.d/myapp` | Dry run |
| `sudo logrotate -f /etc/logrotate.d/myapp` | Force a rotation now |

## cron

Fields: minute, hour, day of month, month, day of week. `30 2 * * 1-5` is 02:30 on weekdays; `*/15 * * * *` is every 15 minutes.

| Command | Use |
| --- | --- |
| `crontab -l` / `crontab -e` | List / edit your jobs |
| `sudo crontab -l -u USER` | Another user's jobs |
| `grep CRON /var/log/syslog` | Did it start? |

Server jobs go in `/etc/cron.d/`, which adds a user column. Always log the output:

```text
30 2 * * 1-5 postgres /opt/scripts/backup.sh >> /var/log/backup.log 2>&1
```

## systemd timers

Use a timer for important jobs: logs go to the journal and missed runs catch up.

```ini
# /etc/systemd/system/backup.service
[Service]
Type=oneshot
User=postgres
ExecStart=/opt/scripts/backup.sh
```

```ini
# /etc/systemd/system/backup.timer
[Timer]
OnCalendar=Mon..Fri 02:30
Persistent=true
RandomizedDelaySec=10m

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now backup.timer    # the timer, not the service
systemctl list-timers
```

## Environment, kernel settings and time

| Command | Use |
| --- | --- |
| `export VAR=value` | Pass a variable to child processes |
| `env` | List exported variables |
| `sysctl net.core.somaxconn` | Read a kernel setting |
| `sudo sysctl -w net.core.somaxconn=4096` | Change until reboot |
| `sudo sysctl --system` | Apply files in `/etc/sysctl.d/` (permanent) |
| `timedatectl` | Look for "System clock synchronized: yes" |
| `chronyc tracking` | Clock offset |
| `sudo timedatectl set-timezone UTC` | Keep servers on UTC |

| Kernel setting | Raise or set it for |
| --- | --- |
| `net.core.somaxconn` | Busy web servers |
| `net.ipv4.ip_local_port_range` | Proxies with many outgoing connections |
| `net.ipv4.ip_forward` | Kubernetes nodes, NAT, VPN |
| `vm.swappiness` | About 10 on servers |
| `fs.file-max` | System-wide open files |
| `vm.max_map_count` | Elasticsearch |

## System and boot

| Command | Use |
| --- | --- |
| `uname -r` | Kernel version (containers show the host's) |
| `cat /etc/os-release` | Distribution and version |
| `uptime` | Time since boot, plus load average |
| `systemd-analyze` | Boot time, kernel vs user space |
| `systemd-analyze blame` | Slowest services at boot |
| `systemctl get-default` | Boot target, usually `multi-user.target` |
| `last reboot` | Reboot history |

## Runbook: service fails to start

```bash
systemctl status SERVICE
journalctl -u SERVICE -n 50 --no-pager
systemctl cat SERVICE                              # the merged unit really in use
sudo systemctl daemon-reload
sudo systemctl restart SERVICE
systemctl is-active SERVICE
```

| Exit status | Meaning |
| --- | --- |
| 203/EXEC | Binary path wrong or not executable |
| 217/USER | The `User=` does not exist |
| 1 | The app itself exited; read its log |

`EnvironmentFile=-/path` silently ignores a missing file because of the dash.

## Runbook: too many open files

```bash
sudo ls /proc/PID/fd | wc -l                       # open now
grep "open files" /proc/PID/limits                 # allowed
sudo systemctl edit SERVICE                        # add: [Service] LimitNOFILE=65536
sudo systemctl restart SERVICE
grep "open files" /proc/NEW_PID/limits
```

`ulimit -n` in your shell does not affect a service. A count that keeps climbing is a leak.

## Runbook: script fails only from cron

```bash
env -i /bin/sh -c '/opt/scripts/backup.sh'         # reproduce it, as the same user
```

Start the script like this:

```bash
#!/bin/bash
set -euo pipefail
export PATH=/usr/local/bin:/usr/bin:/bin
```

Use absolute paths, and escape `%` as `\%` in crontab lines.

## Runbook: unexpected reboot

```bash
uptime
last -x | head                                     # no shutdown line = crash or power loss
journalctl -b -1 -p warning -e                     # last messages before it died
systemctl list-timers                              # what ran at that time?
```

## Runbook: 502 Bad Gateway

Follow the request inward: Nginx, port, service, journal, disk.

```bash
sudo tail /var/log/nginx/error.log                 # connection refused to upstream?
sudo ss -ltnp 'sport = :8080'                      # is the app listening?
systemctl status SERVICE                           # auto-restart = crash loop
journalctl -u SERVICE -n 50 --no-pager
df -h
curl -I https://www.example.com                    # confirm 200 after the fix
```
