# Docker storage and disk

[Back to Docker](README.md)

## Three ways to keep data

| Type | Written as | Use for |
|---|---|---|
| Volume | `-v data:/path` | Databases and anything you must keep. Docker looks after the folder |
| Bind mount | `-v /host/path:/path` | Source code in development, config files |
| tmpfs | `--tmpfs /tmp` | Temporary files and secrets. In memory, gone after a stop |

Everything else goes into the container's own layer, and is **lost** with `docker rm`.

`--mount` is longer, but clearer, and it stops when the host path is wrong:

```bash
docker run --mount type=volume,src=data,dst=/var/lib/app IMAGE
docker run --mount type=bind,src=/etc/app.conf,dst=/etc/app.conf,readonly IMAGE
docker run --mount type=tmpfs,dst=/tmp,tmpfs-size=64m,tmpfs-mode=1777 IMAGE
docker run --mount type=volume,src=data,dst=/uploads,volume-subpath=uploads,ro IMAGE     # one folder of a volume
```

| | `-v /nope:/x` | `--mount type=bind,src=/nope,dst=/x` |
|---|---|---|
| Host path is missing | Makes an **empty folder**, owned by root | Error. Better |

A new, empty **volume** is filled with the files that the image has at that path. A bind mount **hides** them.

## Volumes

| Command | Use |
|---|---|
| `docker volume create data` | Create |
| `docker volume ls` | List |
| `docker volume ls -f dangling=true` | Not used by any container |
| `docker volume inspect data` | Where is it on the host? |
| `docker system df -v` | Size of each volume, image and container |
| `docker ps -a --filter volume=data` | Who uses it? |
| `docker volume rm data` | **Destructive** |
| `docker volume prune` | Unused volumes **without a name**. **Destructive** |
| `docker volume prune -a` | **All** unused volumes, also with a name. **Destructive** |

A database volume counts as unused while its container is removed.

### On a network drive

```bash
docker volume create --driver local \
  --opt type=nfs --opt o=addr=10.0.0.5,rw,nfsvers=4.1 --opt device=:/export/data nfsdata
```

Docker connects only when a container starts, so a wrong address shows up then. NFS is fine for uploads. Do not put a database on it, unless the vendor supports it.

## Back up, restore, copy

Stop the app first, so that the files fit together. For databases use their own tool, such as `pg_dump`.

```bash
docker run --rm -v data:/data:ro -v "$PWD:/backup" alpine:3 tar czf /backup/data.tgz -C /data .
docker run --rm -v data:/data    -v "$PWD:/backup" alpine:3 tar xzf /backup/data.tgz -C /data
docker run --rm -v data:/from:ro -v data2:/to alpine:3 cp -a /from/. /to/                       # copy, also to "rename"
docker run --rm -v data:/d:ro alpine:3 tar cz -C /d . | ssh HOST 'docker run --rm -i -v data:/d alpine:3 tar xz -C /d'
```

## Permission denied

The owner of the files is a **number**. It must be the number that the container runs as.

```bash
docker run --rm --entrypoint id IMAGE                           # which user?
docker run --rm -v data:/data alpine:3 ls -ln /data             # which owner?
docker run --rm -v data:/data alpine:3 chown -R 10001:10001 /data
```

| Case | Fix |
|---|---|
| SELinux (RHEL, Fedora) | `-v /host/path:/path:Z` for one container, `:z` when shared. **Never** on `/home`, `/etc` or `/`: it changes the labels of all files |
| Files in your project belong to root | `--user "$(id -u):$(id -g)"` |
| Read-only root file system | `--tmpfs /tmp`, and a volume for the rest |

## Where is it on the disk?

| Path | Holds |
|---|---|
| `/var/lib/docker/volumes/` | Volumes |
| `/var/lib/docker/containers/ID/` | Logs and settings of containers |
| `/var/lib/containerd/` | **Images and container layers** on new installations of Docker 29 and later |
| `/var/lib/docker/overlay2/` | Images and layers on older installations, also after an upgrade to 29 |
| `/var/lib/docker/buildkit/` | Build cache |

```bash
docker info -f '{{.Driver}} {{.DockerRootDir}}'
sudo du -xsh /var/lib/docker /var/lib/containerd 2>/dev/null
```

| `Driver` says | You have |
|---|---|
| `overlayfs` | The containerd image store. The default for new installations since 29 |
| `overlay2` | The older one. Still works |

Older guides look only at `/var/lib/docker`. On a new server, the disk can be full while that folder is small.

Changing between the two hides the images of the other one. They are not deleted, but they use space and must be pulled or built again.

## Move Docker to another disk

Plan a stop of all containers.

```bash
docker info -f '{{.DockerRootDir}}'
sudo systemctl stop docker docker.socket containerd
sudo rsync -aHAXS --numeric-ids /var/lib/docker/ /data/docker/
sudo rsync -aHAXS --numeric-ids /var/lib/containerd/ /data/containerd/
```

1. In `/etc/docker/daemon.json`: `"data-root": "/data/docker"`
2. In `/etc/containerd/config.toml`, on the top level: `root = "/data/containerd"`. **Without this, the images stay on the old disk.**
3. `sudo systemctl start containerd docker`
4. Check: `docker info -f '{{.DockerRootDir}}'`, `docker images`, `docker volume ls`, and that the apps work.
5. Rename the old folders, wait some days, then delete them.

Did you forget step 2? Then `docker images` is empty, and old containers do not start: `RWLayer of container ... is unexpectedly nil`. Nothing is lost. Correct the path and start again.

Easier for a new server: mount the disk on `/var/lib/docker` and `/var/lib/containerd` **before** you install Docker.

`data-root` must be a local disk with ext4 or XFS (`ftype=1`). Not NFS.

## Limit how much a container can write

| Way | Works with |
|---|---|
| `--read-only`, with `--tmpfs` and volumes | Everything. **The best way** |
| `--tmpfs /tmp:size=64m` | Everything |
| A separate disk or LVM volume, as a bind mount | Everything |
| `--storage-opt size=10G` | Only `overlay2` on XFS mounted with `pquota` |

With the containerd image store, `--storage-opt size` is accepted **without an error and does nothing**. Check it: `docker run --rm --storage-opt size=1G alpine:3 df -h /`.

Volumes have no size limit at all.

## Slow disk

```bash
docker stats --no-stream --format 'table {{.Name}}\t{{.BlockIO}}'
iostat -xz 2 5                                          # on the host
```

- Heavy writing in the container layer is slow. Put it into a volume.
- On a Mac, bind mounts are slower than volumes. Keep `node_modules` in a volume.
- Limit one container: [resources.md](resources.md#disk-speed).

## Disk full

[Runbook](troubleshooting.md#runbook-disk-full). What to delete safely: [images.md](images.md#clean-up).

A cron job for build servers:

```bash
docker image prune -af --filter 'until=168h'
docker builder prune -af --max-used-space 20GB
```

Never put `docker system prune --volumes` or `docker volume prune -a` into a cron job.
