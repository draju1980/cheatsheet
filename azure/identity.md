# Entra ID, RBAC and managed identities

[Back to Azure](README.md)

| | Decides | Example |
|---|---|---|
| Entra ID | Who are you? | Sign-in, MFA, groups |
| Azure RBAC | What may you do with **resources**? | `Reader` on a resource group |
| Entra roles | What may you do in the **directory**? | `Global Administrator` |

RBAC and Entra roles are two different systems. `Owner` of a subscription cannot create users.

## Identities for apps

| Type | Secret? | Use |
|---|---|---|
| Managed identity, system-assigned | none | One resource. Goes away with it |
| Managed identity, user-assigned | none | Shared by several resources |
| App registration with federation | none | GitHub, Azure DevOps, AKS, other clouds |
| App registration with a client secret | **yes, and it expires** | Only if nothing else works |

## Roles

A role assignment is: who + role + scope.

| Command | Use |
|---|---|
| `az role assignment list --assignee ID --all -o table` | What may this identity do? |
| `az role assignment list --scope SCOPE --include-inherited -o table` | Who may do something here? |
| `az role definition list --name "Key Vault Secrets User" --query "[0].permissions"` | What is in the role? |
| `az role assignment create --assignee-object-id ID --assignee-principal-type ServicePrincipal --role "Storage Blob Data Reader" --scope SCOPE` | Give |
| `az role assignment delete --assignee ID --role ROLE --scope SCOPE` | Take away |

| Role | Good to know |
|---|---|
| `Owner` | Can give rights to others |
| `Contributor` | Can change everything, but **not read blobs or secrets** (with RBAC data roles). It can still list storage account keys, and those open all data |
| `Reader` | Sees settings, not data |
| `... Data Reader`, `Secrets User` | Access to the **data** |
| `User Access Administrator`, `Role Based Access Control Administrator` | Can give rights. Treat them like `Owner` |

- Give rights to **groups**, not to people.
- As low as possible: a resource, not the subscription.
- Admin rights only for a few hours, with approval: Privileged Identity Management (PIM).

```bash
# Who is Owner of this subscription? At most three
az role assignment list --role Owner --scope "/subscriptions/$(az account show --query id -o tsv)" \
  --query "[].{who:principalName, type:principalType}" -o table
```

## Pipelines without a secret

```bash
APP_ID=$(az ad app create --display-name gh-shop-deploy --query appId -o tsv)
az ad sp create --id "$APP_ID"
az ad app federated-credential create --id "$APP_ID" --parameters '{
  "name": "github-production",
  "issuer": "https://token.actions.githubusercontent.com",
  "subject": "repo:ACME/shop:environment:production",
  "audiences": ["api://AzureADTokenExchange"]
}'
```

The `subject` must match exactly. It ties the trust to one repository and one environment.

## Workload identity for AKS pods

```bash
az aks update -g RG -n AKS --enable-oidc-issuer --enable-workload-identity
ISSUER=$(az aks show -g RG -n AKS --query oidcIssuerProfile.issuerUrl -o tsv)
az identity create -g RG -n id-shop
az identity federated-credential create -g RG --identity-name id-shop --name shop \
  --issuer "$ISSUER" --subject system:serviceaccount:shop:web --audiences api://AzureADTokenExchange
```

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: web
  namespace: shop
  annotations:
    azure.workload.identity/client-id: 00000000-0000-0000-0000-000000000000
```

The pod also needs the **label** `azure.workload.identity/use: "true"`. This is what people forget.

## Protect sign-in

- MFA for everyone, with passkeys or hardware keys for admins.
- Conditional Access: block old sign-in methods, ask for a managed device for admin work.
- Two emergency accounts without Conditional Access, with hardware keys. Alert when they are used.
- Users may not register apps or approve app access by themselves.

```bash
# Client secrets that expire within 30 days, or already have
az ad app list --all --query "[].{app:displayName, creds:passwordCredentials[].endDateTime}" -o json \
  | jq -r --arg d "$(date -u -d '+30 days' +%FT%TZ)" '.[] | .app as $a | .creds[]? | select(. < $d) | "\($a)\t\(.)"'
```

On macOS use `date -u -v+30d +%FT%TZ`.

## Runbook: AuthorizationFailed

```text
The client '...' with object id '...' does not have authorization to perform action
'Microsoft.Storage/storageAccounts/write' over scope '/subscriptions/.../resourceGroups/rg-shop'
```

1. The message has all of it: **who**, **action**, **scope**.
2. Right subscription? `az account show`
3. What does it have? `az role assignment list --assignee OBJECT_ID --all -o table`
4. Data or settings? Reading a blob needs a **data** role, also for an `Owner`.
5. Just added? Rights can take up to ten minutes. Sign out and in again.
6. PIM: is the role **activated**, or only possible?
7. `RequestDisallowedByPolicy` is not a rights problem: [Azure Policy](governance.md).
