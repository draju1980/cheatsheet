# Secrets in Ansible

[Back to Ansible](README.md)

## Ansible Vault

Encrypts files or single values with AES-256, so that they can be in Git.

| Command | Use |
|---|---|
| `ansible-vault create group_vars/prod/vault.yml` | New encrypted file |
| `ansible-vault edit group_vars/prod/vault.yml` | Change it |
| `ansible-vault view group_vars/prod/vault.yml` | Read it |
| `ansible-vault encrypt FILE` | Encrypt an existing file |
| `ansible-vault rekey FILE` | New password for the file |
| `ansible-vault encrypt_string --stdin-name db_password` | One value. Type it, then press Ctrl-D twice |
| `ansible-playbook site.yml --ask-vault-pass` | Ask for the password |
| `ansible-playbook site.yml --vault-password-file FILE` | From a file or a script |

Avoid `encrypt_string 'value'`. The value stays in your shell history.

Keep names readable and values encrypted:

```yaml
# group_vars/prod/vars.yml, plain
db_user: app
db_password: "{{ vault_db_password }}"
```

`vault_db_password` is in `group_vars/prod/vault.yml`, which is encrypted. Now `grep` still finds where a variable is used.

## Another password for each environment

```bash
ansible-vault encrypt --vault-id prod@prompt group_vars/prod/vault.yml
ansible-playbook site.yml --vault-id dev@~/.vault-dev --vault-id prod@./vault-pass.sh
```

A password file that is executable is run, and its output is used. So it can ask your password manager or cloud store. Never commit the password.

**Rotating:** `rekey` changes the password of the file, not the secrets in it. Someone who had the old password and an old copy from Git still has them. When a person leaves, change the secrets too.

## Better: read them when needed

```yaml
- name: Read the password from Vault
  ansible.builtin.set_fact:
    db_password: "{{ lookup('community.hashi_vault.vault_kv2_get', 'shop/prod/db', engine_mount_point='kv').secret.password }}"
  no_log: true

- name: Read it from AWS
  ansible.builtin.set_fact:
    db_password: "{{ lookup('amazon.aws.secretsmanager_secret', 'shop/prod/db') }}"
  no_log: true
```

Then nothing is in Git, and you have one place to rotate.

## Keep them out of the output

```yaml
- name: Write the app config
  ansible.builtin.template:
    src: app.env.j2
    dest: /etc/app/app.env
    owner: root
    group: app
    mode: "0640"
  no_log: true
  diff: false
```

| Leak | Stop it |
|---|---|
| Task output, `-v` | `no_log: true` |
| `--diff` shows the file | `diff: false` |
| `debug: var=...` left behind | Remove it |
| In `ps`, as an argument of a command | Use a file, `stdin` or `environment` |
| Logs of AWX or CI | They keep all the above |
| Fact cache | `set_fact` with `cacheable` writes to disk |

`no_log` also hides error messages. To find a fault, turn it off **on a test system**.

## The control node

It can log in everywhere as root. Protect it like a domain controller.

- Run it from CI or AWX, not from laptops.
- Short-lived SSH certificates instead of one key for ever: [linux/ssh.md](../linux/ssh.md).
- `host_key_checking = True`. If you turn it off, someone in the middle can pose as your server.
- A separate user on the servers, with `sudo`, and a log of what it does.
- Few people may change the playbooks. A playbook is root access.
