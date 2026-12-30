# Containers

[Back to Nix and NixOS](README.md)

## An image without a Dockerfile

`image.nix`:

```nix
{ pkgs, app }:
pkgs.dockerTools.streamLayeredImage {
  name = "registry.example.com/shop";
  tag = "1.4.2";
  contents = [ pkgs.cacert ];
  config = {
    Entrypoint = [ (pkgs.lib.getExe app) ];
    User = "65532:65532";
    ExposedPorts."8080/tcp" = { };
    Env = [ "SSL_CERT_FILE=/etc/ssl/certs/ca-bundle.crt" ];
  };
}
```

```bash
nix build .#image
./result | docker load                                                   # streamLayeredImage gives a script
./result | skopeo copy docker-archive:/dev/stdin docker://registry.example.com/shop:1.4.2
```

| | Dockerfile | Nix |
|---|---|---|
| Same result tomorrow? | No, `apt` and `latest` move | Yes |
| In the image | A whole Linux | Only your program and its libraries. No shell, no package manager |
| Needs Docker to build | Yes | No |
| Known by most people | Yes | No |

| Function | Result |
|---|---|
| `streamLayeredImage` | A script that writes the image. Saves disk. **Use this** |
| `buildLayeredImage` | A file, loaded with `docker load < result` |
| `buildImage` | One layer |

- There is no shell in the image, so `docker exec ... sh` does not work. Use `docker debug`, or `kubectl debug` with another image.
- `created` is 1970, so that the image is always the same. Some registries sort by date and delete "old" images. Take care with cleanup rules.
- **Trivy finds no packages in such an image, and shows it as clean.** Syft does know Nix packages: `syft IMAGE`. Better scan the closure: [security.md](security.md#find-known-holes).
- On a Mac you need a Linux builder: `nix.linux-builder.enable = true` with nix-darwin.

## Containers on a NixOS server

```nix
{
  virtualisation.podman.enable = true;
  virtualisation.oci-containers = {
    backend = "podman";
    containers.uptime = {
      image = "docker.io/louislam/uptime-kuma:2.1.0";
      ports = [ "127.0.0.1:3001:3001" ];
      volumes = [ "uptime:/app/data" ];
      extraOptions = [
        "--cap-drop=ALL"
        "--security-opt=no-new-privileges"
      ];
    };
  };
}
```

Each one is a systemd service: `systemctl status podman-uptime`, `journalctl -u podman-uptime`. Write a digest after the tag to pin it.

**Docker goes around the NixOS firewall** when it opens a port. Publish on `127.0.0.1`, and put a web server in front. Members of the group `docker` are root.

## Kubernetes with k3s

First server:

```nix
{ config, ... }:
{
  services.k3s = {
    enable = true;
    role = "server";
    clusterInit = true;
    tokenFile = config.sops.secrets.k3s-token.path;
    extraFlags = [
      "--secrets-encryption"
      "--write-kubeconfig-mode=0600"
      "--disable=traefik"
    ];
  };
  sops.secrets.k3s-token = { };

  # Only for the network between the nodes, not for the internet
  networking.firewall.interfaces.enp2s0 = {
    allowedTCPPorts = [
      6443
      2379
      2380
      10250
    ];
    allowedUDPPorts = [ 8472 ];
  };
}
```

More servers: the same without `clusterInit`, with `serverAddr = "https://10.0.0.1:6443"`. Workers: `role = "agent"`.

- Three servers, so that etcd survives the loss of one.
- `services.k3s.package = pkgs.k3s_1_35` fixes the version. Change it by hand, one step at a time, and take a backup before: a NixOS rollback does **not** roll back etcd.
- Pods from the network cannot reach services on the node? Put `cni0` and `flannel.1` into `networking.firewall.trustedInterfaces`.

Everything inside the cluster: [kubernetes/](../kubernetes/README.md).

## Small containers with NixOS inside

`containers.NAME` starts a systemd-nspawn container from a NixOS configuration. Handy, but it shares the kernel and the store. It is **not** a strong wall. For strangers use VMs: microvm.nix.
