# Packages and patching

[Back to Linux](README.md)

## Everyday commands

| Task | Ubuntu / Debian | Red Hat / Amazon Linux |
| --- | --- | --- |
| Refresh package list | `sudo apt update` | `sudo dnf makecache` |
| Install | `sudo apt install nginx` | `sudo dnf install nginx` |
| Install a local file with dependencies | `sudo apt install ./pkg.deb` | `sudo dnf install ./pkg.rpm` |
| Upgrade everything | `sudo apt upgrade` | `sudo dnf upgrade` |
| Available versions | `apt-cache policy PKG` | `dnf --showduplicates list PKG` |
| Install an exact version | `sudo apt install PKG=VERSION` | `sudo dnf install PKG-VERSION` |
| Hold a version | `sudo apt-mark hold PKG` | `sudo dnf versionlock add PKG` |
| List holds | `apt-mark showhold` | `dnf versionlock list` |
| Release a hold | `sudo apt-mark unhold PKG` | `sudo dnf versionlock delete PKG` |
| Which package owns a file | `dpkg -S /usr/bin/curl` | `rpm -qf /usr/bin/curl` |
| Is it installed, which version | `dpkg -l PKG` | `rpm -q PKG` |
| Files in a package | `dpkg -L PKG` | `rpm -ql PKG` |
| What changed recently | `less /var/log/apt/history.log` | `dnf history` |

- `apt update` only refreshes the list; `apt upgrade` installs.
- `dnf versionlock` may need its plugin installed first.
- `which CMD` shows where a command lives. A file in `/usr/bin` that no package owns deserves investigation.

## Patch a production server

Patch QA first, then production in waves: one server, 25%, the rest.

```bash
sudo apt update
apt list --upgradable
sudo apt upgrade
ls /var/run/reboot-required      # exists = drain from the load balancer, then reboot
```

## Runbook: apt could not get lock

Never delete the lock file. Find the holder and wait.

```bash
sudo lsof /var/lib/dpkg/lock-frontend
while sudo fuser /var/lib/dpkg/lock-frontend >/dev/null 2>&1; do sleep 5; done
sudo dpkg --configure -a         # only if apt crashed and nothing holds the lock
```
