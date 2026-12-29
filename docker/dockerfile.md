# Dockerfile

[Back to Docker](README.md)

## Instructions

| Instruction | Does |
|---|---|
| `FROM image AS name` | Base image. Starts a new stage |
| `WORKDIR /app` | Sets the folder, creates it if needed |
| `COPY --chown=10001:10001 src dst` | Copies files from the build context |
| `RUN command` | Runs at **build** time, creates a layer |
| `ENV KEY=value` | Variable at build time and at run time |
| `ARG KEY=default` | Variable at build time only |
| `USER 10001` | The user for the steps after it, and for the container |
| `EXPOSE 8080` | Documentation only. Publishes nothing |
| `HEALTHCHECK CMD ...` | How Docker checks the app |
| `ENTRYPOINT ["app"]` | The program |
| `CMD ["--port","8080"]` | Default arguments, or the default command |

| Choice | Rule |
|---|---|
| `COPY` or `ADD` | `COPY`. `ADD` also unpacks archives and downloads URLs |
| `ARG` or `ENV` | Neither for secrets. Both can be read from the image |
| `CMD` or `ENTRYPOINT` | `ENTRYPOINT` for the program, `CMD` for arguments people may replace |

```bash
docker run IMAGE other-args            # replaces CMD
docker run --entrypoint sh -it IMAGE   # replaces ENTRYPOINT
```

## Exec form, or signals are lost

| Written as | Process 1 is | On `docker stop` |
|---|---|---|
| `CMD ["node","server.js"]` | `node` | Gets SIGTERM, shuts down cleanly |
| `CMD node server.js` | may be `/bin/sh` | The app may never see SIGTERM. Killed after 10 seconds |

If you need a start script, end it with `exec`, so the app replaces the shell:

```bash
#!/bin/sh
set -eu
./prepare-config
exec "$@"
```

If the app starts child processes and does not clean them up, use `docker run --init`.

## Layer cache

Docker reuses a layer until something in it changes. After that, every later layer is rebuilt. Order the steps from rarely changed to often changed.

```dockerfile
# Slow: any code change reinstalls everything
COPY . .
RUN npm ci

# Fast: reinstalls only when the lock file changes
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
```

Keep the package manager cache between builds, without adding it to the image:

```dockerfile
RUN --mount=type=cache,target=/root/.npm npm ci
RUN --mount=type=cache,target=/root/.m2 ./mvnw -B -ntp package
RUN --mount=type=cache,target=/root/.cache/pip pip install -r requirements.txt
```

Install and clean up in **one** `RUN`. A file deleted in a later layer still takes space:

```dockerfile
RUN apt-get update \
 && apt-get install -y --no-install-recommends ca-certificates curl \
 && rm -rf /var/lib/apt/lists/*
```

## Multi-stage: Node.js

```dockerfile
# syntax=docker/dockerfile:1
FROM node:24-slim AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev

FROM node:24-slim AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:24-slim
ENV NODE_ENV=production
WORKDIR /app
COPY --from=deps  /app/node_modules ./node_modules
COPY --from=build /app/dist ./dist
# 1000 is the node user in this image
USER 1000
EXPOSE 8080
CMD ["node", "dist/server.js"]
```

## Multi-stage: Java

```dockerfile
# syntax=docker/dockerfile:1
FROM eclipse-temurin:21-jdk AS build
WORKDIR /src
COPY .mvn .mvn
COPY mvnw pom.xml ./
RUN --mount=type=cache,target=/root/.m2 ./mvnw -B -ntp dependency:go-offline
COPY src src
RUN --mount=type=cache,target=/root/.m2 ./mvnw -B -ntp package -DskipTests

FROM eclipse-temurin:21-jre
RUN useradd --uid 10001 --no-create-home app
WORKDIR /app
COPY --from=build /src/target/*.jar app.jar
USER 10001
EXPOSE 8080
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75", "-jar", "app.jar"]
```

`MaxRAMPercentage` sizes the heap from the container limit. The default is only 25%.

Python and .NET versions are in [python.md](../build-tools/python.md#in-a-container) and [dotnet.md](../build-tools/dotnet.md#in-a-container).

## .dockerignore

```text
.git
.env
*.pem
*.key
node_modules
target
.venv
dist
Dockerfile
```

It keeps secrets out, makes the context small, and avoids needless rebuilds.

## Base image

| Type | Shell | Good for |
|---|---|---|
| Full (`node:24`) | yes | Build stages |
| Slim (`node:24-slim`) | yes | A safe default for running |
| Alpine | yes | Small. Uses musl, so some native packages fail |
| Distroless, hardened | no | Smallest attack surface. Debug from another container |
| `scratch` | no | Static binaries (Go, Rust) |

Pin the digest so the base cannot change under you, and let Dependabot or Renovate update it:

```dockerfile
FROM node:24-slim@sha256:DIGEST
```

```bash
docker buildx imagetools inspect node:24-slim     # shows the digest and the platforms
```

## Secrets during the build

`ARG`, `ENV` and `COPY` leave the secret in the image. Anyone who pulls it can read it. Use a secret mount:

```dockerfile
RUN --mount=type=secret,id=npm_token,env=NPM_TOKEN npm ci
```

```bash
docker build --secret id=npm_token,env=NPM_TOKEN -t app .   # from a variable
docker build --secret id=npmrc,src=$HOME/.npmrc -t app .    # from a file
docker build --ssh default -t app .                         # private Git repos, with RUN --mount=type=ssh
```

Check an image for leaks:

```bash
docker history --no-trunc IMAGE
trivy image --scanners secret IMAGE
```

## Build commands

| Command | Use |
|---|---|
| `docker build -t app:$(git rev-parse --short HEAD) .` | Build, tagged with the commit |
| `docker build -f docker/Dockerfile -t app .` | Another Dockerfile |
| `docker build --target build -t app:build .` | Stop at one stage |
| `docker build --no-cache --pull -t app .` | Ignore the cache, get the newest base |
| `docker build --progress=plain -t app .` | Full log output |
| `docker build --check .` | Lint the Dockerfile without building |
| `hadolint Dockerfile` | Lint against more rules |

## Several platforms

`exec format error` means the image was built for another CPU, often an Arm Mac image on an amd64 server.

```bash
docker build --platform linux/amd64 -t app .                         # one platform
docker buildx create --name multi --use                              # once
docker buildx build --platform linux/amd64,linux/arm64 -t REGISTRY/app:1.4.2 --push .
```

## Build inside CI

| Way | Risk |
|---|---|
| Mount `/var/run/docker.sock` | The job gets **root on the host**. Avoid |
| Docker-in-Docker | Needs a privileged container |
| BuildKit rootless, Buildah | No root needed. **Best on shared or Kubernetes runners** |
| GitHub-hosted runner | A new virtual machine for each job. Fine as it is |

Kaniko was archived by Google in June 2025. Move existing jobs to BuildKit or Buildah.

Keep the layer cache between CI runs:

```bash
docker buildx build \
  --cache-from type=registry,ref=REGISTRY/app:buildcache \
  --cache-to   type=registry,ref=REGISTRY/app:buildcache,mode=max \
  -t REGISTRY/app:1.4.2 --push .
```
