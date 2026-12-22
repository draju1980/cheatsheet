# Users and permissions

[Back to Linux](README.md)

## Users and groups

| Command | Use |
| --- | --- |
| `id USER` | UID, primary group, secondary groups |
| `getent passwd USER` | Account entry: home folder and shell |
| `sudo useradd -m -s /bin/bash -c "Full Name" USER` | Create a user with home and shell |
| `sudo passwd USER` | Set a password |
| `sudo groupadd GROUP` | Create a group |
| `sudo usermod -aG docker,devops USER` | Add to groups; without `-a` it **replaces** all secondary groups |
| `sudo gpasswd -d USER GROUP` | Remove from a group |
| `sudo chage -l USER` | Password ageing |
| `sudo passwd -S USER` | Locked or active |
| `sudo userdel -r USER` | **Destructive.** Deletes the user and home folder |

Group changes apply at the next login. UID 0 is root, below 1000 is service accounts, 1000 and up is people.

## sudo

| Command | Use |
| --- | --- |
| `sudo -l` | What am I allowed to run? |
| `sudo -u USER CMD` | Run or test as another user |
| `sudo visudo` | Edit rules with a syntax check |
| `sudo visudo -f /etc/sudoers.d/deploy` | Edit a separate rules file |

Limited rule for a CI user:

```text
deploy ALL=(root) NOPASSWD: /usr/bin/systemctl restart myapp
```

## Read and change permissions

r = 4, w = 2, x = 1, added up for owner, group, others. Only one set applies: owner, else group, else others.

| Mode | Use for |
| --- | --- |
| `755` | Scripts and folders |
| `644` | Config files |
| `640` | Files only the app's group may read |
| `600` | Secrets and private keys |

| Command | Use |
| --- | --- |
| `chmod u+x deploy.sh` | Make executable for the owner |
| `chmod o-r FILE` | Hide from others |
| `find DIR -type d -exec chmod 755 {} +` | Folders only |
| `find DIR -type f -exec chmod 644 {} +` | Files only; avoids `chmod -R 755` |
| `sudo chown -R www-data:www-data uploads/` | Change owner and group |
| `sudo chgrp devops FILE` | Change group only |
| `umask` | 022 gives 644/755; 027 gives 640/750 |

On a folder, `r` lists names, `w` creates and deletes, `x` enters. Write access to the folder is enough to delete a read-only file inside it.

## Special bits and ACLs

| Command | Use |
| --- | --- |
| `chmod 2775 /srv/team` | SGID: new files inherit the folder's group |
| `chmod 1777 /srv/drop` | Sticky: only a file's owner can delete it |
| `sudo find / -xdev -type f -perm -4000 2>/dev/null` | Audit SUID files |
| `sudo find / -xdev -type f -perm -0002 2>/dev/null` | Audit world-writable files |
| `sudo setfacl -m u:auditor:rx /var/log/myapp` | Give one extra user access |
| `sudo setfacl -d -m u:auditor:rX /var/log/myapp` | Default rule for new files |
| `getfacl PATH` | Show ACLs; `ls -l` marks them with `+` |

Never fix access with `chmod 777`: any compromised service could then change a script that root runs.

## Runbook: permission denied

```bash
id deploy
namei -l /opt/app/config/db.yml                    # every parent folder needs x
sudo setfacl -m g:devops:rx /opt/app               # fix only what blocks
sudo -u deploy cat /opt/app/config/db.yml          # test as that user
```

Still denied: log in again for new groups, look for an ACL (`+`), then check SELinux or AppArmor.

## Runbook: an engineer leaves

```bash
sudo usermod -L USER                # locks the password only; SSH keys still work
sudo chage -E 0 USER                # expires the account: blocks keys too
sudo gpasswd -d USER sudo
sudo crontab -l -u USER             # move needed jobs to a service account
sudo pkill -u USER
sudo passwd -S USER
# after the retention period, back up the home folder, then:
sudo userdel -r USER                # DESTRUCTIVE
```
