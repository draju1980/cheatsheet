# Roles and collections

[Back to Ansible](README.md)

## Role

```text
roles/nginx/
  tasks/main.yml        what it does
  handlers/main.yml
  templates/  files/
  defaults/main.yml     values others may change
  vars/main.yml         values they should not
  meta/main.yml         what it depends on
  meta/argument_specs.yml   which inputs are allowed
```

```bash
ansible-galaxy role init roles/nginx
```

```yaml
- name: Web servers
  hosts: web
  become: true
  roles:
    - base
    - role: nginx
      nginx_worker_connections: 2048
```

- Start each variable with the name of the role: `nginx_port`, not `port`.
- One job for each role.
- `ansible.builtin.include_role` runs a role in the middle of tasks.

## Collections

`requirements.yml`, with exact versions:

```yaml
collections:
  - name: community.general
    version: 12.1.0
  - name: amazon.aws
    version: 11.0.0
roles:
  - name: nginx
    src: https://github.com/ACME/ansible-role-nginx.git
    scm: git
    version: 4f2c1d0a9b8e7f6a5b4c3d2e1f0a9b8c7d6e5f4a
```

| Command | Use |
|---|---|
| `ansible-galaxy install -r requirements.yml` | Install both |
| `ansible-galaxy collection list` | What is installed |
| `ansible-galaxy collection verify amazon.aws` | Have the files been changed? |

A role from the internet runs **as root on all your servers**. Read it, pin it to a commit, keep a copy in your own Git.

## Tests

| Tool | Checks |
|---|---|
| `ansible-playbook site.yml --syntax-check` | Is it valid? |
| `ansible-lint --profile production` | Bad habits: missing modes, `shell` where a module exists, no names |
| `yamllint .` | Format |
| `molecule test` | Runs the role in a container: once, then again to see that nothing changes, then your checks |

```yaml
- name: Check the result
  hosts: all
  gather_facts: false
  tasks:
    - name: Port 80 answers
      ansible.builtin.wait_for:
        port: 80
        timeout: 5

    - name: Config is valid
      ansible.builtin.command: nginx -t
      changed_when: false
```

In CI: lint, `molecule test`, then `--check --diff` against staging.
