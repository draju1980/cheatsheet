# Troubleshooting

[Back to Nix and NixOS](README.md)

## Read the error

Nix prints a long path to the problem. **Read from the bottom.** The last `error:` is the real one.

| Command | Use |
|---|---|
| `nix build .#x --show-trace` | The whole way, for errors in the language |
| `nix build .#x -L` | Full build log on the screen |
| `nix log /nix/store/HASH.drv` | Log of a failed build |
| `nix build .#x --keep-failed` | Keeps the build folder, so that you can look |
| `nixos-rebuild repl --flake .#web-1` | Look at `config.` with the whole system loaded |
| `systemctl --failed`, `journalctl -b -p err` | The build is good, but a service does not start |

## Messages

| Message | Means | Fix |
|---|---|---|
| `experimental Nix feature 'nix-command' is disabled` | | `experimental-features = nix-command flakes` |
| `is not tracked by Git`, or a file `does not exist` | A flake sees only what Git knows | `git add FILE` |
| `attribute 'x' missing` | Wrong name, or not in this release | `nix search`, or `nix flake show` |
| `The option 'x' does not exist` | Renamed or removed, or the module is not in `imports` | Search the release notes |
| `The option 'x' is defined multiple times` or `has conflicting definition values` | Two modules set it | `lib.mkForce` on the right one, or `lib.mkDefault` on the weak one |
| `infinite recursion encountered` | A value needs itself. Often `config` used in `imports`, or in an `if` around `config` | `lib.mkIf` in place of `if` |
| `value is a function while a set was expected` | An argument is missing: `f` and not `f { }` | |
| `has an unfree license` | | `nixpkgs.config.allowUnfreePredicate = p: builtins.elem (lib.getName p) [ "terraform" ];` |
| `is marked as insecure` | It has a known hole, or is no longer maintained | Find another. `permittedInsecurePackages` only with a date and a reason |
| `Failed assertions` | The module says what is wrong | Read it, it is mostly clear |
| `lacks a signature by a trusted key` | The path is not signed, or the key is not known | [Sign it](ci.md#your-own-binary-cache). **Not** `require-sigs = false` |
| `ignoring untrusted substituter` | You are not a trusted user | Put the cache into the system configuration |
| `access to absolute path '/...' is forbidden in pure evaluation mode` | Flakes may not read the machine | Put the file into the repository. `--impure` only for a try |
| `a 'aarch64-linux' ... is required to build` | Wrong processor | Remote builder, or `boot.binfmt.emulatedSystems = [ "aarch64-linux" ]` |
| `collision between` | Two packages have the same file | `lib.hiPrio`, or remove one |
| `API rate limit exceeded` from GitHub | Too many requests without login | `access-tokens = github.com=...` in your own `nix.conf`, not in the repository |

## Runbook: hash mismatch

```text
error: hash mismatch in fixed-output derivation '/nix/store/...-source.drv':
         specified: sha256-AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=
            got:    sha256-8gVLmXlSbjTnPv4sLxGjvEw3RxC8kQ1Mz7VfQbFz0sE=
```

| Did you change the version? | Then |
|---|---|
| **Yes** | Normal. Put in the new hash |
| **No** | **Stop.** The file behind the same address has changed. The author moved a tag, GitHub packed it again, or somebody changed it on purpose. Compare the content with the old one before you accept it |

You changed the version, but there is **no** error? Then Nix took the old source from the store, because the old hash is still there. Always set the hash to `lib.fakeHash` when you change a version.

## Runbook: a downloaded program does not run

```text
bash: ./tool: cannot execute: required file not found
Could not start dynamically linked executable: ./tool
```

The file is there, but the loader `/lib64/ld-linux-x86-64.so.2` is not. NixOS has no `/lib` and no `/usr/lib`.

| Way | When |
|---|---|
| Take it from Nixpkgs | Nearly always the best |
| `nix run nixpkgs#steam-run -- ./tool` | Quick try |
| `programs.nix-ld.enable = true` | Laptops and CI machines that run many such things: `pip`, `npm`, VS Code Server |
| `autoPatchelfHook` in a package | For a server |
| A container | Software from a vendor that wants Ubuntu |

Scripts with `#!/bin/bash` fail too. Use `#!/usr/bin/env bash`. Agents from vendors, such as EDR, often need `buildFHSEnv` or do not work at all. Ask **before** you choose NixOS.

## Runbook: disk full

```bash
df -h / /boot
nix path-info --all -s | sort -nk2 | tail -5                      # biggest, in bytes
nix-store --gc --print-roots | grep -v -E '^(/proc|\{)'         # what is held?
```

1. `sudo nix-collect-garbage --delete-older-than 14d`. **Keep at least one good old generation.**
2. Forgotten `result` links hold much. The list above shows them. Delete the link, then clean again.
3. `nix store optimise`
4. No space at all, and the clean-up fails? Free a little by hand, for example `sudo journalctl --vacuum-size=200M`.

**`/boot` is full** (`No space left on device` while installing the boot loader): each kernel has a copy there.

```bash
sudo nix-env -p /nix/var/nix/profiles/system --delete-generations +3
sudo nixos-rebuild boot --flake .#web-1
```

`+3` keeps the last three. Then set `boot.loader.systemd-boot.configurationLimit = 10`, and use 1 GB for `/boot` on new machines.

## Runbook: no way in after a deploy

1. Did you use `test`? A reset is enough.
2. Console of the provider or IPMI: choose the old generation in the boot menu.
3. No boot menu? Rescue system: mount the disks at `/mnt`, then `nixos-enter --root /mnt`, and in it `nix-env -p /nix/var/nix/profiles/system --rollback` and `/nix/var/nix/profiles/system/bin/switch-to-configuration boot`.
4. Next time: [deploy-rs](deploy.md#go-back-by-itself-deploy-rs) goes back by itself.

## It builds everything itself, for hours

The result is not in a cache. Why?

- You changed something deep with an overlay, such as `openssl` or `glibc`. Everything on top is new.
- `follows` gives a package another Nixpkgs than its own cache was built with.
- You use a new commit that the official builder has not finished. Take a **channel** branch such as `nixos-26.11`, not `release-26.11` or `master`.
- `cache.nixos.org` is not in your settings: `nix config show substituters`.

Look before: `nix build .#x --dry-run` says what is built and what is loaded.
