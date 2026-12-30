# Images and registries

[Back to Docker](README.md)

How to **write** an image: [dockerfile.md](dockerfile.md).

## Commands

| Command | Use |
|---|---|
| `docker images` | List |
| `docker pull IMAGE` | Download |
| `docker tag app:1.4.2 REGISTRY/app:1.4.2` | Add a name |
| `docker push REGISTRY/app:1.4.2` | Upload |
| `docker history IMAGE` | Size of each layer |
| `docker image inspect IMAGE` | Settings, layers, platform |
| `docker save app:1.4.2 \| gzip > app.tgz` | Export for a machine without a network |
| `docker load -i app.tgz` | Import |
| `docker rmi IMAGE` | Delete |
| `docker run --rm --mount type=image,src=IMAGE,dst=/img alpine:3 ls /img` | Look into an image without starting it |

## Names

```text
registry.example.com/shop/api:1.4.2@sha256:9f86d0...
registry             / path  :tag  @digest
```

Without a registry it means Docker Hub: `nginx` is `docker.io/library/nginx`.

## Tags and digests

| | Tag `app:1.4.2` | Digest `app@sha256:...` |
|---|---|---|
| Can point to another image later | yes | never |
| Use for | People, finding a release | Deploying, signing, proving what ran |

```bash
docker inspect -f '{{index .RepoDigests 0}}' REGISTRY/app:1.4.2            # after a push or pull
docker buildx imagetools inspect REGISTRY/app:1.4.2 --format '{{.Manifest.Digest}}'
docker buildx imagetools create -t REGISTRY/app:prod REGISTRY/app@sha256:DIGEST   # new tag, without a pull
```

Tag every build with the commit SHA. Add a version tag for releases. Turn on immutable tags in the registry.

## Registry login

```bash
printf '%s' "$REGISTRY_TOKEN" | docker login REGISTRY -u USER --password-stdin
docker logout REGISTRY
```

| Registry | Login |
|---|---|
| ECR | `aws ecr get-login-password --region R \| docker login --username AWS --password-stdin ACCOUNT.dkr.ecr.R.amazonaws.com`. Lasts 12 hours |
| Azure | `az acr login -n NAME` |
| Google Cloud | `gcloud auth configure-docker europe-west1-docker.pkg.dev` |
| GitHub | `ghcr.io`, with a token that has `read:packages` |

Without a credential helper, `~/.docker/config.json` holds the password in base64, which is **not encryption**.

## Registries without a good certificate

Put the CA into `/etc/docker/certs.d/REGISTRY:PORT/ca.crt`. No restart needed. `insecure-registries` switches the check off, so use it only for tests.

Since 29.10, a registry on `localhost` is no longer always taken as insecure when `insecure-registries` is set. Do pushes to `127.0.0.1:5000` fail after an upgrade? Add `127.0.0.0/8` to the list.

## Docker Hub limits

`toomanyrequests` means that there were too many pulls. Log in, or use a mirror in front: [Nexus](../cicd/nexus.md#docker), or `registry-mirrors` in [daemon.md](daemon.md). In CI this also protects you from an outage.

## Clean up

| Command | Deletes |
|---|---|
| `docker system df -v` | Nothing. Shows what uses space |
| `docker container prune` | Stopped containers. **Destructive** |
| `docker image prune` | Images with no name |
| `docker image prune -a --filter "until=168h"` | All unused images older than 7 days |
| `docker builder prune --max-used-space 10GB` | Build cache above 10 GB |
| `docker system prune` | Stopped containers, unused networks, unnamed images, build cache. **Destructive** |

Volumes: [storage.md](storage.md#volumes). `until` counts from the day the image was **built**, not pulled.
