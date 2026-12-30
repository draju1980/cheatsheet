# Swarm storage

[Back to Swarm](README.md)

**A volume belongs to one node.** When a task starts on another node, it gets a **new, empty** volume with the same name, and there is no error. The database looks empty.

## What to choose

| Way | Good for | Not for |
|---|---|---|
| Data outside: a managed database, S3 | **The best way** | |
| Fix the service to one node | Databases of small systems | When the node is down, so is the service |
| The database copies itself (PostgreSQL with Patroni, Galera, Redis Sentinel) | Important databases | Needs knowledge |
| NFS | Uploads, shared files | Databases |
| Ceph, GlusterFS | Many shared files | Small teams. It is a second cluster to run |
| Volume plugins, CSI (`docker volume create --type`) | Disks that move with the task | CSI in Swarm has few users. Test it very well |

## Fix it to one node

```bash
docker node update --label-add db=true worker-1
```

```yaml
services:
  db:
    image: postgres:18-alpine
    volumes:
      - db:/var/lib/postgresql
    deploy:
      replicas: 1
      placement:
        constraints: [node.labels.db == true]
      update_config:
        order: stop-first
volumes:
  db:
```

- Only **one** node may have the label.
- `stop-first`, otherwise two databases use the same files for a short time, and break them.
- Never more than one replica on the same volume.
- Backup every day, to another server. The node can burn.

## Shared files with NFS

The server:

```bash
sudo apt-get install -y nfs-kernel-server
sudo install -d -o 10001 -g 10001 /export/uploads                  # the user of the app
echo '/export/uploads 10.0.0.0/24(rw,sync,no_subtree_check)' | sudo tee /etc/exports.d/uploads.exports
sudo exportfs -ra && sudo exportfs -v
```

NFS has no login and no encryption by itself. Allow only the addresses of your nodes, port 2049, in a private network. Root of a container becomes `nobody` on the server, so run the app as the user that owns the folder. Do not set `no_root_squash`.

Try it on a node first: `sudo mount -t nfs4 10.0.0.5:/export/uploads /mnt`

The stack:

```yaml
services:
  web:
    image: registry.example.com/shop/web:1.4.2
    volumes:
      - uploads:/app/uploads
volumes:
  uploads:
    driver: local
    driver_opts:
      type: nfs
      o: "addr=10.0.0.5,rw,nfsvers=4.1,hard,timeo=600"
      device: ":/export/uploads"
```

- Each node needs the NFS client: `nfs-common` or `nfs-utils`.
- A volume that exists already is **not** changed when you change the file. Remove it on each node first: `docker volume rm shop_uploads`. The files on the NFS server stay.
- The NFS server is now the one thing that must not fail. With `hard`, apps **wait** until it is back. This is safe for the data.
- `failed to chown ... operation not permitted` at the first start: Docker tries to copy files of the image into the empty volume. Switch it off with `volume: {nocopy: true}` in the long form of the mount.
- Is it really NFS? `mount | grep nfs4` on the node.

## Bind mounts

The path must be there on **every** node where the task can run. If not: `invalid mount config for type "bind": bind source path does not exist`, and the task is tried again and again. For config files use [configs](secrets-configs.md).

## Backup

```bash
NODE=$(docker service ps shop_db --filter desired-state=running --format '{{.Node}}')
echo "$NODE"
# on this node:
docker exec "$(docker ps -q -f name=shop_db)" pg_dump -U shop -Fc shop > "shop-$(date +%F).dump"
```

Find volumes on all nodes. `docker volume ls` shows only this one:

```bash
for n in $(docker node ls --format '{{.Hostname}}'); do
  echo "== $n"; ssh "$n" docker volume ls -q
done
```
