# Incident response

[Back to DevSecOps](README.md)

## In the first minutes

1. **Stay calm. Write down everything** with the time, in UTC.
2. One person leads. Others work. One person writes.
3. Use a new channel. If the attacker may read your chat or mail, use something else.
4. Do **not** switch off, delete or "clean" anything yet.
5. Do not let the attacker notice before you are ready to close all doors at once.

## Order

| Step | Do |
|---|---|
| 1. Confirm | Real or false alarm? What do we know, what do we only think? |
| 2. Limit | Stop it from spreading: cut the network, block accounts |
| 3. Save evidence | Before anything is rebuilt |
| 4. Remove | Close the way in **and** all back doors |
| 5. Restore | New systems, from clean images |
| 6. Learn | Review without blame |

If data is flowing out right now, limit first and accept that you lose some evidence.

## How bad?

| Level | Example | Who |
|---|---|---|
| 1 | Customer data out, production taken over | Wake up everybody, also management and legal |
| 2 | An internal system or an admin account taken over | Security and the team, now |
| 3 | A laptop, a secret that nobody used | In working hours |
| 4 | Attempt that failed | Ticket |

## Runbooks

| What | Where |
|---|---|
| Secret leaked | [secrets.md](secrets.md#runbook-a-secret-leaked) |
| Container | [docker/security.md](../docker/security.md#runbook-container-may-be-compromised) |
| Kubernetes pod | [kubernetes/security.md](../kubernetes/security.md#runbook-a-pod-is-compromised) |
| Kubernetes token | [rbac.md](../kubernetes/resources/rbac.md#runbook-a-token-or-kubeconfig-leaked) |
| AWS key, role, server | [aws/security.md](../aws/security.md#runbook-an-access-key-leaked) |
| Azure account, app, VM | [azure/security.md](../azure/security.md#runbook-an-identity-was-stolen) |
| Google Cloud key, person, VM | [gcp/security.md](../gcp/security.md#runbook-a-service-account-key-leaked) |
| NixOS server | [nixos/security.md](../nixos/security.md#runbook-a-server-is-compromised) |
| Pipeline or tool | [supply-chain.md](supply-chain.md#runbook-a-tool-in-the-pipeline-was-compromised) |
| Package | [dependencies.md](dependencies.md#runbook-a-package-was-taken-over) |

## Evidence from a Linux server

From what disappears first to what stays. Write to another disk or over the network, not to the disk you examine.

```bash
D=/mnt/evidence/$(hostname)-$(date -u +%Y%m%dT%H%M%SZ); mkdir -p "$D"
date -u > "$D/date"; uptime >> "$D/date"
ps auxwwf            > "$D/ps"
ss -tupan            > "$D/ss"
sudo lsof -nP        > "$D/lsof" 2>/dev/null
who -a               > "$D/who"; last -Faiw > "$D/last"
sudo ls -la /proc/*/exe 2>/dev/null | grep deleted > "$D/deleted-exe"     # programs that hide
sudo cp -a /var/log "$D/log"
sudo journalctl -o export > "$D/journal"
for u in $(cut -d: -f1 /etc/passwd); do sudo crontab -l -u "$u" 2>/dev/null | sed "s/^/$u: /"; done > "$D/cron"
sudo find / -xdev -newermt "2026-12-28" -type f -printf '%TY-%Tm-%Td %TH:%TM %u %p\n' 2>/dev/null | sort > "$D/new-files"
(cd "$D" && find . -type f ! -name SHA256SUMS -exec sha256sum {} + > SHA256SUMS)
```

A hacked server can lie: its `ps` may be changed. A snapshot of the disk, looked at from another machine, does not lie.

For the memory use AVML or LiME, before you switch off.

## Where attackers hide

| Place | Look at |
|---|---|
| SSH keys | `~/.ssh/authorized_keys` of **all** users |
| Timers | `cron`, `systemctl list-timers --all` |
| Services | `systemctl list-unit-files --state=enabled` |
| Shell files | `~/.bashrc`, `/etc/profile.d/` |
| Loader | `/etc/ld.so.preload`. It is normally not there |
| Users | New ones, ID 0 |
| Cloud | New keys, roles, trust policies, functions |
| Git and CI | Deploy keys, new workflows, new runners, webhooks |
| Kubernetes | New bindings, webhooks, DaemonSets, CronJobs |
| Login system | New apps, new MFA devices, mail rules |

If you find one door, look for the second.

## Questions you must be able to answer

- When did it start? When did we notice?
- How did they get in?
- What could they reach? What did they really take?
- Are they out? **How do we know?**

## Telling people

| Who | When |
|---|---|
| Management and legal | At once for level 1 and 2 |
| Data protection authority | With personal data of people in the EU or UK: in general within **72 hours** after you notice (GDPR). Other countries have their own rules, some are shorter |
| Customers, partners | As the law and the contracts say |
| Insurance | Early. Some want to choose the experts |
| Police | Ask legal |

Say only what you know. "We are looking into it" is better than a guess that is wrong tomorrow. This is not legal advice: ask your lawyer now, not during the incident.

## Review

Within a week. Without blame: ask how it could happen, not who did it.

```text
Summary       two sentences
Timeline      in UTC: way in, first sign, noticed, limited, solved
Causes        why was it possible, why did we not see it earlier
Went well
Went badly
Actions       what, who, until when. As tickets
```

## Before it happens

- [ ] List of people and phone numbers, **on paper too**
- [ ] Logs in a place that an attacker cannot delete, for at least 90 days, better a year
- [ ] Emergency accounts, tested
- [ ] Every secret can be changed within an hour. Try it
- [ ] Backups in another account. Restore tested
- [ ] A practice twice a year: "It is Saturday, this key is on GitHub. Go."
