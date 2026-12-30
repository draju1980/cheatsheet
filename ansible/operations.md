# Running Ansible

[Back to Ansible](README.md)

## Safe run in production

```bash
ansible-playbook site.yml -i inventory/prod --list-hosts                          # 1. who?
ansible-playbook site.yml -i inventory/prod --list-tasks --tags nginx             # 2. what?
ansible-playbook site.yml -i inventory/prod --tags nginx --limit web1 --check --diff   # 3. dry run
ansible-playbook site.yml -i inventory/prod --tags nginx --limit web1             # 4. one host
ansible-playbook site.yml -i inventory/prod --tags nginx                          # 5. all
```

| Flag | Does |
|---|---|
| `--check` | Changes nothing. `command` and `shell` tasks are **skipped**, so later tasks may fail |
| `--diff` | Lines that change. Shows secrets too |
| `--tags`, `--skip-tags` | Some tasks |
| `--limit` | Some hosts. `--limit @site.retry` for a list in a file |
| `--start-at-task "NAME"` | Go on from there |
| `--step` | Ask before each task |

Give a harmless command `check_mode: false`, so that it also runs in a dry run.

## Rolling update

```yaml
- name: Deploy the app
  hosts: web
  become: true
  serial: [1, "20%", "50%"]
  max_fail_percentage: 0
  pre_tasks:
    - name: Take it out of the load balancer
      community.aws.elb_target:
        target_group_name: web
        target_id: "{{ instance_id }}"
        state: absent
        target_status: unused
        target_status_timeout: 120
      delegate_to: localhost
      become: false

  roles:
    - app

  post_tasks:
    - name: Healthy?
      ansible.builtin.uri:
        url: http://localhost:8080/health
      register: health
      until: health.status == 200
      retries: 10
      delay: 3

    - name: Put it back
      community.aws.elb_target:
        target_group_name: web
        target_id: "{{ instance_id }}"
        state: present
        target_status: healthy
        target_status_timeout: 120
      delegate_to: localhost
      become: false
```

| Setting | Does |
|---|---|
| `serial: [1, "20%", "50%"]` | One host first, then larger groups |
| `max_fail_percentage: 0` | Stop at the first failure. The rest keeps the old version |
| `delegate_to: localhost` | Run this on the control node |
| `run_once: true` | Once for each **batch** when you use `serial`. For a migration, use a play of its own before this one |

## Make it faster

| Do | Effect |
|---|---|
| Measure: `callbacks_enabled = ansible.posix.profile_tasks` | Shows the slowest tasks |
| `forks = 30` or more | The default is only 5 hosts at a time |
| `pipelining = True` | Fewer SSH steps. `requiretty` must be off in sudo |
| `gather_facts: false`, or `gather_subset: [min]` | Saves seconds on each host |
| Lists, not loops, for packages | One call instead of twenty |
| `strategy: free` | Fast hosts do not wait for slow ones |
| `async: 3600` with `poll: 15` | Long tasks do not lose the connection |

## Runbook: UNREACHABLE

Ansible cannot connect. It is not the task.

```bash
ansible web7 -m ping -vvv
ssh -v deploy@HOST          # the same, without Ansible
```

| Message | Cause |
|---|---|
| `Permission denied (publickey)` | Wrong user or key, or the key was removed |
| `Connection timed out` | Firewall, security group, server off |
| `Host key verification failed` | New server with an old address, **or an attack**. Check the key before you accept it |
| `Could not resolve hostname` | `ansible_host` is missing |

## Runbook: FAILED

| Message | Fix |
|---|---|
| `Missing sudo password` | `--ask-become-pass`, or a sudo rule for this user |
| `/usr/bin/python3: not found` | Install Python with `ansible.builtin.raw`, or set `ansible_python_interpreter` |
| `'x' is undefined` | Typing error, or the variable is in another group |
| `Could not get lock /var/lib/dpkg/lock` | Another update is running. `lock_timeout: 300` |
| `couldn't resolve module/action` | The collection is not installed |
| `template error while templating` | The line number is in the message. Look for a missing bracket |

```bash
ansible-playbook site.yml --limit web7 -vvv
ansible-playbook site.yml --limit web7 --start-at-task "Write the site config"
```

After the fix, run it again only for the hosts that failed. Set `retry_files_enabled = True` to get a list.

## AWX and other ways to run it

| Way | Good for |
|---|---|
| CI pipeline | Small teams. Reviews are there already |
| AWX, or Ansible Automation Platform | Many teams: rights, schedules, stored credentials, history |
| `ansible-pull` with cron | Servers fetch their own config. No central access is needed |
