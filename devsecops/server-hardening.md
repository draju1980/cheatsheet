# Server hardening: Lynis, OpenSCAP

[Back to DevSecOps](README.md)

| Tool | Gives you |
|---|---|
| **Lynis** | Quick check, a score, and tips. Good to start |
| **OpenSCAP** | Check against CIS or STIG, with a report for auditors. Can also repair |
| `ssh-audit` | SSH settings |
| `systemd-analyze security` | Which services have too many rights? |
| auditd | Writes down who did what |
| Wazuh | All servers in one place: files that change, holes, logs |

Change the settings with [Ansible](../ansible/hardening.md), not by hand. Better still, harden the **image**, and build new servers from it.

## Lynis

```bash
sudo lynis audit system
sudo lynis audit system --quick --no-colors --cronjob > lynis.txt
sudo grep -E '^(warning|suggestion)\[\]' /var/log/lynis-report.dat
sudo grep '^hardening_index' /var/log/lynis-report.dat
sudo lynis show details SSH-7408
```

Warnings first. Not every suggestion fits you. Skip one in `/etc/lynis/custom.prf`:

```ini
# No separate /home partition on cloud servers. SEC-190
skip-test=FILE-6310
```

## OpenSCAP

```bash
sudo dnf install -y openscap-scanner scap-security-guide        # RHEL, Rocky, Alma
sudo apt-get install -y openscap-scanner ssg-debderived         # Ubuntu, Debian

F=/usr/share/xml/scap/ssg/content/ssg-rhel9-ds.xml
oscap info "$F"                                                 # which profiles?
sudo oscap xccdf eval --profile xccdf_org.ssgproject.content_profile_cis \
  --results results.xml --report report.html "$F"
oscap xccdf generate fix --fix-type ansible \
  --profile xccdf_org.ssgproject.content_profile_cis "$F" > fix.yml
```

Exit code 2 means that at least one rule failed. Read `fix.yml` before you use it. Some rules lock you out, for example when they switch off password login.

On Ubuntu Pro: `sudo usg audit cis_level1_server`.

## The 80%, by hand

| Do | Check |
|---|---|
| Security updates by themselves | `systemctl status unattended-upgrades`, `dnf-automatic.timer` |
| SSH: keys only, no root | `sudo sshd -T \| grep -Ei 'permitrootlogin\|passwordauth'` |
| Only needed ports open | `sudo ss -tulpn` |
| Firewall: closed by default | `sudo ufw status verbose`, `sudo nft list ruleset` |
| Only one account with ID 0 | `awk -F: '$3==0{print $1}' /etc/passwd` |
| No sudo without need | `sudo grep -r NOPASSWD /etc/sudoers /etc/sudoers.d` |
| SELinux or AppArmor on | `getenforce`, `sudo aa-status --enabled && echo on` |
| Time is right | `chronyc tracking` |
| Logs go to another machine | An attacker deletes local ones |

```bash
# Programs that run as root for everybody. Is one unknown?
sudo find / -xdev -perm -4000 -type f -exec ls -l {} + 2>/dev/null
# Files that everybody may change
sudo find /etc /usr -xdev -type f -perm -0002 -ls
```

## Put a service in a cage

```bash
systemd-analyze security --no-pager | sort -k2 -rn | head
sudo systemctl edit shop
```

```ini
[Service]
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
PrivateDevices=yes
ProtectKernelTunables=yes
ProtectControlGroups=yes
RestrictSUIDSGID=yes
RestrictAddressFamilies=AF_INET AF_INET6 AF_UNIX
CapabilityBoundingSet=
ReadWritePaths=/var/lib/shop
```

An empty `CapabilityBoundingSet=` takes away all special rights. Test it, then look at `journalctl -u shop`. More in [linux/services.md](../linux/services.md).

## auditd

`/etc/audit/rules.d/50-shop.rules`:

```text
-w /etc/passwd -p wa -k identity
-w /etc/shadow -p wa -k identity
-w /etc/sudoers -p wa -k sudo
-w /etc/sudoers.d/ -p wa -k sudo
-w /etc/ssh/sshd_config -p wa -k sshd
-a always,exit -F arch=b64 -S execve -F euid=0 -F auid>=1000 -F auid!=unset -k root-by-user
-a always,exit -F arch=b64 -S init_module,finit_module,delete_module -k modules
```

```bash
sudo augenrules --load && sudo auditctl -l
sudo ausearch -k sudo -i --start today
sudo aureport --auth --summary -i
```

`auid` is the person who logged in first, also after `sudo`. So you see who it really was.
