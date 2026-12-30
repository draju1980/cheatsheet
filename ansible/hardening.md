# Security work with Ansible

[Back to Ansible](README.md)

Ansible is a good tool for this: the baseline is code, it is reviewed, and running it again repairs what someone changed.

## Baseline for every server

```yaml
- name: Security baseline
  hosts: all
  become: true
  tasks:
    - name: Automatic security updates (Debian, Ubuntu)
      ansible.builtin.apt:
        name: [unattended-upgrades, auditd, chrony]
        state: present
        update_cache: true
      when: ansible_facts['os_family'] == "Debian"

    - name: Kernel settings
      ansible.posix.sysctl:
        name: "{{ item.key }}"
        value: "{{ item.value }}"
        sysctl_file: /etc/sysctl.d/60-hardening.conf
      loop: "{{ hardening_sysctl | dict2items }}"
      vars:
        hardening_sysctl:
          kernel.kptr_restrict: "2"
          kernel.dmesg_restrict: "1"
          kernel.unprivileged_bpf_disabled: "1"
          net.ipv4.conf.all.accept_redirects: "0"
          net.ipv4.conf.all.send_redirects: "0"
          net.ipv4.tcp_syncookies: "1"

    - name: Services nobody needs
      ansible.builtin.systemd_service:
        name: "{{ item }}"
        state: stopped
        enabled: false
      loop: [avahi-daemon, cups, rpcbind]
      register: svc
      failed_when:
        - svc.failed
        - "'not find' not in svc.msg | default('')"

    - name: Only listed users have sudo
      ansible.builtin.copy:
        dest: /etc/sudoers.d/admins
        content: "%admins ALL=(ALL) ALL\n"
        owner: root
        group: root
        mode: "0440"
        validate: /usr/sbin/visudo -cf %s
```

## SSH, without locking yourself out

```yaml
- name: Harden SSH
  hosts: all
  become: true
  serial: 1
  tasks:
    - name: Write the settings
      ansible.builtin.copy:
        dest: /etc/ssh/sshd_config.d/00-hardening.conf
        content: |
          PermitRootLogin no
          PasswordAuthentication no
          KbdInteractiveAuthentication no
          X11Forwarding no
          MaxAuthTries 3
          AllowGroups ssh-users
        owner: root
        group: root
        mode: "0600"
      notify: Reload SSH

    - name: Is the whole config valid?
      ansible.builtin.command: /usr/sbin/sshd -t
      changed_when: false

    - name: Reload now
      ansible.builtin.meta: flush_handlers

    - name: Can we still log in?
      ansible.builtin.wait_for_connection:
        timeout: 30

  handlers:
    - name: Reload SSH
      ansible.builtin.service:
        name: "{{ 'ssh' if ansible_facts['os_family'] == 'Debian' else 'sshd' }}"
        state: reloaded
```

- Put your user in `ssh-users` **first**.
- Keep a second session open, and have the cloud console ready.
- `wait_for_connection` may use the old open connection. For a true test add `ansible.builtin.meta: reset_connection` before it.

## Patch and restart

```yaml
- name: Patch servers
  hosts: web
  become: true
  serial: "20%"
  max_fail_percentage: 0
  tasks:
    - name: Install updates
      ansible.builtin.apt:
        upgrade: dist
        update_cache: true

    - name: Is a restart needed?
      ansible.builtin.stat:
        path: /var/run/reboot-required
      register: reboot_file

    - name: Restart
      ansible.builtin.reboot:
        reboot_timeout: 600
      when: reboot_file.stat.exists

    - name: App is healthy
      ansible.builtin.uri:
        url: http://localhost:8080/health
      register: health
      until: health.status == 200
      retries: 20
      delay: 5
```

Databases need their own play, one server at a time, replicas first.

## Ask all servers a question

Useful when a new hole is in the news.

```bash
ansible all -b -m command -a "dpkg-query -W -f='\${Version}' openssl" -o
ansible all -b -m shell -a "ss -tlnp | grep -v 127.0.0.1" -o
ansible all -b -m command -a "awk -F: '\$3 == 0 {print \$1}' /etc/passwd" -o       # accounts with root rights
ansible all -b -m find -a "paths=/tmp,/var/tmp,/dev/shm file_type=file mode=u+x recurse=yes"
```

## Find changes made by hand

Run the baseline every night in check mode:

```bash
ansible-playbook baseline.yml --check --diff | tee report.txt
grep -E 'changed=[1-9]' report.txt && echo "someone changed something"
```

## Ready-made roles

| Role | Does |
|---|---|
| `devsec.hardening` collection | Linux, SSH, Nginx, MySQL |
| `ansible-lockdown` | CIS and STIG, for each system version |

They change a lot. Start in check mode on one test server, read the diff, and turn on small parts. Then measure with Lynis or OpenSCAP: [server-hardening.md](../devsecops/server-hardening.md).
