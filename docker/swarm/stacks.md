# Swarm stacks

[Back to Swarm](README.md)

A stack is a Compose file for the whole Swarm. Keep it in Git.

## Commands

| Command | Use |
|---|---|
| `docker stack config -c stack.yml` | Check it, and show the result |
| `docker stack deploy -c stack.yml --with-registry-auth --prune --detach=false shop` | Create or change. Waits for the result |
| `docker stack ls` | All stacks |
| `docker stack services shop` | Its services |
| `docker stack ps shop --no-trunc` | Its tasks, with errors |
| `docker stack rm shop` | **Destructive.** Removes services, networks, secrets. Volumes stay |

`--prune` removes services that are no longer in the file. Without it they run for ever.

## A complete example

`stack.yml`:

```yaml
services:
  proxy:
    image: nginx:1.29-alpine
    ports:
      - target: 80
        published: 8080
        protocol: tcp
        mode: ingress
    networks: [front]
    configs:
      - source: nginx_conf
        target: /etc/nginx/conf.d/default.conf
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://127.0.0.1/healthz"]
      interval: 10s
      timeout: 3s
      retries: 3
      start_period: 10s
    deploy:
      replicas: 2
      placement:
        max_replicas_per_node: 1
      update_config: &update
        parallelism: 1
        order: start-first
        delay: 5s
        monitor: 20s
        failure_action: rollback
      rollback_config:
        order: start-first
      resources:
        limits: { cpus: "0.50", memory: 128M, pids: 100 }
        reservations: { memory: 64M }

  api:
    image: ${REGISTRY:-docker.io}/traefik/whoami:${TAG:-v1.11}
    command: ["--port", "8080"]
    user: "10001:10001"
    read_only: true
    cap_drop: [ALL]
    init: true
    networks: [front, back]
    secrets:
      - source: db_password
        uid: "10001"
        mode: 0400
    stop_grace_period: 30s
    deploy:
      replicas: 3
      placement:
        preferences:
          - spread: node.labels.zone
      update_config: *update
      resources:
        limits: { cpus: "1.00", memory: 256M, pids: 200 }
        reservations: { memory: 128M }

  db:
    image: postgres:18-alpine
    environment:
      POSTGRES_USER: shop
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    networks: [back]
    secrets: [db_password]
    volumes:
      - db:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U shop"]
      interval: 10s
      retries: 5
      start_period: 30s
    deploy:
      replicas: 1
      placement:
        constraints: [node.labels.db == true]
      update_config:
        order: stop-first
      resources:
        limits: { memory: 1G, pids: 300 }

networks:
  front:
    driver: overlay
  back:
    driver: overlay
    internal: true
    driver_opts:
      encrypted: ""

volumes:
  db:

secrets:
  db_password:
    external: true
    name: shop_db_password_v1

configs:
  nginx_conf:
    file: ./nginx.conf
    name: shop_nginx_${NGINX_CONF_VERSION:-1}
```

`nginx.conf`:

```nginx
resolver 127.0.0.11 valid=10s;

server {
  listen 80;

  location = /healthz {
    return 200 "ok\n";
  }

  location / {
    set $api http://api:8080;
    proxy_pass $api;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
  }
}
```

```bash
docker node update --label-add db=true worker-1                 # the data lives here
openssl rand -base64 32 | tr -d '\n' | docker secret create shop_db_password_v1 -
docker stack deploy -c stack.yml --with-registry-auth --prune --detach=false shop
curl http://ANY_NODE:8080/
```

- `internal: true`: the database network has no way to the internet.
- The variable in `proxy_pass` makes nginx start also when `api` is not there yet.
- `api` has no health check here, because its image has no shell and no `wget`. For your own image, build a small check into the program.
- PostgreSQL 18 wants the volume on `/var/lib/postgresql`, not on `.../data` as before.

## Differences to docker compose

`docker stack deploy` reads an older form of the file.

| In the file | What happens |
|---|---|
| `build`, `restart`, `container_name`, `security_opt`, `privileged`, `devices`, `shm_size` | **Ignored**, with a short message. Restart: use `deploy.restart_policy` |
| `security_opt: no-new-privileges` | Also ignored! Set it [on each node](security.md#each-node) |
| `depends_on` as a list | Ignored. There is no start order |
| `depends_on` with `condition` | **Error** |
| `name:` at the top | **Error** |
| `mem_limit`, `cpus: 0.5` as a number | **Error.** Use `deploy.resources`, and write `cpus: "0.5"` |
| `.env` | Not read. Variables must be in the shell |
| `profiles`, `extends`, `include` | Not known |

So the app must try again when the database is not there yet. This is right in any case, because nodes can fail at any time.

**Variables:** `docker stack deploy` puts in what your shell has:

```bash
set -a; . ./prod.env; set +a
TAG=1.4.3 docker stack deploy -c stack.yml --detach=false shop
```

A missing variable becomes **empty text**, without an error. Make it stop with `${TAG:?TAG is not set}`.

**Two files:** `-c stack.yml -c stack.prod.yml`. The second one wins.

## From a pipeline

[pipeline.md](pipeline.md): GitHub Actions and GitLab, with a script that notices when Swarm went back to the old version. `docker stack deploy --detach=false` alone ends **without an error** in this case.
