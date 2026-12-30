# A NixOS server

[Back to Nix and NixOS](README.md)

You say what you want. NixOS builds the whole system from it: packages, users, services, firewall, kernel.

## The repository

```text
flake.nix                 all machines
flake.lock                exact versions. Commit it
modules/base.nix          for every machine: SSH, users, firewall
modules/shop.nix          your own service
hosts/web-1/default.nix   only for this machine
hosts/web-1/disk.nix      its disks
secrets/                  encrypted
```

`flake.nix`:

```nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-26.11";
    disko.url = "github:nix-community/disko";
    disko.inputs.nixpkgs.follows = "nixpkgs";
    sops-nix.url = "github:Mic92/sops-nix";
    sops-nix.inputs.nixpkgs.follows = "nixpkgs";
  };

  outputs =
    {
      self,
      nixpkgs,
      disko,
      sops-nix,
    }:
    {
      nixosConfigurations.web-1 = nixpkgs.lib.nixosSystem {
        system = "x86_64-linux";
        modules = [
          disko.nixosModules.disko
          sops-nix.nixosModules.sops
          ./modules/base.nix
          ./modules/shop.nix
          ./hosts/web-1
          { system.configurationRevision = self.rev or "dirty"; }
        ];
      };
    };
}
```

`system.configurationRevision` lets `nixos-version --json` tell you from which commit a server was built. Very useful in an incident.

`modules/base.nix`:

```nix
{ pkgs, ... }:
{
  time.timeZone = "UTC";

  users.mutableUsers = false; # only users from this file exist
  users.users.deploy = {
    isNormalUser = true;
    extraGroups = [ "wheel" ];
    openssh.authorizedKeys.keys = [
      "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIJ0t5EXAMPLEEXAMPLEEXAMPLEEXAMPLEEXAMPLE raju"
    ];
  };
  security.sudo.wheelNeedsPassword = false; # deploy has no password, only an SSH key

  services.openssh = {
    enable = true;
    settings = {
      PasswordAuthentication = false;
      KbdInteractiveAuthentication = false;
      PermitRootLogin = "no";
      AllowUsers = [ "deploy" ];
    };
  };

  networking.nftables.enable = true;
  networking.firewall.allowedTCPPorts = [
    80
    443
  ]; # port 22 is opened by the SSH module

  environment.systemPackages = [
    pkgs.vim
    pkgs.htop
    pkgs.tcpdump
  ];

  nix = {
    channel.enable = false; # only flakes
    settings = {
      experimental-features = [
        "nix-command"
        "flakes"
      ];
      allowed-users = [ "@wheel" ];
    };
    gc = {
      automatic = true;
      dates = "weekly";
      options = "--delete-older-than 30d";
    };
    optimise.automatic = true;
  };
}
```

`hosts/web-1/default.nix`:

```nix
{ ... }:
{
  imports = [ ./disk.nix ];

  networking.hostName = "web-1";
  boot.loader.systemd-boot.enable = true;
  boot.loader.systemd-boot.configurationLimit = 10; # so that /boot does not fill up
  boot.loader.efi.canTouchEfiVariables = true;
  boot.initrd.availableKernelModules = [
    "nvme"
    "ahci"
    "virtio_pci"
    "virtio_scsi"
    "virtio_blk"
  ];

  services.shop = {
    enable = true;
    domain = "shop.example.com";
  };

  system.stateVersion = "26.11"; # the release of the FIRST install. Do not change it later
}
```

**`system.stateVersion` is not the version of your system.** It says which format old data has, for example of a database. Leave it as it is when you upgrade.

## Your own module

A module has **options** (what others may set) and **config** (what it does).

`modules/shop.nix`:

```nix
{
  config,
  lib,
  pkgs,
  ...
}:
let
  cfg = config.services.shop;
in
{
  options.services.shop = {
    enable = lib.mkEnableOption "the shop API";
    package = lib.mkPackageOption pkgs "hello" { };
    port = lib.mkOption {
      type = lib.types.port;
      default = 8080;
      description = "Local port of the API.";
    };
    domain = lib.mkOption {
      type = lib.types.str;
      description = "Public name.";
    };
  };

  config = lib.mkIf cfg.enable {
    systemd.services.shop = {
      description = "Shop API";
      wantedBy = [ "multi-user.target" ];
      wants = [ "network-online.target" ];
      after = [ "network-online.target" ];
      environment.PORT = toString cfg.port;
      serviceConfig = {
        ExecStart = lib.getExe cfg.package;
        Restart = "on-failure";
        DynamicUser = true;
        StateDirectory = "shop";
        ProtectSystem = "strict";
        ProtectHome = true;
        PrivateTmp = true;
        PrivateDevices = true;
        NoNewPrivileges = true;
        CapabilityBoundingSet = "";
        SystemCallFilter = [ "@system-service" ];
        RestrictAddressFamilies = [
          "AF_INET"
          "AF_INET6"
          "AF_UNIX"
        ];
      };
    };

    services.caddy = {
      enable = true;
      virtualHosts.${cfg.domain}.extraConfig = "reverse_proxy 127.0.0.1:${toString cfg.port}";
    };
  };
}
```

| Helper | Use |
|---|---|
| `lib.mkIf COND { ... }` | Only if |
| `lib.mkDefault x` | Weak. Others may set it without a conflict |
| `lib.mkForce x` | Strong. Wins over all |
| `lib.mkMerge [ a b ]` | Several parts |
| `assertions = [ { assertion = ...; message = "..."; } ]` | Stop the build when the settings make no sense |

Find an option: `search.nixos.org/options`, `man configuration.nix`, or `nixos-option services.openssh.settings`.

## Build and switch

| Command | Now active? | After a reboot? |
|---|---|---|
| `nixos-rebuild build --flake .#web-1` | No, only builds | No |
| `nixos-rebuild dry-activate --flake .#web-1` | No, shows which services would restart | No |
| `nixos-rebuild test --flake .#web-1` | **Yes** | No. A reboot brings the old one back |
| `nixos-rebuild switch --flake .#web-1` | **Yes** | **Yes** |
| `nixos-rebuild boot --flake .#web-1` | No | **Yes** |
| `nixos-rebuild build-vm --flake .#web-1` | A VM on your machine, to try | |

See what will change, before you switch:

```bash
nixos-rebuild build --flake .#web-1
nix run nixpkgs#nvd -- diff /run/current-system ./result
```

`nh os switch .` does it in one step: build, show the difference, ask, switch.

From another machine: [deploy.md](deploy.md#from-your-laptop-or-ci).

Do you change the network or SSH? Use `test` first. If you lock yourself out, a reset brings the old system back.

## Runbook: go back

**You can log in:**

```bash
nixos-rebuild list-generations
sudo nixos-rebuild switch --rollback              # to the one before
sudo /nix/var/nix/profiles/system-41-link/bin/switch-to-configuration switch      # to number 41, now
```

The last command does not change what starts at the next boot. For that, first run `sudo nix-env -p /nix/var/nix/profiles/system --switch-generation 41`.

**It does not start:** choose an older generation in the boot menu. Then `sudo nixos-rebuild switch --rollback`.

**Then go back in Git too** (`git revert`), or the next deploy brings the problem again.

A rollback changes programs and settings. It does **not** change data: a database that was migrated stays migrated.

**Without a person at the screen:** since 26.11, systemd-boot can count failed starts and go back by itself:

```nix
{
  boot.loader.systemd-boot.bootCounting.enable = true;
}
```

## Runbook: upgrade to a new release

1. Read the release notes, part "Backward Incompatibilities".
2. Change `nixos-26.11` to the next one in `flake.nix`, and the version of other inputs that follow releases.
3. `nix flake update`, then `nixos-rebuild build`. Fix the errors: options were renamed or removed.
4. `nvd diff`. Look at databases. PostgreSQL does **not** get a new major version by itself, because it depends on `stateVersion`.
5. Staging first, with `boot` and a reboot, because kernel and systemd change.
6. Leave `system.stateVersion` as it is.

## Security updates

The versions are in `flake.lock`, so **without `nix flake update` nothing is ever patched**. This is the most common mistake.

- Let CI open a pull request each week: [ci.md](ci.md#update-the-lock-file-each-week).
- Kernel updates need a reboot. Is one due?

  ```bash
  [ "$(readlink -f /run/booted-system/kernel)" = "$(readlink -f /run/current-system/kernel)" ] || echo "reboot needed"
  ```

- Small setups can use `system.autoUpgrade` with `flake = "github:ORG/infra"`, so that each server fetches the tested state by itself.
