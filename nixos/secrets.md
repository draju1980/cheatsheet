# Secrets

[Back to Nix and NixOS](README.md)

## The most important rule

**Every user on the machine can read everything in `/nix/store`.** Also your binary cache gets a copy.

These all put the secret in the store:

```nix
{
  services.shop.password = "hunter2"; # text in a .nix file
  environment.etc."shop.conf".text = "token=abc"; # also
  services.shop.keyFile = ./key.pem; # a path without quotes is copied into the store
  services.shop.config = builtins.readFile ./secret.env; # also
}
```

Right is the **place** of a file that is made at start-up, as text in quotes: `"/run/secrets/shop"`. Options for this mostly end in `File`.

Private repository? This changes nothing. The store is on the server.

## Which tool

| Tool | Encrypted for | Good for |
|---|---|---|
| **sops-nix** | age, SSH host keys, cloud KMS, PGP | Teams, many secrets in one file. Same files as [SOPS](../devsecops/secrets.md) for Kubernetes |
| **agenix** | SSH keys, age | Small and simple, one file for each secret |
| Vault or OpenBao agent | | Passwords that change often |
| systemd credentials with TPM | One machine | Secrets that belong to this machine |

With sops-nix and agenix, the **encrypted** file is in Git and in the store. The server decrypts it at start-up into `/run/secrets`, which is only in memory.

## sops-nix

1. A key for you, and the key of each server, made from its SSH host key:

   ```bash
   mkdir -p ~/.config/sops/age && age-keygen -o ~/.config/sops/age/keys.txt
   ssh-keyscan -t ed25519 web-1 | nix run nixpkgs#ssh-to-age
   ```

   `ssh-keyscan` trusts what the network says. Compare with the key on the machine: `/etc/ssh/ssh_host_ed25519_key.pub`.

2. `.sops.yaml` says who can read what:

   ```yaml
   keys:
     - &raju age1ql3z7hjy54pw3hyww5ayyfg7zqgvc7w3j2elw8zmrj2kudyutukqdxqnsc
     - &web-1 age1lggyhqrw2nlhcxprm67z43rta597azn8gknawjehu9d9dl0jq3yqqvfafg
   creation_rules:
     - path_regex: ^secrets/web-1\.yaml$
       key_groups:
         - age: [*raju, *web-1]
   ```

   Give each server only its own file.

3. `sops secrets/web-1.yaml` opens the editor. Commit the encrypted file.

4. Use it:

   ```nix
   { config, ... }:
   {
     sops.defaultSopsFile = ../secrets/web-1.yaml;
     sops.age.sshKeyPaths = [ "/etc/ssh/ssh_host_ed25519_key" ];

     sops.secrets.db-password.restartUnits = [ "shop.service" ];

     # A file made of text and secrets
     sops.templates."shop.env".content = ''
       DATABASE_URL=postgres://shop:${config.sops.placeholder.db-password}@db.internal/shop
     '';

     systemd.services.shop.serviceConfig.EnvironmentFile = config.sops.templates."shop.env".path;
   }
   ```

| Setting of a secret | Use |
|---|---|
| `owner`, `group`, `mode` | Default is root and `0400` |
| `restartUnits` | Restart when it changes |
| `sopsFile`, `key` | From another file, or with another name |
| `neededForUsers = true` | For password hashes: `users.users.x.hashedPasswordFile` |

Services with `DynamicUser` have no user before they start. Give them the secret with systemd: `LoadCredential = "db:${config.sops.secrets.db-password.path}"`. The program reads it from `$CREDENTIALS_DIRECTORY/db`.

## The key of a new machine

A new server has no host key yet, so it cannot decrypt. Make the key before, and give it to nixos-anywhere:

```bash
umask 077
d=$(mktemp -d)
install -d -m 755 "$d/etc/ssh"
ssh-keygen -t ed25519 -N '' -C web-1 -f "$d/etc/ssh/ssh_host_ed25519_key"
nix run nixpkgs#ssh-to-age -- -i "$d/etc/ssh/ssh_host_ed25519_key.pub"      # into .sops.yaml
sops updatekeys secrets/web-1.yaml
nix run github:nix-community/nixos-anywhere -- --flake .#web-1 --target-host root@203.0.113.10 --extra-files "$d"
```

Then delete the folder: it holds the private key of the server.

## A person leaves, or a key is lost

1. Remove the key from `.sops.yaml`.
2. `sops updatekeys FILE` for each file, then `sops rotate -i FILE`.
3. **Change the secrets themselves.** The person can still read the old versions in Git.

## Runbook: a secret is in the store

Find it:

```bash
sudo grep -rlF 'PART_OF_THE_SECRET' /nix/store --include='*.conf' --include='*.env' --include='*.json' --include='*.service' 2>/dev/null | head
nix-store -q --roots /nix/store/HASH-shop.conf          # who holds it?
```

1. **Change the secret first.** All users of the machine could read it, and maybe a cache and CI have it too.
2. Move it to sops-nix or agenix. Deploy.
3. Delete the old generations and clean up: `sudo nix-collect-garbage -d`. **After this there is no rollback**, so check first that the new system is good.
4. Remove it from the binary cache, from CI machines, and from other servers.
5. Is it in Git? [git/undo.md](../git/undo.md) and [devsecops/secrets.md](../devsecops/secrets.md).

Stop it from happening again: [Gitleaks](../git/security.md) in pre-commit and CI.
