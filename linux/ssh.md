# SSH and file transfer

[Back to Linux](README.md)

## Keys and access

| Command | Use |
| --- | --- |
| `ssh-keygen -t ed25519 -C "you@laptop"` | Create a key pair; set a passphrase |
| `ssh-copy-id USER@HOST` | Install your public key |
| `ssh -i ~/.ssh/KEY USER@HOST` | Use a specific key |
| `ssh -v USER@HOST` | See which keys are offered |
| `chmod 700 ~/.ssh` | Required mode on the server |
| `chmod 600 ~/.ssh/authorized_keys` | Required mode on the server |
| `ssh -J USER@BASTION USER@10.0.3.12` | Reach a private server; the key stays on your laptop |
| `aws ssm start-session --target INSTANCE_ID` | No bastion, no open port 22 |

Bastion shortcut in `~/.ssh/config`:

```text
Host 10.0.*
    User ubuntu
    ProxyJump ubuntu@bastion.example.com
```

## Harden sshd

```text
# /etc/ssh/sshd_config.d/10-hardening.conf
PermitRootLogin no
PasswordAuthentication no
MaxAuthTries 3
AllowGroups ssh-users
ClientAliveInterval 300
ClientAliveCountMax 2
```

Put your own account in `ssh-users` first. Keep the current session open and test a login from a new terminal.

```bash
sudo sshd -t                    # validate the config
sudo systemctl reload ssh       # the unit is sshd on Red Hat
sudo lastb | awk '{print $3}' | sort | uniq -c | sort -rn | head   # failed logins by IP
```

The two `ClientAlive` settings drop clients that stop responding. They do not log out someone who is connected but idle.

## Copy files

| Command | Use |
| --- | --- |
| `scp FILE USER@HOST:/path/` | Quick one-off copy |
| `rsync -avz site/ USER@HOST:/var/www/site/` | Sends only changes |
| `rsync -avz --delete --dry-run site/ USER@HOST:/var/www/site/` | Preview an exact mirror |
| `rsync -avz --delete site/ USER@HOST:/var/www/site/` | **Destructive.** Removes extra files on the target |

A trailing slash on the source copies its contents; without it, rsync copies the folder itself.

## Tunnels

| Command | Use |
| --- | --- |
| `ssh -N -L 5433:10.0.3.12:5432 USER@BASTION` | Private database on your `localhost:5433` |
| `psql -h localhost -p 5433 -U USER DB` | Connect through that tunnel |
| `ssh -N -R 9000:localhost:3000 USER@HOST` | Expose your local port 3000 on the server's 9000 |

## Runbook: Permission denied (publickey)

```bash
ssh -v USER@HOST                                   # right user? ubuntu vs ec2-user
ssh -i ~/.ssh/KEY USER@HOST
# on the server, through the console or SSM:
sudo tail -n 50 /var/log/auth.log                  # the real reason (Red Hat: /var/log/secure)
sudo chown -R USER:USER /home/USER/.ssh
sudo chmod 700 /home/USER/.ssh
sudo chmod 600 /home/USER/.ssh/authorized_keys
```

Also check that `AllowGroups` includes the user.
