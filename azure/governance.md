# Policy, locks, tags, cost

[Back to Azure](README.md)

| | Asks | Example |
|---|---|---|
| RBAC | **Who** may do it? | Alice may create storage accounts |
| Policy | **What** may it look like? | No storage account may be public. Not even from an `Owner` |
| Lock | May it be deleted or changed? | Production database: no |
| Tag | Whose is it? | `owner=payments` |

## Azure Policy

| Effect | Does |
|---|---|
| `audit` | Reports |
| `deny` | Refuses |
| `modify` | Adds or changes, such as a tag |
| `deployIfNotExists` | Adds what is missing, such as diagnostic settings |
| `disabled` | Off |

```json
{
  "mode": "Indexed",
  "policyRule": {
    "if": {
      "allOf": [
        { "field": "type", "equals": "Microsoft.Storage/storageAccounts" },
        { "field": "Microsoft.Storage/storageAccounts/allowBlobPublicAccess", "notEquals": "false" }
      ]
    },
    "then": { "effect": "[parameters('effect')]" }
  },
  "parameters": {
    "effect": {
      "type": "String",
      "allowedValues": ["Audit", "Deny", "Disabled"],
      "defaultValue": "Audit"
    }
  }
}
```

| Command | Use |
|---|---|
| `az policy assignment list --disable-scope-strict-match -o table` | What applies here, also from above |
| `az policy state summarize --query "results.nonCompliantResources"` | How many break the rules? |
| `az policy state list --filter "complianceState eq 'NonCompliant'" --query "[].{r:resourceId, p:policyDefinitionName}" -o table` | Which ones? |
| `az policy remediation create -n fix --policy-assignment A` | Repair existing resources |

Roll out: `Audit`, look at the list, repair, tell the teams, then `Deny`. Assign at the management group, so that new subscriptions have it from the start.

A good first set: allowed regions, required tags, no public blobs, no public addresses on network cards, diagnostic settings, TLS 1.2. Or start with the built-in "Microsoft cloud security benchmark".

A policy can also check what is **inside** AKS. It uses Gatekeeper for that.

## Locks

```bash
az lock create -n keep --lock-type CanNotDelete -g rg-shop-prod
az lock list -g rg-shop-prod -o table
```

| Lock | Effect |
|---|---|
| `CanNotDelete` | Change, but not delete |
| `ReadOnly` | Neither. Can surprise you: it also stops listing storage keys |

A lock does not protect **data**: blobs and rows can still be deleted. An `Owner` can remove the lock, so alert on that.

## Cost

| Step | Do |
|---|---|
| See it | Cost Management, by tag. Budgets with alerts at 80% and 100%. Anomaly alerts |
| Delete | Disks without a VM, public addresses, old snapshots, empty App Service plans |
| Smaller | Azure Advisor |
| Switch off | Test VMs and AKS at night |
| Commit | Reservations or a savings plan, **after** the size is right |
| Licences | Azure Hybrid Benefit for Windows and SQL Server |
| Spot | CI and batch |

```bash
az disk list --query "[?diskState=='Unattached'].{n:name, gb:diskSizeGb, rg:resourceGroup}" -o table
az network public-ip list --query "[?ipConfiguration==null && natGateway==null].{n:name, rg:resourceGroup}" -o table
az advisor recommendation list --category Cost --query "[].{what:shortDescription.problem, where:impactedValue}" -o table
```

A budget only **sends a message**. It stops nothing.

## Problem to fix

| Message | Fix |
|---|---|
| `RequestDisallowedByPolicy` | The message names the policy. Change your resource. A real exception: a policy **exemption** with an end date |
| `ScopeLocked` | There is a lock. Ask why, before you remove it |
| Policy shows no result | The check runs about once a day. Start it: `az policy state trigger-scan -g RG` |
| `deployIfNotExists` does nothing | Its managed identity has no role. Old resources need a remediation |
