# CPU, memory and other limits

[Back to Docker](README.md)

**There are no limits by default.** One container can take the whole server.

## What to set

```bash
docker run -d --name api \
  --memory 512m --memory-swap 512m --memory-reservation 384m \
  --cpus 1.5 --pids-limit 200 \
  --ulimit nofile=65536:65536 --shm-size 128m \
  IMAGE
```

| Flag | When the limit is reached |
|---|---|
| `--memory 512m` | The kernel kills the process. Exit code 137 |
| `--memory-swap 512m` | Memory **and** swap together. The same number as `--memory` means no swap. Not set means the same amount again as swap |
| `--memory-reservation 384m` | A wish, when the host has little memory. No guarantee |
| `--cpus 1.5` | The process gets slower. It is not killed |
| `--cpu-shares 512` | Weight. Counts **only** when the CPU is full. Default 1024 |
| `--cpuset-cpus 0-3` | Only these cores. For databases and work that must not be disturbed |
| `--pids-limit 200` | No new processes or threads. Stops fork bombs |
| `--ulimit nofile=65536:65536` | Open files and connections. `Too many open files` |
| `--shm-size 128m` | `/dev/shm`. Default is only 64 MB, too small for PostgreSQL, Chrome and PyTorch |

In Compose:

```yaml
services:
  api:
    image: registry.example.com/shop/api:1.4.2
    shm_size: 128m
    ulimits:
      nofile: 65536
    deploy:
      resources:
        limits:
          cpus: "1.5"
          memory: 512M
          pids: 200
        reservations:
          memory: 384M
```

## Look

| Command | Use |
|---|---|
| `docker stats --no-stream` | Now. With the limit |
| `docker top NAME -eo pid,pcpu,pmem,rss,args` | Which process? |
| `docker inspect -f '{{.HostConfig.Memory}} {{.HostConfig.NanoCpus}} {{.HostConfig.PidsLimit}}' NAME` | Limits. 0 means none |
| `docker update --memory 1g --memory-swap 1g NAME` | Change it while it runs |
| `docker events --since 24h --until 0s --filter event=oom` | Was somebody killed for memory? |

Containers **without** a memory limit:

```bash
docker ps -q | xargs -r docker inspect -f '{{if eq .HostConfig.Memory 0}}{{.Name}}{{end}}' | grep .
```

Is it being slowed down? In the container, with cgroup v2:

```bash
docker exec NAME cat /sys/fs/cgroup/cpu.stat               # nr_throttled grows? The CPU limit is too low
docker exec NAME cat /sys/fs/cgroup/memory.events           # oom_kill
docker exec NAME cat /sys/fs/cgroup/memory.max
docker exec NAME cat /sys/fs/cgroup/pids.current
```

## How much?

1. Run it under real load for some days, and look at the highest value.
2. Memory: that value plus 25 to 50 percent.
3. CPU: more freely. A short peak at start is normal.
4. The sum of all memory limits should stay below the memory of the host. Leave 1 to 2 GB for the system.

| Program | Tell it about the limit |
|---|---|
| Java | `-XX:MaxRAMPercentage=75`. Reads the container limit by itself |
| Node.js | `--max-old-space-size=384` for 512 MB |
| Go | `GOMEMLIMIT=450MiB`. Since Go 1.25, `GOMAXPROCS` follows the CPU limit |
| Python, nginx and others with workers | Set the number of workers. They often count the cores of the **host** |

`nproc` and `free` in a container show the host, apart from `--cpuset-cpus`.

## Disk speed

```bash
docker run -d --device-read-bps /dev/nvme0n1:50mb --device-write-bps /dev/nvme0n1:50mb \
  --device-write-iops /dev/nvme0n1:1000 IMAGE
```

Needs the real disk, not a partition. Good for backup jobs, so that they do not slow down the database.

## GPU

[gpu.md](gpu.md)

## Devices and kernel settings

| Flag | Use |
|---|---|
| `--device /dev/ttyUSB0` | One device. **Never** `--privileged` for this |
| `--sysctl net.core.somaxconn=4096` | Kernel setting of this container only |
| `--cap-add NET_ADMIN` | One right. See [security.md](security.md) |
| `--oom-score-adj -500` | The kernel kills others first. Only for something very important |

Settings such as `vm.max_map_count` (Elasticsearch) or `vm.overcommit_memory` (Redis) belong to the **host**: `/etc/sysctl.d/`.

## cgroup v2

```bash
docker info -f '{{.CgroupVersion}} {{.CgroupDriver}}'
```

It should say `2 systemd`. Docker calls version 1 outdated, and will drop it by May 2029 at the latest. If you see `1`, plan an upgrade of the operating system.

`WARNING: No swap limit support` in `docker info` is about version 1 too.
