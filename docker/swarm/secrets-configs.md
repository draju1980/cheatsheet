# Swarm secrets and configs

[Back to Swarm](README.md)

| | Secret | Config |
|---|---|---|
| For | Passwords, keys, certificates | Config files that anybody may see |
| In the container | `/run/secrets/NAME`, only in memory | `/NAME`, or where you say |
| Can be read again with Docker | **No** | Yes, `docker config inspect --pretty` |
| Largest size | 500 KB | 1000 KB |
| Can be changed | No, only replaced | No, only replaced |

Both go encrypted to the nodes, and only to nodes that run a task with them.

## Commands

```bash
openssl rand -base64 32 | tr -d '\n' | docker secret create db_password_v1 -      # not in the shell history
docker secret create tls_key_v1 ./server.key
docker secret ls
docker secret inspect db_password_v1                                             # name and date, not the value
docker service create --name api --secret source=db_password_v1,target=db_password,uid=10001,mode=0400 IMAGE
docker config create nginx_v1 ./nginx.conf
```

`docker secret create NAME FILE` leaves the file on your disk. Delete it.

The app must read a **file**. Many images know `POSTGRES_PASSWORD_FILE` and similar. For your own app that knows only variables, a small start script:

```bash
#!/bin/sh
set -eu
DB_PASSWORD=$(cat /run/secrets/db_password)
export DB_PASSWORD
exec "$@"
```

It is better when the program reads the file itself. Variables can end up in logs and crash reports.

## Change a secret

A secret cannot be changed, so make a new one with a new name:

```bash
docker secret create shop_db_password_v2 ./new.txt
docker service update --secret-rm shop_db_password_v1 \
  --secret-add source=shop_db_password_v2,target=db_password,uid=10001,mode=0400 shop_api
docker secret rm shop_db_password_v1
```

- `target` stays the same, so the app does not notice.
- Give `uid` and `mode` again. Otherwise the new file belongs to root, and every user in the container can read it.
- The service starts its tasks again, one after the other. During this time **both** passwords must work. For databases use two users: [secrets](../../devsecops/secrets.md).
- `docker secret rm` refuses while a service still uses it. This is a good check.

In a stack: change `name: shop_db_password_v1` to `_v2` in the file, and deploy.

## Change a config

`failed to update config ...: only updates to Labels are allowed` means that the content is new, but the name is old. Put a hash of the content into the name:

```yaml
configs:
  nginx_conf:
    file: ./nginx.conf
    name: shop_nginx_${NGINX_CONF_VERSION:?not set}
```

```bash
NGINX_CONF_VERSION=$(sha256sum nginx.conf | cut -c1-12)
export NGINX_CONF_VERSION
docker stack deploy -c stack.yml shop
```

Old ones stay. Look with `docker config ls`, and delete them now and then.

A config can have placeholders: with `template_driver: golang` in the stack file, `{{ env "NAME" }}` and `{{ secret "db_password" }}` in the file are filled in.

## How safe is it?

| Protected against | **Not** protected against |
|---|---|
| Reading in the network | Somebody with the Docker socket of a manager: they start a service that prints the secret |
| Secrets in the image or in `docker inspect` | Somebody with root on a node that uses it |
| A stolen disk of a manager, **with [autolock](security.md#autolock)** | A stolen disk without autolock: the key lies next to the data |

Swarm has no log of who read what, and no rotation. If you need them, use [Vault or OpenBao](../../devsecops/secrets.md) and let the app fetch its secrets.
