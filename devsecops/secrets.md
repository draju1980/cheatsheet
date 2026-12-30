# Secrets

[Back to DevSecOps](README.md)

Gitleaks setup (config, pre-commit, CI, baseline) is in [git/security.md](../git/security.md#gitleaks-setup). This file covers the rest: where secrets belong, and what to do when one leaks.

## Where a secret may live

| Place | OK? | Why |
|---|---|---|
| Git, also a private repo | **No** | Every clone keeps it for ever |
| Dockerfile `ARG` or `ENV` | **No** | Readable in the image history |
| CI variable, not marked secret | **No** | Shown in logs |
| Kubernetes Secret written in Git | **No** | base64 is not encryption |
| CI secret store | Yes | Limit it to one environment |
| Vault, AWS Secrets Manager | **Best** | Access control, audit log, rotation |
| No secret at all (OIDC, IAM roles) | **Best** | Nothing to leak |

## No stored cloud keys: OIDC

The CI job proves who it is with a signed token. AWS answers with credentials that expire within the hour.

```yaml
permissions:
  id-token: write
  contents: read
steps:
  - uses: aws-actions/configure-aws-credentials@789683517d297d8e6dae7a179e3ab5483a61a739 # v6.3.3
    with:
      role-to-assume: arn:aws:iam::123456789012:role/ci-deploy
      aws-region: eu-west-1
```

The trust policy of that role decides who may use it:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Federated": "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com" },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
        "token.actions.githubusercontent.com:sub": "repo:ACME/shop:environment:production"
      }
    }
  }]
}
```

- **Always check `sub`.** With only `aud`, any GitHub repository in the world can assume the role.
- Avoid `repo:ACME/shop:*`. It also matches pull requests and every branch.
- Use one role for each environment.

## Vault from a pipeline

Setup, policies and temporary database users: [vault.md](vault.md).

```bash
export VAULT_ADDR=https://vault.example.com
VAULT_TOKEN=$(vault write -field=token auth/jwt/login role=ci jwt="$CI_JWT")
export VAULT_TOKEN
DB_PASSWORD=$(vault kv get -field=password kv/shop/prod/db)
```

| Command | Use |
|---|---|
| `vault kv get kv/shop/prod/db` | Read a secret |
| `vault kv put kv/shop/prod/db password=-` | Write, with the value from stdin, so it stays out of shell history |
| `vault kv metadata get kv/shop/prod/db` | Versions and dates |
| `vault read database/creds/shop-ro` | Create a temporary database user |
| `vault token lookup` | What this token may do, and when it expires |
| `vault lease revoke -prefix database/creds/shop-ro` | Cancel all temporary users now |

Temporary database users are better than a stored password: each job gets its own, and it expires.

## Secrets in Kubernetes

Encrypted secrets in Git: [sops.md](sops.md).

| Way | Secret is in Git | Good for |
|---|---|---|
| External Secrets Operator | no, only a reference | Vault or a cloud secret manager |
| Secrets Store CSI driver | no, only a reference | Mounting as files, no Kubernetes Secret needed |
| Sealed Secrets | yes, encrypted | Small teams with GitOps |
| SOPS with KMS | yes, encrypted | GitOps, several clouds |

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: shop-db
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: vault
    kind: ClusterSecretStore
  target:
    name: shop-db
  data:
    - secretKey: password
      remoteRef:
        key: shop/prod/db
        property: password
```

Also turn on encryption at rest for etcd, and limit who may `get secrets`. Anyone who can create a pod in a namespace can read its secrets.

Mount secrets as files where you can. Environment variables end up in crash reports and are inherited by child processes.

## Keep secrets out of logs

| Do | Why |
|---|---|
| No `set -x` in a step that has secrets | Prints every command with its values |
| `echo "::add-mask::$VALUE"` | Hides a value you made at run time in GitHub logs |
| Pass by stdin or file, not as an argument | Arguments show in `ps` |
| Never print `env` in CI | Masking misses changed forms, such as base64 |

## Find secrets elsewhere

```bash
gitleaks git --redact .                                         # whole Git history
gitleaks dir --redact .                                         # files on disk
trivy image --scanners secret IMAGE                             # image layers
trufflehog git file://. --results=verified                      # only keys that still work
```

`trufflehog` tests each key against the real service. Use it only on repositories you own.

## Runbook: a secret leaked

Speed matters more than a clean history. Bots find keys in public repositories within minutes.

1. **Revoke or rotate it now.** Do not wait to find out how it happened.

   ```bash
   aws iam update-access-key --user-name USER --access-key-id AKIA... --status Inactive   # off at once, can be undone
   aws iam create-access-key --user-name USER                                             # then the new key
   aws iam delete-access-key --user-name USER --access-key-id AKIA...                     # when nothing uses the old one
   ```

2. Check if it was used:

   ```bash
   aws cloudtrail lookup-events \
     --lookup-attributes AttributeKey=AccessKeyId,AttributeValue=AKIA... \
     --query 'Events[].[EventTime,EventName,Username]' --output table
   ```

   This shows 90 days of management events for one region. Repeat it for each region you use, and look for new users, keys and instances.

3. Used by someone else? It is now an incident. Tell the security team.
4. Update everything that needs the new value, then check it works.
5. Remove it from the history if needed: [git/security.md](../git/security.md#runbook-secret-committed-and-pushed). Rotating is what protects you. Rewriting history is only cleaning up.
6. Look in the other places it may have reached: CI logs, images, chat, tickets, forks.
7. Prevent the next one: pre-commit hook, push protection, and a short-lived credential instead of this one.
