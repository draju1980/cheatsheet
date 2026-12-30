# Deploy

[Back to Nix and NixOS](README.md)

| Task | Tool |
|---|---|
| Put NixOS on a machine that runs any Linux | **nixos-anywhere** |
| Describe the disks | **disko** |
| An image for a cloud | `nixos-rebuild build-image` |
| Change one or a few servers | `nixos-rebuild --target-host` |
| Change many servers | Colmena, deploy-rs |
| Servers fetch it by themselves | `system.autoUpgrade`, comin |

## Describe the disks

`hosts/web-1/disk.nix`:

```nix
{
  disko.devices.disk.main = {
    type = "disk";
    device = "/dev/disk/by-id/nvme-SAMSUNG_MZVL2512_S64KNX0T000000";
    content = {
      type = "gpt";
      partitions = {
        ESP = {
          size = "1G";
          type = "EF00";
          content = {
            type = "filesystem";
            format = "vfat";
            mountpoint = "/boot";
            mountOptions = [ "umask=0077" ];
          };
        };
        root = {
          size = "100%";
          content = {
            type = "filesystem";
            format = "ext4";
            mountpoint = "/";
          };
        };
      };
    };
  };
}
```

Use `/dev/disk/by-id/...`. Names such as `/dev/nvme0n1` can change, and then the **wrong disk** is erased.

For encryption put a `luks` layer around the file system. A server without a screen then needs a way to open it at boot: TPM, SSH in the initrd, or Clevis with a Tang server.

## Runbook: a new bare-metal server

nixos-anywhere needs only SSH as root, on any Linux: the rescue system of the provider, or the Ubuntu it came with. It starts an installer in memory, formats the disks and installs.

**Destructive.** It erases the disks that are in the disko file.

1. Look at the machine: `lsblk -o NAME,SIZE,MODEL,SERIAL`, `ls -l /dev/disk/by-id/`, `[ -d /sys/firmware/efi ] && echo UEFI`.
2. Write `disk.nix` and the host file.
3. Try the whole installation in a VM: `nix run github:nix-community/nixos-anywhere -- --flake .#web-1 --vm-test`
4. Install:

   ```bash
   nix run github:nix-community/nixos-anywhere -- --flake .#web-1 --target-host root@203.0.113.10 \
     --generate-hardware-config nixos-generate-config ./hosts/web-1/hardware-configuration.nix
   ```

   Then put `./hardware-configuration.nix` into `imports`, and commit it.

5. The machine has a **new SSH host key** now. Remove the old one: `ssh-keygen -R 203.0.113.10`. To give it a key that you know before, which [secrets](secrets.md#the-key-of-a-new-machine) need, use `--extra-files`.

It needs about 1.5 GB of memory. On an ARM machine from an x86 laptop, add `--build-on-remote`.

## From your laptop or CI

```bash
nixos-rebuild switch --flake .#web-1 --target-host deploy@web-1 --sudo
nixos-rebuild switch --flake .#web-1 --target-host deploy@web-1 --build-host deploy@web-1 --sudo
```

The first builds here and copies the result. The second builds on the server, for example from a Mac.

The server accepts store paths only from a trusted user or with a trusted signature. Do **not** put `deploy` into `trusted-users`. Sign your builds, and trust the key: [ci.md](ci.md#your-own-binary-cache).

## Many servers: Colmena

Add to the outputs of `flake.nix`, with `colmena.url = "github:zhaofengli/colmena"` as an input:

```nix
{
  colmenaHive = colmena.lib.makeHive {
    meta.nixpkgs = import nixpkgs { system = "x86_64-linux"; };

    defaults = {
      imports = [ ./modules/base.nix ];
      deployment.targetUser = "deploy";
    };

    web-1 = {
      deployment.targetHost = "web-1.internal";
      deployment.tags = [ "web" "canary" ];
      imports = [ ./hosts/web-1 ];
    };
  };
}
```

| Command | Use |
|---|---|
| `colmena build` | Build all |
| `colmena apply dry-activate` | What would restart? |
| `colmena apply --on @canary` | Only machines with this tag. **Start here** |
| `colmena apply --on 'web-*' --parallel 2` | Two at a time |
| `colmena apply boot --reboot` | For a new kernel |
| `colmena exec --on @web -- systemctl --failed` | A command on all |

## Go back by itself: deploy-rs

After the switch, deploy-rs connects **again** to the server. If this does not work, because you broke SSH or the network, the server goes back to the old system. This is called magic rollback.

```bash
nix run github:serokell/deploy-rs -- .#web-1
nix run github:serokell/deploy-rs -- .#web-1 --dry-activate
```

Use it for machines that you cannot reach in another way.

## Images for clouds

```bash
nixos-rebuild build-image --flake .#web-1 --image-variant amazon
nixos-rebuild build-image --flake .#web-1            # shows the variants
```

There are `amazon`, `azure`, `google-compute`, `digital-ocean`, `proxmox`, `qemu-efi`, `iso-installer`, `kexec` and more. The older tool `nixos-generators` is now a part of NixOS in this form.

The image brings its own disks. So keep the disko file out of a configuration that you use for images.

## With Terraform

Terraform makes the machine, NixOS fills it:

```hcl
module "web_1" {
  source                 = "github.com/nix-community/nixos-anywhere//terraform/all-in-one?ref=1.14.0"
  nixos_system_attr      = ".#nixosConfigurations.web-1.config.system.build.toplevel"
  nixos_partitioner_attr = ".#nixosConfigurations.web-1.config.system.build.diskoScript"
  target_host            = hcloud_server.web_1.ipv4_address
  instance_id            = hcloud_server.web_1.id
}
```

When `instance_id` changes, the machine is installed again and the disks are **erased**.

## Before each deploy

1. CI is green: build and [VM test](ci.md#test-with-real-vms).
2. `nvd diff` read.
3. Canary first, then in groups.
4. Look at `systemctl --failed` and at your metrics.
5. Is a kernel in it? Plan the reboot.
