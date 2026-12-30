# Ansible

[Back to all topics](../README.md)

Configures servers over SSH. Nothing is installed on them except Python. You describe the state you want, and running it twice changes nothing the second time.

## Files

| File | Covers |
|---|---|
| [inventory.md](inventory.md) | Hosts, groups, cloud inventory, variables and which one wins |
| [playbooks.md](playbooks.md) | Tasks, handlers, loops, templates, errors |
| [roles.md](roles.md) | Roles, collections, tests |
| [secrets.md](secrets.md) | Ansible Vault, secret stores, `no_log`, control node |
| [hardening.md](hardening.md) | Use Ansible for security: baseline, SSH, patching, checks |
| [operations.md](operations.md) | Safe runs, rolling updates, speed, troubleshooting |

## Words

| Word | Is |
|---|---|
| Control node | The machine that runs Ansible. Linux or macOS |
| Managed node | A server that is configured |
| Inventory | The list of servers |
| Module | Does one job: `copy`, `service`, `user` |
| Playbook | YAML file with plays. A play connects hosts and tasks |
| Role | Reusable tasks, templates and defaults |
| Collection | A package with modules and roles |
| Fact | Something Ansible found out about a host |

## Quick commands

| Command | Use |
|---|---|
| `ansible all -i inventory -m ping` | Can I log in, and is Python there? |
| `ansible web -b -m service -a "name=nginx state=restarted"` | One task on a group |
| `ansible web -a "uptime"` | One command |
| `ansible web1 -m setup -a "filter=ansible_distribution*"` | Facts |
| `ansible-playbook site.yml --check --diff` | Show changes, change nothing |
| `ansible-playbook site.yml --limit web1` | One host |
| `ansible-doc ansible.builtin.copy` | Help, with examples |
| `ansible-inventory --graph` | Which hosts are in which group? |
| `ansible-config dump --only-changed` | Your settings |

Single commands are for looking and for emergencies. What should stay goes into a playbook in Git. If not, the next server will not have it.

## ansible.cfg

```ini
[defaults]
inventory = inventory/
roles_path = roles
forks = 30
host_key_checking = True
callbacks_enabled = ansible.posix.profile_tasks

[ssh_connection]
pipelining = True
```

Ansible ignores this file if anyone may write to the folder, because someone else could then change your settings.

## Rules

- Use a module. `shell` is the last choice.
- Run it twice. The second run must say `changed=0`.
- Give every task a name. Use full module names: `ansible.builtin.copy`.
- `--check --diff` first, then one host, then all.
- No secrets in plain text.
