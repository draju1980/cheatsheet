# Playbooks

[Back to Ansible](README.md)

## Example

```yaml
- name: Configure web servers
  hosts: web
  become: true
  vars:
    app_port: 8080

  tasks:
    - name: Install nginx
      ansible.builtin.package:
        name: nginx
        state: present

    - name: Write the site config
      ansible.builtin.template:
        src: site.conf.j2
        dest: /etc/nginx/conf.d/site.conf
        owner: root
        group: root
        mode: "0644"
      notify: Reload nginx

    - name: Nginx runs and starts at boot
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

  handlers:
    - name: Reload nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded
```

Put file modes in quotes. `mode: 644` without them is a different number.

## The same result every time

| Instead of | Use |
|---|---|
| `shell: apt-get install` | `ansible.builtin.package` or `apt` |
| `shell: echo ... >> file` | `lineinfile`, `blockinfile`, or better `template` |
| `shell: useradd` | `user` |
| `shell: curl -o` | `get_url` with `checksum` |
| `shell: sed -i` | `replace` |
| `command: systemctl` | `service`, `systemd_service` |

If you need a command, tell Ansible when it changes something:

```yaml
- name: Initialise the database
  ansible.builtin.command:
    cmd: /opt/app/init-db
    creates: /var/lib/app/.initialised

- name: Read the schema version
  ansible.builtin.command: /opt/app/schema-version
  register: schema
  changed_when: false

- name: Migrate
  ansible.builtin.command: /opt/app/migrate
  when: schema.stdout | int < 12
  register: migrate
  changed_when: "'applied' in migrate.stdout"
  failed_when: migrate.rc != 0
```

`command` does not start a shell, so special characters do no harm. `shell` does. **Never put a value from outside into `shell`** without `| quote`.

## Handlers

They run once, at the end of the play, and only if a task that notifies them changed something.

- Prefer `reloaded` to `restarted`. It drops no connections.
- Now, not at the end: `ansible.builtin.meta: flush_handlers`.
- If a later task fails, the handlers do **not** run, and next time nothing has changed, so they never run. Use `--force-handlers`, or `force_handlers: true` in the play.

## Conditions, loops, facts

```yaml
- name: Install on Debian and Ubuntu
  ansible.builtin.apt:
    name: chrony
    update_cache: true
    cache_valid_time: 3600
  when: ansible_facts['os_family'] == "Debian"

- name: Create users
  ansible.builtin.user:
    name: "{{ item.name }}"
    groups: "{{ item.groups }}"
    append: true
  loop:
    - {name: alice, groups: sudo}
    - {name: bob, groups: adm}
  loop_control:
    label: "{{ item.name }}"
```

- `append: true` matters. Without it, the user is **removed** from all other groups.
- Packages take a list. That is faster than a loop: `name: [git, curl, jq]`.
- Write `ansible_facts['os_family']`, not `ansible_os_family`. The short form is going away.
- `gather_facts: false` saves time if you need no facts.

## Templates

`templates/site.conf.j2`:

```jinja
# {{ ansible_managed }}
upstream app {
{% for host in groups['app'] | sort %}
  server {{ hostvars[host]['ansible_host'] }}:{{ app_port }};
{% endfor %}
}
server {
  listen 80;
  server_name {{ server_name | default('_') }};
  location / { proxy_pass http://app; }
}
```

| Filter | Does |
|---|---|
| `default('x')` | If it is not set |
| `mandatory` | Stop if it is not set |
| `join(',')` | List to text |
| `to_nice_json`, `to_nice_yaml` | Structured output |
| `quote` | Safe for the shell |

Check a file **before** it replaces the old one:

```yaml
- name: Sudo rule for deploy
  ansible.builtin.template:
    src: deploy.sudoers.j2
    dest: /etc/sudoers.d/deploy
    mode: "0440"
    validate: /usr/sbin/visudo -cf %s
```

## Errors

```yaml
- name: Deploy with a way back
  block:
    - name: Switch to the new version
      ansible.builtin.file:
        src: "/opt/app/releases/{{ version }}"
        dest: /opt/app/current
        state: link
      notify: Restart app

    - name: Restart now
      ansible.builtin.meta: flush_handlers

    - name: Wait until it is healthy
      ansible.builtin.uri:
        url: http://localhost:8080/health
      register: health
      until: health.status == 200
      retries: 10
      delay: 3

  rescue:
    - name: Back to the old version
      ansible.builtin.file:
        src: "/opt/app/releases/{{ previous_version }}"
        dest: /opt/app/current
        state: link

    - name: Restart with the old version
      ansible.builtin.service:
        name: app
        state: restarted

    - name: Still report the failure
      ansible.builtin.fail:
        msg: "Deploy of {{ version }} failed, rolled back"

  always:
    - name: Clean up
      ansible.builtin.file:
        path: /tmp/release.tgz
        state: absent
```

Without the `fail` at the end of `rescue`, the run counts as a success and nobody notices.

`ignore_errors: true` hides problems. Say what a real failure is with `failed_when`.
