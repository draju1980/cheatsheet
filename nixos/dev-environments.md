# Developer environments

[Back to Nix and NixOS](README.md)

A new colleague runs one command and has the same tools as everybody, in the same versions. CI uses the same ones. This is the easiest way to start with Nix.

`flake.nix`:

```nix
{
  description = "shop: tools for developers and CI";

  inputs.nixpkgs.url = "github:NixOS/nixpkgs/nixos-26.11";

  outputs =
    { self, nixpkgs }:
    let
      systems = [
        "x86_64-linux"
        "aarch64-linux"
        "aarch64-darwin"
      ];
      forAll = f: nixpkgs.lib.genAttrs systems (system: f nixpkgs.legacyPackages.${system});
    in
    {
      devShells = forAll (pkgs: {
        default = pkgs.mkShellNoCC {
          packages = [
            pkgs.opentofu
            pkgs.kubectl
            pkgs.kubernetes-helm
            pkgs.awscli2
            pkgs.jq
            pkgs.trivy
            pkgs.gitleaks
          ];
          env.TF_IN_AUTOMATION = "1";
          shellHook = ''
            echo "tools: tofu, kubectl, helm, aws, jq, trivy, gitleaks"
          '';
        };
      });

      formatter = forAll (pkgs: pkgs.nixfmt-tree);
    };
}
```

| Command | Use |
|---|---|
| `nix develop` | Into the shell |
| `nix develop --command make test` | One command, for CI |
| `nix develop .#other` | Another shell from the same flake |
| `nix develop github:ORG/REPO` | Somebody else's, without a clone. **It runs their code** |
| `nix develop --ignore-environment` | Forget the tools of your own system. Finds what is missing in the list |

- `mkShellNoCC` has no compiler and is smaller. Use `mkShell` when you build C.
- Terraform has a licence that Nixpkgs calls unfree. OpenTofu does not. For Terraform you must allow it: `import nixpkgs { inherit system; config.allowUnfreePredicate = ...; }`.

## Load it by itself: direnv

```bash
echo 'use flake' > .envrc
direnv allow
```

Now the tools come when you enter the folder, and go when you leave. Install [nix-direnv](https://github.com/nix-community/nix-direnv) too. It keeps the shell in a cache, and protects it from the clean-up.

`direnv allow` runs the code in `.envrc`. Read it before, in repositories of others.

Add `.direnv/` and `result` to `.gitignore`.

## Other tools on top of Nix

| Tool | For |
|---|---|
| devenv | Shells with services such as PostgreSQL, and git hooks |
| Devbox | A JSON file in place of the Nix language |
| Flox | Shared environments |
| Home Manager | Your own dotfiles and programs |
| nix-darwin | macOS settings, like NixOS |

## Use it from an editor or a container

- VS Code: the direnv extension.
- Dev containers: `nix develop` works in `nixos/nix`.
- Make: `SHELL := nix develop --command bash` for the whole Makefile.

## Problems

| Problem | Fix |
|---|---|
| `path ... does not exist` right after making `flake.nix` | `git add flake.nix` |
| Slow each time | direnv with nix-direnv |
| `error: ... is not available on the requested hostPlatform` | Not built for your system. Leave it out there: `lib.optionals pkgs.stdenv.isLinux [ ... ]` |
| Works here, not for a colleague | `flake.lock` is not committed, or somebody uses a tool that is not in the list |
| Python package with C code from `pip` does not load | Take it from Nixpkgs, or see [nix-ld](troubleshooting.md#runbook-a-downloaded-program-does-not-run) |
