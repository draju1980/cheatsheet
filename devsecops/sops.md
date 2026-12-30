# SOPS and Sealed Secrets

[Back to DevSecOps](README.md)

Both let you keep **encrypted** secrets in Git. Use them with GitOps, when you do not want to run a vault.

| | SOPS | Sealed Secrets |
|---|---|---|
| Works for | Any YAML, JSON, `.env` | Kubernetes Secrets only |
| Who can decrypt | Whoever has the KMS or age key | Only the controller in the cluster |
| Can you read it again on your machine? | yes | no |
| If the key is lost | Everything is lost | Everything is lost |

If you have Vault or a cloud store, [External Secrets](secrets.md#secrets-in-kubernetes) is better: nothing is in Git at all.

## SOPS

It encrypts the values and leaves the names readable. So a diff still tells you something.

`.sops.yaml` in the repository:

```yaml
creation_rules:
  - path_regex: prod/.*\.enc\.yaml$
    encrypted_regex: ^(data|stringData)$
    kms: arn:aws:kms:eu-west-1:123456789012:alias/sops-prod
  - path_regex: .*\.enc\.yaml$
    encrypted_regex: ^(data|stringData)$
    age: age1ql3z7hjy54pw3hyww5ayyfg7zqgvc7w3j2elw8zmrj2kg5sfn9aqmcac8p
```

| Command | Use |
|---|---|
| `sops edit secret.enc.yaml` | Edit. It encrypts when you save |
| `sops encrypt --in-place secret.enc.yaml` | Encrypt a file |
| `sops decrypt secret.enc.yaml` | Show it |
| `sops exec-env app.enc.env './run.sh'` | Give the values to one program only |
| `sops updatekeys secret.enc.yaml` | After a change in `.sops.yaml` |
| `sops rotate --in-place secret.enc.yaml` | New data key |

Keys for small teams, with `age`:

```bash
age-keygen -o ~/.config/sops/age/keys.txt        # macOS: "$HOME/Library/Application Support/sops/age/keys.txt"
export SOPS_AGE_KEY_FILE=~/.config/sops/age/keys.txt
```

For companies use KMS. Then rights are managed in the cloud, and each decrypt is in the log.

Stop plain files from getting into Git:

```bash
# in CI: every *.enc.yaml must really be encrypted
for f in $(git ls-files '*.enc.yaml'); do
  [ "$(sops filestatus "$f" | jq -r .encrypted)" = true ] || { echo "NOT ENCRYPTED: $f"; exit 1; }
done
```

Flux can read SOPS files by itself. Argo CD needs a plugin.

## Sealed Secrets

```bash
kubectl create secret generic db -n shop --from-file=password=./pw.txt --dry-run=client -o yaml \
  | kubeseal --format yaml > db-sealed.yaml           # this file can go into Git
kubeseal --fetch-cert > pub.pem                       # seal without access to the cluster: --cert pub.pem
```

- The name and namespace are part of the encryption. You cannot copy the file to another namespace.
- **Back up the key**, or a new cluster cannot read anything:

  ```bash
  kubectl get secret -n kube-system -l sealedsecrets.bitnami.com/sealed-secrets-key -o yaml > sealing-key.yaml
  ```

  This file opens everything. Keep it in a safe, not in Git.

## Somebody leaves the team

Take the key out of `.sops.yaml` and run `updatekeys`. This helps for **new** versions only. The old ones are in the Git history, and that person could read them. **Change the secrets themselves.**
