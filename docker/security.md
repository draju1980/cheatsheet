# Docker security

[Back to Docker](README.md)

## Order of work

1. Do not run as root.
2. Never mount the Docker socket or use `--privileged`.
3. Make the image small, and scan it before the push.
4. Drop all capabilities, make the filesystem read only.
5. Set limits.
6. Sign the image, deploy it by digest.

## Hardened run

```bash
docker run -d --name api \
  --user 10001:10001 \
  --read-only --tmpfs /tmp:rw,noexec,nosuid,size=64m \
  --cap-drop ALL \
  --security-opt no-new-privileges \
  --memory 512m --memory-swap 512m --cpus 1 --pids-limit 200 \
  -p 127.0.0.1:8080:8080 \
  REGISTRY/api@sha256:DIGEST
```

| Flag | Stops |
|---|---|
| `--user 10001:10001` | A break-out landing as root on the host |
| `--read-only` | An attacker writing tools or changing the app |
| `--cap-drop ALL` | Root-like kernel rights. Add back one if needed: `--cap-add NET_BIND_SERVICE` |
| `--security-opt no-new-privileges` | Gaining rights through setuid programs |
| `--memory`, `--pids-limit` | One container taking the host down |
| `-p 127.0.0.1:...` | Exposure to the network |

Docker also applies a default seccomp profile, which blocks dangerous system calls. Never use `seccomp=unconfined` to make an error go away.

The same settings in Kubernetes:

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 10001
  readOnlyRootFilesystem: true
  allowPrivilegeEscalation: false
  capabilities:
    drop: ["ALL"]
  seccompProfile:
    type: RuntimeDefault
```

## Never do this

| Setting | Why |
|---|---|
| `-v /var/run/docker.sock:/var/run/docker.sock` | Full control of Docker, which is root on the host. `:ro` does **not** help |
| `--privileged` | Turns off nearly all isolation |
| `--network host`, `--pid host` | Removes that part of the isolation |
| `-v /:/host` | The whole host disk |
| Docker API on TCP 2375 | Root for anyone who can reach the port. Attackers scan for it |
| Adding users to the `docker` group freely | The same as giving them `sudo` |

If a tool needs the socket, put a socket proxy in front that allows only the calls it needs. Or run Docker in rootless mode.

## Image checklist

| Check | How |
|---|---|
| Runs as non-root | `USER 10001`. Use a number, so Kubernetes can check `runAsNonRoot` |
| Small base | slim, distroless or a hardened image |
| No build tools inside | [Multi-stage build](dockerfile.md#multi-stage-nodejs) |
| Base pinned by digest | `FROM image@sha256:...`, updated by Dependabot or Renovate |
| No secrets | [Secret mounts](dockerfile.md#secrets-during-the-build), `.dockerignore` |
| App files not writable by the app | Copy them as root, run as another user |
| Rebuilt often | A weekly build picks up base image fixes, even with no code change |

## Check an image

```bash
hadolint Dockerfile                                              # lint the Dockerfile
trivy config Dockerfile                                          # misconfiguration
trivy image --severity CRITICAL,HIGH --ignore-unfixed --exit-code 1 IMAGE
trivy image --scanners secret IMAGE                              # secrets in layers
docker image inspect -f 'user={{.Config.User}}' IMAGE            # empty means root
docker history --no-trunc IMAGE                                  # secrets in build steps
```

More in [trivy.md](../devsecops/trivy.md).

## Check what is running

```bash
# Containers with risky settings
docker ps -q | xargs -r docker inspect -f \
  '{{.Name}} user={{.Config.User}} privileged={{.HostConfig.Privileged}} net={{.HostConfig.NetworkMode}} caps={{.HostConfig.CapAdd}}'

# Containers that mount the Docker socket
docker ps -q | xargs -r docker inspect -f '{{.Name}} {{range .Mounts}}{{.Source}} {{end}}' | grep docker.sock

# Ports open to every address
docker ps --format '{{.Names}} {{.Ports}}' | grep '0.0.0.0'
```

`docker-bench-security` checks a host against the CIS benchmark.

## Debug an image that has no shell

Do not add a shell to the image. Attach a second container:

```bash
docker run --rm -it --pid container:NAME --network container:NAME --cap-add SYS_PTRACE nicolaka/netshoot
# inside: ps aux, ss -tlnp, curl localhost:8080, ls /proc/1/root/

kubectl debug -it POD --image=busybox --target=CONTAINER     # the same in Kubernetes
```

## Runbook: container may be compromised

1. **Do not delete it.** The evidence goes with it.
2. Cut the network, keep the container:

   ```bash
   docker network disconnect NETWORK NAME
   ```

3. Save the evidence:

   ```bash
   docker logs NAME > NAME.log 2>&1
   docker inspect NAME > NAME.json
   docker top NAME > NAME.top
   docker diff NAME > NAME.diff
   docker export NAME -o NAME.tar
   ```

4. Freeze it: `docker pause NAME`.
5. Rotate every secret that container could read.
6. Check the host too, if it was privileged, ran as root or had the socket.
7. Find the way in, fix the image, deploy a new one from the pipeline.
