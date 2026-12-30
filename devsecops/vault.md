# HashiCorp Vault

[Back to DevSecOps](README.md)

Stores secrets, and can also **make** them: a database user that lives for an hour, a certificate for a day. Every access is logged.

Vault has had a business licence (BUSL) since 2023. **OpenBao** is the open-source fork, with nearly the same commands (`bao`).

## Words

| Word | Is |
|---|---|
| Seal | Vault starts locked. Unseal it with key shares, or by itself with a cloud KMS |
| Auth method | How you prove who you are: OIDC, Kubernetes, AWS, AppRole |
| Policy | What you may do. Everything else is refused |
| Token | What you get after login. Has an end |
| Secrets engine | Makes or stores secrets: `kv`, `database`, `pki`, `transit` |
| Lease | How long a dynamic secret lives |

## Daily commands

| Command | Use |
|---|---|
| `vault status` | Sealed? Version? |
| `vault login -method=oidc` | Sign in |
| `vault token lookup` | Who am I, which policies, how long? |
| `vault kv get kv/shop/prod/db` | Read |
| `vault kv get -field=password kv/shop/prod/db` | One value |
| `vault kv put kv/shop/prod/db password=@pw.txt` | Write from a file. **Replaces all fields** |
| `vault kv patch kv/shop/prod/db password=@pw.txt` | Change one field |
| `vault kv rollback -version=3 kv/shop/prod/db` | An old version |
| `vault kv metadata get kv/shop/prod/db` | Versions |
| `vault token capabilities kv/data/shop/prod/db` | What may I do here? |
| `vault read database/creds/shop-ro` | New temporary database user |
| `vault lease revoke -prefix database/creds/shop-ro` | End them all now |
| `vault operator raft snapshot save b.snap` | Backup |

Set `VAULT_ADDR`. Do not put secrets on the command line, they stay in the history.

## Set up a path for an app

```bash
vault secrets enable -path=kv -version=2 kv
vault policy write shop-prod shop-prod.hcl
```

`shop-prod.hcl`:

```hcl
path "kv/data/shop/prod/*" {
  capabilities = ["read"]
}
path "database/creds/shop-ro" {
  capabilities = ["read"]
}
```

With `kv` version 2 the policy needs **`data/`** in the path, although the command does not show it. This is the most common reason for `permission denied`.

## Login for pods and pipelines

```bash
# Kubernetes
vault auth enable kubernetes
vault write auth/kubernetes/config kubernetes_host=https://kubernetes.default.svc
vault write auth/kubernetes/role/shop \
  bound_service_account_names=web bound_service_account_namespaces=shop \
  policies=shop-prod ttl=1h

# GitHub Actions
vault auth enable jwt
vault write auth/jwt/config \
  oidc_discovery_url=https://token.actions.githubusercontent.com \
  bound_issuer=https://token.actions.githubusercontent.com
vault write auth/jwt/role/shop-deploy - <<'JSON'
{
  "role_type": "jwt",
  "user_claim": "sub",
  "bound_audiences": ["https://github.com/ACME"],
  "bound_claims": {"sub": "repo:ACME/shop:environment:production"},
  "policies": ["shop-prod"],
  "ttl": "15m"
}
JSON
```

**Always bind** the service account, or the `sub`. Without it, any pod or any repository can log in.

## Database users on demand

```bash
vault secrets enable database
vault write database/config/shop \
  plugin_name=postgresql-database-plugin \
  connection_url='postgresql://{{username}}:{{password}}@db.example.com:5432/shop?sslmode=verify-full' \
  allowed_roles=shop-ro username=vault password=@admin-pw.txt
vault write -force database/rotate-root/shop         # from now on only Vault knows this password

vault write database/roles/shop-ro db_name=shop default_ttl=1h max_ttl=24h \
  creation_statements="CREATE ROLE \"{{name}}\" WITH LOGIN PASSWORD '{{password}}' VALID UNTIL '{{expiration}}'; GRANT SELECT ON ALL TABLES IN SCHEMA public TO \"{{name}}\";"
```

## Encrypt without giving out the key

```bash
vault secrets enable transit
vault write -f transit/keys/orders
vault write -field=ciphertext transit/encrypt/orders plaintext="$(printf 'card data' | base64)"
vault write -f transit/keys/orders/rotate
```

The app sends data and gets it back encrypted. It never sees the key.

## Run it safely

| Do | Why |
|---|---|
| Three or five nodes with Raft storage | One down is no problem |
| Unseal by KMS | Nobody has to get up at night |
| Two audit devices | If Vault cannot write **any** audit log, it stops answering |
| Revoke the root token after setup | `vault token revoke`. Make a new one only in an emergency |
| Snapshots every hour, copied away, restore tested | |
| TLS everywhere, not on the internet | |
| Policies and roles in Terraform | Without secrets in the state |

Never use `vault server -dev` for real data. It keeps everything in memory and is not sealed.

## Problem to fix

| Message | Fix |
|---|---|
| `Vault is sealed` | `vault operator unseal`, or check the rights on the KMS key |
| `permission denied` | `vault token capabilities PATH`. Is `data/` missing? Is the token too old? |
| `no handler for route` | Wrong path, or the engine is not enabled |
| `error validating claims` | The bound claims do not match. Look at the token of the pipeline |
| `lease not found` | Already over. Get a new one |
| Suddenly slow or dead | Is the disk of the audit log full? |
