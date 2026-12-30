# Nix and NixOS

[Back to all topics](../README.md)

## Files

| File | Covers |
|---|---|
| [nix.md](nix.md) | Install, packages, the store, flakes, clean up |
| [language.md](language.md) | The Nix language in one page |
| [dev-environments.md](dev-environments.md) | The same tools for everybody: dev shells, direnv |
| [configuration.md](configuration.md) | A NixOS server: options, modules, services, generations |
| [deploy.md](deploy.md) | Bare metal, cloud images, many machines, Terraform |
| [ci.md](ci.md) | GitHub Actions, binary cache, tests with VMs |
| [containers.md](containers.md) | Docker images without a Dockerfile, containers and k3s on NixOS |
| [secrets.md](secrets.md) | sops-nix, agenix. Why a secret must never be in the store |
| [security.md](security.md) | Hardening, Nix daemon, scans, SBOM, Secure Boot, runbooks |
| [troubleshooting.md](troubleshooting.md) | Error messages and runbooks |

## Three things with one name

| | Is |
|---|---|
| **Nix** | A package manager and build tool. For any Linux and macOS |
| **Nixpkgs** | The collection of packages and NixOS modules |
| **NixOS** | A Linux whose whole system is one configuration, built by Nix |

You can start with Nix alone, on your laptop and in CI. NixOS can come later, or never.

## Why teams use it

| Good | Hard |
|---|---|
| The same versions for everybody, from laptop to production | A language of its own, and strange error messages |
| Go back to the last system in seconds | Downloaded programs do not run without help |
| The machine is code. No drift | Fewer people know it |
| Many versions side by side, no conflicts | Needs much disk space |
| A complete list of what is in the system (SBOM) | Security tools expect Debian or Red Hat |

| Compared with | Difference |
|---|---|
| Ansible | Ansible **changes** a machine. NixOS **builds** a new one and switches. What you remove from the code is gone from the machine, except data |
| Dockerfile | `apt-get install` gives other versions tomorrow. A Nix build has everything locked |
| Terraform | Creates the machines. Works well **with** NixOS: [deploy.md](deploy.md#with-terraform) |
| Golden images (Packer) | NixOS makes the image from the same configuration as the running server |

## Where am I?

```bash
nix --version
nixos-version --json                        # version, and the Git commit of your configuration
nixos-rebuild list-generations              # which system runs now?
readlink /run/current-system /run/booted-system    # different? Then maybe a reboot is due
```

## Versions

There is a stable release each May and November. Each one gets security fixes for **seven months only**.

| Release | Security fixes until |
|---|---|
| 26.11 | 30 June 2027 |
| 26.05 | 31 December 2026 |
| Unstable | Always, but things can break |

So plan two upgrades a year: [upgrade to a new release](configuration.md#runbook-upgrade-to-a-new-release).

## Problem to runbook

| Problem | Go to |
|---|---|
| New configuration broke the server | [configuration.md](configuration.md#runbook-go-back) |
| `hash mismatch` | [troubleshooting.md](troubleshooting.md#runbook-hash-mismatch) |
| `No such file or directory` for a program that is there | [troubleshooting.md](troubleshooting.md#runbook-a-downloaded-program-does-not-run) |
| Disk or `/boot` is full | [troubleshooting.md](troubleshooting.md#runbook-disk-full) |
| A secret got into the store | [secrets.md](secrets.md#runbook-a-secret-is-in-the-store) |
| A new CVE. Are we affected? | [security.md](security.md#runbook-a-new-cve) |

## Good habits

- One Git repository for all machines, with `flake.lock` in it.
- `nixos-rebuild build` and a diff before every switch.
- Never write a secret in a `.nix` file.
- Never use `sudo nix-env -i` on a server. Nobody sees it in Git.
- Pin a stable release for servers. Take single packages from unstable if you must.
