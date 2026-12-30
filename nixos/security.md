# Security of Nix and NixOS

[Back to Nix and NixOS](README.md)

## What you get, and what not

| You get | You do **not** get |
|---|---|
| The system is in Git, with review | Updates. Without a new `flake.lock` nothing is patched |
| Store is read-only. Drift is hard | Protection against root. Root can change all |
| Every download has a hash | A check whether the source itself is good |
| Go back fast | Going back can bring an **old hole** back |
| Few services are on by default | Hardened services. You must do it |

## Baseline

- [ ] `flake.lock` updated each week, deployed, rebooted when needed
- [ ] A supported release: [README](README.md#versions)
- [ ] Nix itself is patched: see below
- [ ] SSH with keys only, no root login: [configuration.md](configuration.md#the-repository)
- [ ] `users.mutableUsers = false`
- [ ] `nix.settings.allowed-users = [ "@wheel" ]`, nobody extra in `trusted-users`
- [ ] No secret in the store: [secrets.md](secrets.md)
- [ ] Only signed paths, only known caches
- [ ] Firewall on, each open port has a reason
- [ ] Own services hardened: `systemd-analyze security`
- [ ] Logs go to another machine
- [ ] `/boot` protected: Secure Boot, disk encryption

## The Nix daemon

The daemon runs as root. Two settings decide who may talk to it:

| Setting | Means |
|---|---|
| `allowed-users` | May use the daemon. Default is `*`, so **everybody**. On a server: `[ "@wheel" ]` |
| `trusted-users` | May change caches and switch off checks. **This is the same as root** |

In 2026 there were several holes with which a normal user could become root through the daemon. Patched versions of October 2026: **2.35.3, 2.34.9, 2.31.6, 2.30.6, 2.28.8**, or newer. The lines 2.29, 2.32 and 2.33 get no more fixes.

```bash
nix --version
nix store info                   # version of the daemon, and "Trusted: 0" for normal users
nix config show | grep -E '^(allowed-users|trusted-users|require-sigs|sandbox|accept-flake-config) '
```

This also counts for laptops, CI runners and Macs where only Nix is installed. There, `nixos-rebuild` does not update it.

## Harden the system

```nix
{ pkgs, ... }:
{
  # Kernel
  boot.kernel.sysctl = {
    "kernel.kptr_restrict" = 2;
    "kernel.dmesg_restrict" = 1;
    "kernel.unprivileged_bpf_disabled" = 1;
    "net.core.bpf_jit_harden" = 2;
    "kernel.yama.ptrace_scope" = 2;
    "net.ipv4.conf.all.rp_filter" = 1;
    "net.ipv4.conf.all.accept_redirects" = 0;
    "net.ipv6.conf.all.accept_redirects" = 0;
    "net.ipv4.conf.all.send_redirects" = 0;
  };
  boot.blacklistedKernelModules = [
    "dccp"
    "sctp"
    "rds"
    "tipc"
  ];
  security.protectKernelImage = true; # no kexec, no hibernation

  # Rights
  security.sudo.enable = false;
  security.sudo-rs = {
    enable = true; # sudo written in Rust
    execWheelOnly = true;
    wheelNeedsPassword = false;
  };
  security.apparmor.enable = true;

  # Who did what?
  security.auditd.enable = true;
  security.audit = {
    enable = true;
    rules = [
      "-a always,exit -F arch=b64 -S execve -F euid=0 -F auid>=1000 -F auid!=4294967295 -k root-commands"
      "-w /etc/ssh -p wa -k ssh-config"
    ];
  };

  services.fail2ban.enable = true;
  environment.defaultPackages = [ ];
}
```

- Older guides use `profiles/hardened.nix` and `linuxPackages_hardened`. **Both are gone in 26.11.** Set what you need yourself, as above.
- Take care with `rp_filter = 1` on routers and with some VPNs.
- `security.lockKernelModules = true` is strong, but all modules must be loaded at boot. Test it.

Each service:

```bash
systemd-analyze security                        # list, high is bad
systemd-analyze security shop.service           # what to improve
```

The example in [configuration.md](configuration.md#your-own-module) has the usual settings. More on Linux itself: [linux/](../linux/README.md).

## Find known holes

Many scanners look for `dpkg` or `rpm`, find nothing here, and say "clean". Trivy is one of them. Use tools that know the store:

```bash
nix run nixpkgs#vulnix -- --system                        # the running system
nix run nixpkgs#vulnix -- --closure ./result              # a build, only what is needed to run
nix run nixpkgs#sbomnix -- .#shop                         # SBOM: sbom.cdx.json, sbom.spdx.json, sbom.csv
nix shell nixpkgs#sbomnix -c vulnxscan ./result           # several databases at once
```

- Give sbomnix the flake name, not `./result`. Only then the SBOM has licences and descriptions.
- vulnix compares names and versions. **Many results are wrong**, for example another product with the same name. It hides a CVE when a patch in Nixpkgs has the CVE number in its file name.
- Keep accepted findings in a file: `vulnix --system --whitelist vulnix.toml`. Give each an end date with `until`.
- The state of a CVE in Nixpkgs: `tracker.security.nixos.org`.
- An SBOM can be read by other tools, such as [Dependency-Track](../devsecops/supply-chain.md).

## Runbook: a new CVE

1. **Do we have it?** On each server:

   ```bash
   nix path-info -r /run/current-system | grep -i openssl
   nix why-depends /run/current-system /nix/store/HASH-openssl-3.6.0
   ```

2. **Is it fixed?** Look for the pull request in Nixpkgs, then whether it reached your branch: `nixpk.gs/pr-tracker.html`. Fixes for basic libraries can take **days**, because everything on top is built again.
3. **Fixed:** `nix flake update nixpkgs`, build, `nvd diff` shows the new version, deploy.
4. **Not in your branch yet, but urgent:** take this one package from unstable, or add the patch with an [overlay](language.md#change-a-package). For a library, everything that uses it is built again. For speed there is `system.replaceDependencies.replacements`: it puts the new library in without building all again. Use it only for a short time.
5. Is it only in one service? Switch it off or close the port until the fix is there.
6. Restart or reboot. `switch` restarts services that changed. Check for old libraries in memory:

   ```bash
   sudo grep -l 'openssl-3.6.0' /proc/[0-9]*/maps 2>/dev/null
   ```

7. Old generations still hold the hole. Delete them when the new system is good, so that nobody goes back to it.

## Supply chain

| Risk | Do |
|---|---|
| Flake input from an unknown person | It is code in your system. Read it, pin it, have few |
| `nix run github:SOMEBODY/x` | This is like `curl \| sh` |
| `nixConfig` in a flake asks for another cache | Say **no**. `accept-flake-config = false` |
| Name in the registry | `nixpkgs#x` goes through a global list. In CI use the lock file |
| Bad change in `flake.lock` in a pull request | Look at the owner and the repository in it, not only at the hash |
| Import from derivation runs builds while evaluating | `allow-import-from-derivation = false` in CI |
| Is the build really the same? | `nix build --rebuild` builds again and compares |

Nix also has no answer to a bad version upstream. A hash says "the same", not "good".

## Secure Boot and disks

- **Lanzaboote** signs the kernel and the initrd with your own keys. Make the keys with `sbctl create-keys`, look with `bootctl status`.
- Without Secure Boot, a person at the machine can choose an old generation or change the kernel line. Set `boot.loader.systemd-boot.editor = false`. **It is `true` by default**, and then anybody at the screen can start a root shell.
- LUKS with TPM: `systemd-cryptenroll --tpm2-device=auto`. Only together with Secure Boot it makes sense.

## Runbook: a server is compromised

1. Isolate, and save memory and disks first: [incident-response.md](../devsecops/incident-response.md).
2. What was changed? The store should be the same as when it was built:

   ```bash
   sudo nix-store --verify --check-contents 2>&1 | tail
   nixos-version --json                                        # from which commit?
   sudo find /etc /root /home /var/lib /usr /opt -xdev -newermt '2026-12-28' -type f -printf '%T+ %u %p\n' | sort | tail -50
   systemctl list-unit-files --state=enabled | cat
   ls -la /etc/systemd/system.control /run/systemd/system /root/.ssh /home/*/.ssh
   ```

   If somebody was root, they can also cheat these commands. Look at the disk from **another** machine.

3. Nearly everything in `/etc` is a link into the store. A normal file there is interesting: `sudo find /etc -xdev -type f`.
4. **Do not repair. Install again** with [nixos-anywhere](deploy.md#runbook-a-new-bare-metal-server). This is where NixOS is strong: it takes minutes. Bring back only the data.
5. Make a **new host key**. The old one could decrypt your secrets, so change all secrets of this machine.
6. Close the hole before it goes back to the network.
