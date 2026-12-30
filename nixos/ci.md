# CI, cache and tests

[Back to Nix and NixOS](README.md)

## GitHub Actions

`.github/workflows/nix.yml`:

```yaml
name: nix
on:
  pull_request:
  push:
    branches: [main]
permissions:
  contents: read
jobs:
  check:
    runs-on: ubuntu-24.04
    timeout-minutes: 60
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: cachix/install-nix-action@f0447bf06aa65bf41cbcb8dc59be1676534b620c # v32.1.1
        with:
          extra_nix_config: |
            accept-flake-config = false
      - run: nix flake check --print-build-logs
      - run: nix build .#nixosConfigurations.web-1.config.system.build.toplevel --print-build-logs
```

`accept-flake-config = false` matters. A `flake.nix` can ask for other caches and settings with `nixConfig`. In a pull request from a stranger, you do not want that.

## Update the lock file each week

`.github/workflows/update-lock.yml`:

```yaml
name: update-flake-lock
on:
  schedule:
    - cron: "17 4 * * 1"
  workflow_dispatch:
permissions: {}
jobs:
  update:
    runs-on: ubuntu-24.04
    timeout-minutes: 20
    permissions:
      contents: write
      pull-requests: write
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: cachix/install-nix-action@f0447bf06aa65bf41cbcb8dc59be1676534b620c # v32.1.1
      - run: nix flake update
      - name: Open a pull request
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          git diff --quiet flake.lock && exit 0
          branch="flake-lock-$(date +%F)"
          git config user.name "flake-lock-bot"
          git config user.email "flake-lock-bot@users.noreply.github.com"
          git switch -c "$branch"
          git commit -m "chore: update flake.lock" flake.lock
          gh auth setup-git
          git push origin "$branch"
          gh pr create --fill --head "$branch"
```

A pull request made with `github.token` does not start other workflows. Use a GitHub App token, or start the check by hand. [Renovate](../devsecops/supply-chain.md) can also update `flake.lock`.

## Your own binary cache

Without a cache, each machine and each CI run builds your packages again.

| Cache | Is |
|---|---|
| Cachix | A service. Easy |
| Attic | Run it yourself, stores in S3. For several teams |
| S3 bucket | Simple: `nix copy --to 's3://acme-nix?region=eu-central-1' ./result` |
| Harmonia | Offers the store of one machine |

**Signatures.** A cache can put any program on your servers. So every path is signed, and machines accept only keys that they know:

```bash
nix key generate-secret --key-name cache.example.com-1 > cache-secret      # to the secret store
nix key convert-secret-to-public < cache-secret > cache-public
nix store sign --key-file cache-secret --recursive ./result
nix copy --to 's3://acme-nix?region=eu-central-1' ./result
```

On the servers:

```nix
{
  nix.settings = {
    substituters = [ "https://cache.example.com" ];
    trusted-public-keys = [ "cache.example.com-1:4AdlZGbLg3tH2Fd9mvUyLr3uJpKfeCNGJ6GMsF1kQpA=" ];
  };
}
```

| Rule | Why |
|---|---|
| Only the job on `main` may write to the cache | A pull request could put a bad program there |
| The key is never in a job that runs code of strangers | |
| Never `require-sigs = false` | Then anybody between you and the cache can change programs |
| Add only caches that you trust like an administrator | They can put software on your machine |

## Test with real VMs

NixOS can start several VMs with your configuration, connect them, and check them with Python. This is a very strong part of NixOS.

```nix
{
  checks.x86_64-linux.shop = nixpkgs.legacyPackages.x86_64-linux.testers.runNixOSTest {
    name = "shop";
    nodes.server = {
      services.nginx.enable = true;
      services.nginx.virtualHosts.default.locations."/".return = "200 'ok'";
      networking.firewall.allowedTCPPorts = [ 80 ];
    };
    nodes.client = { pkgs, ... }: {
      environment.systemPackages = [ pkgs.curl ];
    };
    testScript = ''
      start_all()
      server.wait_for_unit("nginx.service")
      server.wait_for_open_port(80)
      client.wait_until_succeeds("curl --fail --silent http://server/ | grep ok")

      with subtest("only port 80 is open"):
          client.fail("curl --max-time 3 http://server:9090/")
    '';
  };
}
```

| Command | Use |
|---|---|
| `nix build .#checks.x86_64-linux.shop -L` | Run the test |
| `nix run .#checks.x86_64-linux.shop.driverInteractive` | Start the VMs and play with them |

The runner needs KVM. GitHub's Linux runners have it. On macOS you need a Linux builder.

## GitLab CI

```yaml
nix:
  image: nixos/nix:2.36.1
  variables:
    NIX_CONFIG: |
      experimental-features = nix-command flakes
      accept-flake-config = false
  script:
    - nix flake check --print-build-logs
```

## Make it faster

- A cache. This helps most.
- `nix build --no-link --print-out-paths` where you need only the path.
- `nix-fast-build` for many outputs at once.
- Remote builders for ARM or for large builds: `nix.buildMachines`.
