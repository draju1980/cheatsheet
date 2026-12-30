# Falco

[Back to DevSecOps](README.md)

Watches what containers and servers **really do**, through the kernel. Scanners look before the start. Falco tells you that somebody opened a shell in a production pod just now.

## Install

```bash
helm repo add falcosecurity https://falcosecurity.github.io/charts
helm upgrade --install falco falcosecurity/falco -n falco --create-namespace \
  --version CHART_VERSION \
  --set driver.kind=modern_ebpf --set tty=true \
  --set falcosidekick.enabled=true
```

It needs strong rights on each node, so its namespace is `privileged`. Give few people access to it.

## Test it

```bash
kubectl run t --rm -it --restart=Never --image=busybox:1.37 -- sh -c 'cat /etc/shadow'
kubectl logs -n falco -l app.kubernetes.io/name=falco -c falco --since=2m | grep -i sensitive
```

## Good first rules

| Event | May mean |
|---|---|
| Shell in a container | Someone works by hand, or an attacker |
| Read of `/etc/shadow` or a service account token by an odd program | Looks for credentials |
| Package manager runs in a container | Installs tools |
| Write below `/usr/bin` or `/etc` | Changes the system |
| Connection to a mining pool, or an unknown address | Mining, data goes out |
| New program that was not in the image | **Very strong sign.** Rule "Drop and execute new binary in container" |
| Container starts as privileged | Way out to the node |

## Your own rules

```yaml
- list: shop_images
  items: [registry.example.com/shop-api, registry.example.com/shop-web]

- macro: shop_container
  condition: (container.image.repository in (shop_images))

- rule: Shell in shop container
  desc: Nobody should open a shell in these containers
  condition: spawned_process and shop_container and proc.name in (sh, bash, dash, ash, zsh)
  output: >-
    Shell in shop container (user=%user.name cmd=%proc.cmdline parent=%proc.pname
    pod=%k8s.pod.name ns=%k8s.ns.name image=%container.image.repository)
  priority: WARNING
  tags: [shop, mitre_execution]
```

Switch off or change a rule from the standard set, without copying it:

```yaml
- rule: Terminal shell in container
  condition: and not k8s.ns.name in (dev, sandbox)
  override:
    condition: append

- rule: Contact K8S API Server From Container
  enabled: false
  override:
    enabled: replace
```

| Command | Use |
|---|---|
| `falco --validate rules.yaml` | Check a file. Put it in CI |
| `falco --list` | All fields |
| `falco -L` | All rules with description |

## Make it useful

1. First week: only write to the log. See what is normal.
2. Add exceptions for backup tools, CI and your own agents.
3. Send `WARNING` and above to your SIEM, and `CRITICAL` to the person on call.
4. Every message needs an answer to "what do I do now?": [incident-response.md](incident-response.md).

An alert that comes every day will be ignored on the day that counts.

## Alternatives

| Tool | Difference |
|---|---|
| Tetragon | From Cilium. Can also **stop** a process in the kernel |
| Tracee | From Aqua. Good for research |
| KubeArmor | Blocks with rules for each workload |
| GuardDuty, Defender for Containers | Managed, nothing to run |

Falco itself only reports. Falco Talon can react, for example with a network policy. Start with things that do no harm if the alarm was false.
