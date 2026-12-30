# Nix

[Back to Nix and NixOS](README.md)

## How it works

Everything is in `/nix/store`, each thing under its own name with a hash:

```text
/nix/store/5rn9...-curl-8.17.0/bin/curl
           hash of ALL inputs: source, compiler, flags, libraries
```

Another input gives another hash, so another folder. Nothing is overwritten. That is why many versions can live side by side, and why going back is easy.

| Word | Means |
|---|---|
| Derivation (`.drv`) | The recipe |
| Output path | The result |
| Closure | The result **and everything it needs** to run |
| Substituter, binary cache | A server with finished results. Nix looks there before it builds |
| Profile, generation | A list of installed things, with its history |
| GC root | A link that protects something from the clean-up |
| Flake | A folder with `flake.nix` and `flake.lock`. Inputs are locked |

## Install

On Linux and macOS. The daemon mode is the safe one, it builds as other users:

```bash
curl --proto '=https' --tlsv1.2 -sSfL https://nixos.org/nix/install -o install-nix.sh
less install-nix.sh
sh install-nix.sh --daemon
```

The `nix` command with flakes is still called experimental, but nearly everybody uses it. Switch it on in `~/.config/nix/nix.conf` or `/etc/nix/nix.conf`:

```text
experimental-features = nix-command flakes
```

## Every day

| Command | Use |
|---|---|
| `nix run nixpkgs#cowsay -- hello` | Run without installing |
| `nix shell nixpkgs#jq nixpkgs#yq-go` | A shell with these tools. Gone when you leave |
| `nix shell nixpkgs#jq --command jq --version` | One command, for scripts |
| `nix search nixpkgs terraform` | Search. Faster: `search.nixos.org` |
| `nix profile add nixpkgs#ripgrep` | Install for me |
| `nix profile list` | What did I install? |
| `nix profile remove ripgrep` | Remove |
| `nix profile rollback` | Undo the last change |
| `nix build .#shop` | Build. The result is the link `./result` |
| `nix develop` | The [developer shell](dev-environments.md) of this project |

Need exactly one version? Use the Nixpkgs commit that had it:

```bash
nix shell github:NixOS/nixpkgs/COMMIT#terraform
```

`nixpkgs#` alone means "a new unstable version of today". In scripts and CI always use a locked flake.

## Old and new commands

| Old | New |
|---|---|
| `nix-shell -p jq` | `nix shell nixpkgs#jq` |
| `nix-shell` | `nix develop` |
| `nix-build` | `nix build` |
| `nix-env -iA` | `nix profile add` |
| `nix-channel --update` | `nix flake update` |
| `nix-collect-garbage -d` | `nix-collect-garbage -d`, there is no complete new one |

## Flakes

`flake.nix` has **inputs** (where things come from) and **outputs** (what you offer). `flake.lock` holds the exact commit and hash of each input.

| Command | Use |
|---|---|
| `nix flake init` | Start one |
| `nix flake show` | What does it offer? |
| `nix flake metadata` | Inputs, and how old they are |
| `nix flake update` | New versions of **all** inputs |
| `nix flake update nixpkgs` | Only one input |
| `nix flake check` | Evaluate everything, run the tests |

- **Commit `flake.lock`.** Without it, nothing is reproducible.
- **A flake sees only files that Git knows.** New file and `does not exist` or `is not tracked by Git`? Run `git add`.
- `inputs.x.inputs.nixpkgs.follows = "nixpkgs"` stops each input from bringing its own Nixpkgs. Faster, less disk, and only one version to patch.

## Look into things

| Command | Use |
|---|---|
| `nix path-info -Sh ./result` | Size with everything it needs |
| `nix path-info -rs ./result \| sort -nk2 \| tail` | What is big? In bytes, because `sort` cannot read the form with `-h` |
| `nix why-depends ./result nixpkgs#openssl` | **Why** is this in my closure? |
| `nix-store -q --references ./result` | Needs directly |
| `nix-store -q --referrers PATH` | Is needed by |
| `nix-store -q --roots PATH` | Which root protects it from the clean-up? |
| `nix log ./result` | Build log |
| `nix derivation show nixpkgs#hello` | The recipe |
| `nix store diff-closures OLD NEW` | What changed between two systems? |
| `nix run nixpkgs#nix-tree -- ./result` | Walk through the closure |
| `nix run nixpkgs#nix-diff -- A.drv B.drv` | Why are two builds not the same? |

## Clean up

```bash
nix-collect-garbage --delete-older-than 30d      # old generations too
nix store gc                                     # only what nobody uses
nix store optimise                               # same files only once
```

**Destructive for going back:** `nix-collect-garbage -d` deletes **all** old generations. After that there is no rollback. As root it also cleans the system generations, without root only yours.

Check the store after a crash: `nix-store --verify --check-contents`, and with `--repair` it loads broken paths again.
