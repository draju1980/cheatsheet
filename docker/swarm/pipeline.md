# Deploy to Swarm from a pipeline

[Back to Swarm](README.md)

Git holds the stack file. The pipeline sends it to a manager over SSH, waits, and fails when Swarm goes back to the old version.

## 1. The server

On **one** manager, or behind a name that points to a healthy one:

```bash
sudo useradd --create-home --shell /bin/sh deploy
sudo usermod -aG docker deploy
ssh-keygen -t ed25519 -N '' -C ci-swarm -f ./ci-swarm          # on your machine
```

Put the public key into `/home/deploy/.ssh/authorized_keys`, with limits:

```text
restrict,command="docker system dial-stdio" ssh-ed25519 AAAA... ci-swarm
```

The key can now **only** talk to Docker. No shell, no port forwarding, no file copy. But remember: access to Docker on a manager is root on all nodes. So:

- Allow SSH only from the addresses of your runners, or use a runner inside the network.
- Keep the key in a protected environment with approval, not as a secret of the whole repository.
- Change it when somebody leaves.

## 2. The script

`deploy.sh`:

```bash
#!/usr/bin/env bash
# Deploy a stack, wait for it, and fail when a service was rolled back.
# Use: TAG=1.4.3 ./deploy.sh STACK FILE
set -euo pipefail

stack=${1:?stack name}
file=${2:?stack file}
: "${TAG:?TAG is not set}"
wait_seconds=${WAIT_SECONDS:-300}

docker stack config -c "$file" >/dev/null
docker stack deploy -c "$file" --with-registry-auth --prune --detach=true "$stack"

end=$((SECONDS + wait_seconds))
while :; do
  waiting=""
  while read -r name replicas; do
    state=$(docker service inspect -f '{{if .UpdateStatus}}{{.UpdateStatus.State}}{{end}}' "$name")
    case "$state" in
      rollback_* | paused)
        echo "FAILED: $name is $state" >&2
        docker service ps "$name" --no-trunc --format '{{.Name}} {{.CurrentState}} {{.Error}}' | head -5 >&2
        exit 1
        ;;
      updating) waiting="$waiting $name" ;;
    esac
    [ "${replicas%/*}" = "${replicas#*/}" ] || waiting="$waiting $name"
  done < <(docker stack services "$stack" --format '{{.Name}} {{.Replicas}}' | awk '{print $1, $2}')

  [ -z "$waiting" ] && break
  if [ "$SECONDS" -ge "$end" ]; then
    echo "FAILED: still waiting for:$waiting" >&2
    exit 1
  fi
  sleep 3
done
echo "OK: $stack runs with TAG=$TAG"
```

Why not just `docker stack deploy --detach=false`? When an update fails and Swarm goes back, that command still ends **without an error**. The pipeline would be green, with the old version running.

| Output | Means |
|---|---|
| `OK: shop runs with TAG=1.4.3` | All tasks are there, no update went back |
| `FAILED: shop_api is rollback_completed` | The new version did not get healthy. The old one runs |
| `FAILED: ... is paused` | `failure_action` is `pause`. It stopped in the middle, so **both** versions run. `docker service rollback NAME` |
| `FAILED: still waiting for: ...` | Not ready in time. Look at `docker service ps NAME --no-trunc` |

## 3. GitHub Actions

`.github/workflows/deploy.yml`:

```yaml
name: deploy
on:
  workflow_dispatch:
    inputs:
      tag:
        description: Image tag
        required: true
permissions:
  contents: read
concurrency: deploy-prod
jobs:
  deploy:
    runs-on: ubuntu-24.04
    environment: production
    timeout-minutes: 20
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - name: Deploy
        env:
          TAG: ${{ inputs.tag }}
          SSH_KEY: ${{ secrets.SWARM_SSH_KEY }}
          KNOWN_HOSTS: ${{ vars.SWARM_KNOWN_HOSTS }}
          DOCKER_HOST: ssh://deploy@manager-1.example.com
        run: |
          install -m 700 -d ~/.ssh
          printf '%s\n' "$KNOWN_HOSTS" > ~/.ssh/known_hosts
          eval "$(ssh-agent -s)" >/dev/null
          printf '%s\n' "$SSH_KEY" | ssh-add - 2>/dev/null
          bash ./deploy.sh shop stack.yml
```

- `KNOWN_HOSTS` is the line from `ssh-keyscan manager-1.example.com`, **compared** with the key on the server. Never use `StrictHostKeyChecking=no`.
- `concurrency` lets only one deploy run at a time. Two at once give `update out of sequence`.
- Private registry: log in on the runner before. `--with-registry-auth` gives this login to the nodes. It must live **longer than the deploy**: with a token of some minutes, a node that restarts a task later cannot pull the image.

## 4. GitLab CI

```yaml
deploy:
  image: docker:29-cli
  resource_group: production
  environment: production
  when: manual
  variables:
    DOCKER_HOST: ssh://deploy@manager-1.example.com
    TAG: $CI_COMMIT_SHORT_SHA
  before_script:
    - apk add --no-cache bash
    - install -m 700 -d ~/.ssh
    - cp "$SWARM_KNOWN_HOSTS" ~/.ssh/known_hosts
    - eval "$(ssh-agent -s)"
    - chmod 600 "$SWARM_SSH_KEY"
    - ssh-add "$SWARM_SSH_KEY"
  script:
    - bash ./deploy.sh shop stack.yml
```

`SWARM_KNOWN_HOSTS` and `SWARM_SSH_KEY` are variables of the type "File", protected.

## The other way: the server fetches

Then nobody from outside needs access. A systemd timer on a manager runs `git pull` and `deploy.sh`, or use a tool such as SwarmCD or Portainer with GitOps. Better for security, but you see errors later. So send a message when the script fails.

## Go back

Run the pipeline again with the old tag. `docker service rollback` is faster in an emergency, but Git then says something else. Bring Git in line the same day.

Database changes must work with the old version too: [deployments](../../cicd/deployments.md).
