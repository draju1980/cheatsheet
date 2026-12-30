# Key Vault

[Back to Azure](README.md)

| Holds | For |
|---|---|
| Secrets | Passwords, connection strings |
| Keys | Encryption. The key never leaves the vault |
| Certificates | Can renew by itself with some issuers |

One vault for each app **and** environment. Rights are for the whole vault in most setups, so a shared vault shares everything.

## Create

```bash
az keyvault create -g RG -n kv-shop-prod --enable-rbac-authorization true \
  --enable-purge-protection true --retention-days 90 --public-network-access Disabled
```

| Setting | Why |
|---|---|
| RBAC | The old "access policies" are harder to check. With them, a `Contributor` can give himself access |
| Purge protection | Nobody can delete for good before the time is over, not even an attacker. **Cannot be switched off again** |
| Private | Only through a [private endpoint](networking.md#service-endpoint-or-private-endpoint) |

## Commands

| Command | Use |
|---|---|
| `az keyvault secret set --vault-name V -n db --file ./secret.txt` | From a file, so not in the shell history |
| `az keyvault secret show --vault-name V -n db --query value -o tsv` | Read |
| `az keyvault secret list --vault-name V --query "[].{n:name, exp:attributes.expires}" -o table` | Names and dates |
| `az keyvault secret set-attributes --vault-name V -n db --expires 2027-06-30T00:00:00Z` | Expiry date |
| `az keyvault secret recover --vault-name V -n db` | Undo a delete |
| `az keyvault list-deleted -o table` | Deleted vaults |

| Role | May |
|---|---|
| `Key Vault Secrets User` | Read values. **For apps** |
| `Key Vault Secrets Officer` | Also write. For the pipeline that rotates |
| `Key Vault Administrator` | Everything |
| `Key Vault Reader` | Names, no values |

## Use it from

| Where | How |
|---|---|
| App Service, Functions | `@Microsoft.KeyVault(SecretUri=...)` in the settings |
| AKS | CSI driver, or External Secrets, with workload identity |
| Azure Pipelines | Variable group linked to the vault |
| GitHub Actions | `az keyvault secret show` after an OIDC login |
| VM | Managed identity and the SDK |

After a rotation, apps must read the value again. App Service checks references about once a day, or after a restart.

## Watch it

Send `AuditEvent` to Log Analytics. Alert when somebody new reads secrets, and on many 403.

```kusto
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.KEYVAULT" and OperationName == "SecretGet"
| summarize reads = count() by CallerIPAddress, identity_claim_oid_g, bin(TimeGenerated, 1h)
| order by reads desc
```

## Problem to fix

| Message | Fix |
|---|---|
| `Forbidden`, `ForbiddenByRbac` | Role missing on the vault. Can take ten minutes |
| `ForbiddenByFirewall`, `ForbiddenByConnection` | Network: come through the private endpoint |
| `VaultAlreadyExists` | The name is used, maybe by a deleted vault: `az keyvault recover -n V` |
| `ConflictError ... deleted but recoverable` | A secret with this name was deleted. Recover it |
| Reference shows an error in App Service | Identity or role missing |
