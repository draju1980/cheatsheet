# Swarm security

[Back to Swarm](README.md)

## What is safe by itself, and what not

| Safe by default | **Not** safe by default |
|---|---|
| Control traffic uses TLS with certificates for both sides | Traffic between containers on different nodes: **not encrypted** |
| Certificates are new every 90 days | The Raft key lies on the disk, without autolock |
| Secrets are encrypted in the Raft data | There are no users and roles. Manager access is everything |

## Baseline

- [ ] Ports 2377, 7946, 4789 only between the nodes: [ports](README.md#ports-between-the-nodes)
- [ ] Autolock: decided, with the reasons [below](#autolock)
- [ ] Overlay networks with `encrypted`, database networks also `internal`
- [ ] Managers run no apps (`drain`)
- [ ] No service mounts the Docker socket. Exceptions go through a socket proxy
- [ ] Join tokens changed after setup
- [ ] `daemon.json` as below on each node
- [ ] Each service: `user`, `read_only`, `cap_drop`, limits, health check
- [ ] Only the proxy publishes ports
- [ ] Images from your registry, with digest, scanned: [images](../security.md)
- [ ] Few people have SSH to the managers, and it is logged

## Each node

`/etc/docker/daemon.json`:

```json
{
  "log-driver": "local",
  "log-opts": { "max-size": "20m", "max-file": "5" },
  "no-new-privileges": true,
  "icc": false,
  "live-restore": false
}
```

**`no-new-privileges` must be here**, because Swarm ignores `security_opt` in the stack file. Seccomp and AppArmor use the Docker default profile.

| Works in a stack file | Is ignored in a stack file |
|---|---|
| `user`, `read_only`, `cap_drop`, `cap_add`, `init`, `tmpfs`, `sysctls`, `ulimits`, limits | `security_opt`, `privileged`, `devices`, `userns_mode` |

At least nobody can start a `privileged` service. But a service can mount any path of the host, `/` too. So access to a manager is **root on all nodes**.

Look for services that do this:

```bash
docker service ls -q | xargs -r docker service inspect \
  | jq -r '.[] | .Spec.Name as $n | .Spec.TaskTemplate.ContainerSpec
      | (.Mounts[]? | select(.Type=="bind") | "\($n)\tmounts \(.Source)"),
        (.CapabilityAdd[]? | "\($n)\tcapability \(.)"),
        (select((.User // "")=="") | "\($n)\tno user set"),
        (select(.ReadOnly != true) | "\($n)\twritable root")'
```

## Autolock

Without autolock, a copy of a manager's disk is enough to read all secrets. With autolock, Docker needs a key after each restart.

```bash
docker swarm update --autolock=true           # prints the key. Save it now
docker swarm unlock-key                       # show it again, while a manager is unlocked
docker swarm unlock-key --rotate              # new key. Keep the old one for some minutes
docker swarm unlock                           # after a restart of a manager
```

After a restart, a manager says `Swarm is encrypted and needs to be unlocked`. This also happens after automatic updates at night, so plan it. **Have you lost the key, and no manager is unlocked? Then the Swarm state is lost.**

| Autolock | Good | Bad |
|---|---|---|
| On | A stolen disk or backup does not show the secrets | After each restart a person must unlock. When most managers are lost, one alone **cannot** be saved: [why](troubleshooting.md#with-autolock-on) |
| Off | Starts by itself. One manager is enough to go on | The key lies next to the data. Encrypt the disk (LUKS) and the backups |

Turn it on when others can reach the disks. For both ways: stack files in Git, and a restore that you have practised.

## Join tokens

Who has the token and can reach port 2377 can join. With the manager token they get **everything, with all secrets**.

```bash
docker swarm join-token --rotate manager
docker swarm join-token --rotate worker
```

Nodes that are already in stay in. Change the tokens after each setup, and when somebody leaves the team. A token in Git starts with `SWMTKN-1-`, and scanners such as [Gitleaks](../../git/security.md) can look for that.

## Certificates

| Command | Use |
|---|---|
| `docker info` | "CA Configuration" shows how long node certificates live |
| `docker swarm update --cert-expiry 720h` | Shorter: 30 days |
| `docker swarm ca --rotate` | A new CA. After an attack on a node |
| `docker swarm ca` | Show the CA certificate |

A node that was off for longer than its certificate lives cannot come back. Let it leave with `docker swarm leave --force`, and join again.

## Rights for people

Swarm has none. Ways around it:

- People do not log in to managers. A pipeline deploys from Git, with review.
- SSH with short-lived certificates, for few people.
- Portainer and similar tools give roles, but have full control themselves. Keep them patched and off the internet.
- Different Swarms for production and test.

Labels and networks do **not** separate teams that do not trust each other.

## Runbook: a node is compromised

1. **Was it a manager?** Then the attacker had all secrets and could control all nodes. Treat **all** nodes as compromised.
2. Take the node off the network, in the firewall. Do not switch it off, save memory and disk first: [incident response](../../devsecops/incident-response.md).
3. On a healthy manager:

   ```bash
   docker node demote NODE              # if it was a manager
   docker node rm --force NODE
   docker swarm join-token --rotate worker
   docker swarm join-token --rotate manager
   docker swarm ca --rotate
   docker swarm unlock-key --rotate
   ```

4. Which secrets were on it? Those of all services that ran there. **Change them at the source**, then in Swarm.
5. Look for services that nobody knows: `docker service ls`, and the check above. Compare with Git.
6. Build the node new. Do not clean it.
