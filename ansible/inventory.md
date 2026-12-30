# Inventory and variables

[Back to Ansible](README.md)

## Fixed list

`inventory/hosts.yml`:

```yaml
all:
  children:
    web:
      hosts:
        web1: {ansible_host: 10.0.1.5}
        web2: {ansible_host: 10.0.1.8}
    db:
      hosts:
        db1: {ansible_host: 10.0.2.4}
    prod:
      children:
        web:
        db:
  vars:
    ansible_user: deploy
```

## From the cloud

Servers that come and go do not belong in a file. `inventory/aws_ec2.yml` (the name must end like this):

```yaml
plugin: amazon.aws.aws_ec2
regions: [eu-west-1]
filters:
  instance-state-name: running
  tag:managed-by: ansible
keyed_groups:
  - {key: tags.role, prefix: role}
  - {key: tags.env, prefix: env}
hostnames: [private-ip-address]
```

This makes groups such as `role_web` and `env_prod`. It needs good tags, so set them in Terraform.

| Command | Use |
|---|---|
| `ansible-inventory -i inventory/ --graph` | Groups and hosts |
| `ansible-inventory -i inventory/ --host web1` | Final variables of one host |
| `ansible-playbook site.yml --list-hosts` | Who will be changed? **Always check this** |

## Choose hosts

| Pattern | Means |
|---|---|
| `web:db` | Both |
| `web:&prod` | In web **and** in prod |
| `web:!web1` | All but one |
| `web[0]` | The first |

Quote them in the shell: `--limit 'web:!web1'`.

## Which variable wins

There are more than 20 levels. These matter, from weak to strong:

| Place | Use for |
|---|---|
| `roles/X/defaults/main.yml` | Defaults that others may change |
| `group_vars/all.yml` | Everywhere |
| `group_vars/prod.yml` | One group |
| `host_vars/web1.yml` | One host |
| Play `vars` | |
| `roles/X/vars/main.yml` | Values that should not change |
| `set_fact`, `register` | Made during the run |
| `-e name=value` | **Always wins** |

- Set each variable in one place.
- A value in a role's `vars/` beats `group_vars`. This surprises people. Use `defaults/`.
- Is a value not what you think? `ansible-inventory --host web1` for the inventory, and `ansible.builtin.debug` for the rest.

```text
inventory/
  prod/
    hosts.yml
    group_vars/
      all.yml
      web.yml
  staging/
    hosts.yml
    group_vars/
      all.yml
```

With a folder for each environment you cannot hit production by mistake: `-i inventory/staging`.
