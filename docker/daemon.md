# The Docker engine

[Back to Docker](README.md)

## A good daemon.json

`/etc/docker/daemon.json` on a server:

```json
{
  "log-driver": "local",
  "log-opts": { "max-size": "20m", "max-file": "5" },
  "live-restore": true,
  "no-new-privileges": true,
  "icc": false,
  "userland-proxy": false,
  "default-address-pools": [{ "base": "10.200.0.0/16", "size": 24 }],
  "default-ulimits": { "nofile": { "Name": "nofile", "Soft": 65536, "Hard": 65536 } },
  "builder": { "gc": { "enabled": true, "defaultKeepStorage": "20GB" } },
  "metrics-addr": "127.0.0.1:9323"
}
```

| Setting | Why |
|---|---|
| `log-driver: local` | Limits and compresses logs. The default `json-file` has **no limit** and fills the disk |
| `live-restore` | Containers keep running while Docker restarts or is updated. **Not possible with Swarm** |
| `no-new-privileges` | No container can get more rights with `sudo` or setuid programs |
| `icc: false` | Containers on the **default** bridge cannot talk to each other. Own networks are not affected |
| `default-address-pools` | Docker uses `172.17.0.0/16` and more. This often collides with a company VPN |
| `metrics-addr` | For Prometheus. Keep it on localhost, it has no login |

Others:

| Setting | Use |
|---|---|
| `data-root` | [Another disk](storage.md#move-docker-to-another-disk) |
| `registry-mirrors` | A cache for Docker Hub |
| `proxies` | `http-proxy`, `https-proxy`, `no-proxy` for pulls |
| `dns` | When containers cannot resolve company names |
| `userns-remap: "default"` | Root in the container is a normal user on the host. Strong, but volumes get other owners, and all images must be pulled again |
| `ip: "127.0.0.1"` | `-p 8080:80` is then only local by default. Not for Swarm |

## Apply it

```bash
sudo dockerd --validate --config-file /etc/docker/daemon.json
sudo systemctl reload docker           # enough for live-restore, labels, mirrors, insecure-registries
sudo systemctl restart docker          # for the rest. Stops containers, unless live-restore was already on
docker info
```

- Existing containers keep their old log settings and limits. Create them again.
- `unable to configure the Docker daemon ... the following directives are specified both as a flag and in the configuration file`: the systemd unit sets the same thing. Change it with `sudo systemctl edit docker`.

## Logs

| Driver | Use |
|---|---|
| `local` | One server. `docker logs` works |
| `json-file` | Default. Set `max-size`. Needed by agents that read the files |
| `journald` | Everything in `journalctl CONTAINER_NAME=web` |
| `fluentd`, `gelf`, `syslog`, `awslogs`, `gcplogs` | Straight to a log server |

With a driver that sends logs away, add `"mode": "non-blocking"` and `"max-buffer-size": "4m"` to `log-opts`. Otherwise **the app stops** when the log server is slow. The price: some lines can be lost.

## Restart and look

| Command | Use |
|---|---|
| `systemctl status docker containerd` | Both must run |
| `journalctl -u docker --since '1 hour ago' -p warning` | Its log |
| `docker info` | Versions, drivers, warnings at the end |
| `docker version` | Client **and** server |
| `docker events --since 1h --until 0s` | What happened |

## Upgrade

1. Read the release notes. Look for "breaking".
2. Backup of volumes and `daemon.json`.
3. Test server first.
4. `sudo apt-get update && sudo apt-get install --only-upgrade docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`
5. `docker version`, `docker ps`, look at the apps.

Hold the version, so that it does not restart at night: `sudo apt-mark hold docker-ce containerd.io`. **Then you must patch by hand.** runc and containerd get security fixes that matter.

## Firewall

Docker writes its own rules, so published ports go **around** `ufw` and `firewalld`. Put your rules into the chain `DOCKER-USER`:

```bash
sudo iptables -I DOCKER-USER -i eth0 -p tcp -m conntrack --ctorigdstport 8080 ! -s 10.0.0.0/8 -j DROP
sudo iptables -L DOCKER-USER -nv
```

- Inside this chain the port is already changed to that of the container. `--ctorigdstport` is the one on the host.
- The rule is gone after a reboot. Save it with `iptables-persistent` or a systemd unit.
- With `"firewall-backend": "nftables"` there is **no** `DOCKER-USER` chain. Write your own nftables table. For Swarm nodes this is still experimental (since 29.10).
- The simplest protection: `-p 127.0.0.1:8080:80`, and a web server in front.

## Another machine

```bash
docker context create prod --docker "host=ssh://deploy@server"
docker --context prod ps
docker context use default
```

SSH is the easy and safe way. **Never open port 2375.** It has no login, and gives root to everybody. Is it open? `ss -tlnp | grep -E ':237[56]'`.

## Without root

```bash
dockerd-rootless-setuptool.sh install
docker context use rootless
```

A break-out then lands in a normal user account. Limits: ports below 1024 need a setting, networking is slower, and overlay networks do not work.
