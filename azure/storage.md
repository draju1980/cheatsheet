# Storage accounts

[Back to Azure](README.md)

## Copies

| | Copies | Survives |
|---|---|---|
| LRS | 3 in one data centre | A disk |
| ZRS | 3 zones | A data centre |
| GRS | LRS, and LRS in the paired region | A region |
| **GZRS** | ZRS, and LRS in the paired region | Both |

With `RA-` in front you can read from the second region at any time. The second copy is some minutes behind.

Copies are not a backup. A delete is copied too.

## Tiers

| Tier | For | At least |
|---|---|---|
| Hot | Used often | |
| Cool | Once a month | 30 days |
| Cold | A few times a year | 90 days |
| Archive | Never. Getting it back takes hours | 180 days |

## Safe account

```bash
az storage account create -g RG -n stshopprod --sku Standard_GZRS --kind StorageV2 \
  --allow-blob-public-access false --allow-shared-key-access false \
  --min-tls-version TLS1_2 --https-only true --public-network-access Disabled
az storage account blob-service-properties update -g RG --account-name stshopprod \
  --enable-versioning true --enable-delete-retention true --delete-retention-days 30 \
  --enable-container-delete-retention true --container-delete-retention-days 30
```

| Setting | Why |
|---|---|
| No shared key | A key opens **everything**, never expires, and does not say who used it |
| No public blobs | |
| Versions and soft delete | Against mistakes and ransomware |
| Immutable policy | Backups and logs that nobody can change |

## Access

From best to worst:

1. Entra ID with a role: `Storage Blob Data Reader`, `Storage Blob Data Contributor`
2. User delegation SAS: signed with Entra ID, at most 7 days
3. SAS with the account key: cannot be taken back, unless you change the key
4. The account key

```bash
az storage blob upload --account-name stshop -c data -n x.csv -f x.csv --auth-mode login
az storage blob generate-sas --account-name stshop -c data -n x.csv --permissions r \
  --expiry "$(date -u -d '+1 hour' +%FT%H:%MZ)" --as-user --auth-mode login --https-only --full-uri -o tsv
```

The expiry looks like `2026-12-29T18:30Z`, in UTC. On macOS use `date -u -v+1H +%FT%H:%MZ`.

## Check all accounts

```bash
az storage account list --query "[].{name:name, publicBlob:allowBlobPublicAccess, sharedKey:allowSharedKeyAccess, network:publicNetworkAccess, tls:minimumTlsVersion}" -o table
```

An empty `sharedKey` means **allowed**.

## Problem to fix

| Message | Cause |
|---|---|
| `AuthorizationPermissionMismatch` | No **data** role. `Owner` is not enough |
| `AuthorizationFailure` | The network rules refuse you |
| `KeyBasedAuthenticationNotPermitted` | Shared key is off, as it should be. Use `--auth-mode login` |
| `PublicAccessNotPermitted` | Public blobs are off |
| `BlobArchived` | Bring it back first: `az storage blob set-tier --tier Hot` |
