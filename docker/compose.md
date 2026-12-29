# Docker Compose

[Back to Docker](README.md)

Runs several containers on **one** machine from one file. Good for development, tests and small servers.

## Commands

| Command | Use |
|---|---|
| `docker compose up -d` | Create and start everything |
| `docker compose up -d --build` | Rebuild images first |
| `docker compose up -d --wait` | Return when all health checks pass. Good for CI |
| `docker compose ps -a` | State and health |
| `docker compose logs -f --tail 50 api` | Follow one service |
| `docker compose exec api sh` | Shell in a running service |
| `docker compose run --rm api npm test` | One-off command in a new container |
| `docker compose pull && docker compose up -d` | Update to the newest images |
| `docker compose up -d api` | Apply a change to one service |
| `docker compose restart api` | Restart. Does **not** read changes in the file |
| `docker compose config` | Show the final file, with variables filled in. **Prints secrets** |
| `docker compose config -q` | Check the file only |
| `docker compose down` | Remove containers and networks. Named volumes stay |
| `docker compose down -v` | Also delete the volumes. **Destructive** |

## A complete example

```yaml
services:
  api:
    image: registry.example.com/api:${TAG:?set TAG}
    ports:
      - "127.0.0.1:8080:8080"
    environment:
      DB_HOST: db
      DB_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password
    depends_on:
      db:
        condition: service_healthy
      migrate:
        condition: service_completed_successfully
    restart: unless-stopped
    read_only: true
    tmpfs:
      - /tmp
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    mem_limit: 512m
    pids_limit: 200
    networks: [front, back]

  migrate:
    image: registry.example.com/api:${TAG:?set TAG}
    command: ["./migrate", "up"]
    environment:
      DB_HOST: db
      DB_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password
    depends_on:
      db:
        condition: service_healthy
    networks: [back]

  db:
    image: postgres:17
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password
    volumes:
      - db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 3s
      retries: 10
      start_period: 20s
    restart: unless-stopped
    networks: [back]

networks:
  front:
  back:
    internal: true

volumes:
  db-data:

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

What it shows:

- `${TAG:?set TAG}` stops with an error if the variable is missing.
- `db` publishes no port. Only containers on `back` can reach it, by the name `db`.
- `internal: true` gives that network no route to the internet.
- Secrets arrive as files in `/run/secrets/`, so they do not show in `docker inspect`. The app must support `_FILE` settings or read the file.
- Add `secrets/` and `.env` to `.gitignore`.

## Start order

| `depends_on` condition | Waits until |
|---|---|
| `service_started` (default) | The container has started. The app may not be ready |
| `service_healthy` | The health check passes |
| `service_completed_successfully` | It ended with exit code 0. For migrations |

This helps only at start. The app must still retry when the database restarts later.

## Several environments

```bash
docker compose -f compose.yaml -f compose.prod.yaml up -d     # the second file overrides the first
docker compose --profile debug up -d                          # also start services with profiles: [debug]
docker compose --env-file prod.env up -d
docker compose -p pr-123 up -d                                # separate project, own names and volumes
```

`compose.override.yaml` is read automatically if it exists. Keep development-only settings there.

## Common mistakes

| Mistake | Result |
|---|---|
| Using `localhost` to reach another service | Connects to itself. Use the service name |
| Using the published port between services | Use the container port: `db:5432`, whatever `ports:` says |
| Changing `POSTGRES_PASSWORD` later | No effect. It is read only when the volume is empty |
| `docker compose restart` after an edit | Change is ignored. Use `up -d` |
| Mounting `.:/app` over the image | Hides `node_modules` from the image. Add a volume for `/app/node_modules` |
