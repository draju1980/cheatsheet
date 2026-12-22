# Linux

Commands are for Ubuntu/Debian. Red Hat equivalents are given where they differ.

## Files

| File | What it covers |
| --- | --- |
| [cpu.md](cpu.md) | CPU, load, processes, signals, background jobs, priority |
| [ram.md](ram.md) | Memory, swap, OOM killer |
| [disk.md](disk.md) | Space, inodes, mounts, resizing, LVM, disk I/O |
| [network.md](network.md) | IPs, ports, DNS, HTTP, firewall |
| [ssh.md](ssh.md) | Keys, hardening, bastion, file copy, tunnels |
| [files.md](files.md) | Finding, viewing and searching files, Vim, archives |
| [permissions.md](permissions.md) | Users, groups, sudo, chmod, ACLs |
| [packages.md](packages.md) | apt, dnf, version holds, patching |
| [services.md](services.md) | systemd, logs, cron, timers, kernel settings, boot |

## Symptom to first command

| Symptom | Run first | What it tells you | More |
| --- | --- | --- | --- |
| Disk 100% full | `df -h` then `sudo du -xh --max-depth=1 /` | Which mount is full, then which folder | [disk](disk.md#runbook-disk-full) |
| "No space left" but `df -h` looks fine | `df -i` | Inodes are used up by millions of tiny files | [disk](disk.md#runbook-disk-full) |
| Deleted a big file, disk still full | `sudo lsof +L1` | A process still holds the deleted file open | [disk](disk.md#runbook-disk-full) |
| CPU at 100% | `top` | `us` = app, `sy` = kernel, `wa` = disk | [cpu](cpu.md#runbook-cpu-at-100) |
| High load, idle CPU | `iostat -x 1` | A disk near 100% `%util` with high `await` | [cpu](cpu.md#runbook-high-load-idle-cpu) |
| Server slow, memory suspected | `free -h` then `vmstat 1` | Low `available` plus active `si`/`so` = swapping | [ram](ram.md) |
| App vanished, nothing in its log | `sudo dmesg -T` | Look for "Out of memory: Killed process" | [ram](ram.md#runbook-killed-by-the-oom-killer) |
| Permission denied | `id` then `namei -l /full/path` | Which parent folder blocks you | [permissions](permissions.md#runbook-permission-denied) |
| Address already in use | `sudo ss -ltnp` | Which PID owns the port | [network](network.md#runbook-address-already-in-use) |
| Connection refused | `sudo ss -ltnp` on the target | Nothing listening, or bound to 127.0.0.1 | [network](network.md) |
| Connection timed out | `nc -zv HOST PORT` | Security group, NACL, firewall or route drops it | [network](network.md) |
| SSH "Permission denied (publickey)" | `ssh -v USER@HOST` | Which user and keys were tried | [ssh](ssh.md#runbook-permission-denied-publickey) |
| Too many open files | `cat /proc/PID/limits` | The limit the running process really has | [services](services.md#runbook-too-many-open-files) |
| Service won't start | `systemctl status SERVICE` | Exit status: 203, 217 or 1 | [services](services.md#runbook-service-fails-to-start) |
| Works by hand, fails in cron | `env -i /bin/sh -c '/path/script.sh'` | Reproduces cron's empty environment | [services](services.md#runbook-script-fails-only-from-cron) |
| 502 Bad Gateway | `sudo tail /var/log/nginx/error.log` | Nginx is up; the app behind it is not | [services](services.md#runbook-502-bad-gateway) |
| Unexpected reboot | `last -x` | No shutdown line before the boot = crash | [services](services.md#runbook-unexpected-reboot) |
| apt "Could not get lock" | `sudo lsof /var/lib/dpkg/lock-frontend` | Which process holds the lock | [packages](packages.md#runbook-apt-could-not-get-lock) |
