# Azure

[Back to all topics](../README.md)

## Files

| File | Covers |
|---|---|
| [identity.md](identity.md) | Entra ID, RBAC, managed identities, federation without secrets |
| [networking.md](networking.md) | VNets, NSGs, outgoing traffic, private endpoints, load balancing |
| [aks.md](aks.md) | Kubernetes on Azure, node pools, registry, runbook for image pulls |
| [compute.md](compute.md) | VMs, scale sets, App Service, slots, Functions |
| [storage.md](storage.md) | Storage accounts: copies, tiers, safe access |
| [key-vault.md](key-vault.md) | Secrets, keys, certificates |
| [devops-pipelines.md](devops-pipelines.md) | Azure Pipelines: stages, connections, approvals |
| [monitoring.md](monitoring.md) | Azure Monitor, KQL, activity log, alerts |
| [governance.md](governance.md) | Policy, locks, tags, cost |
| [security.md](security.md) | Baseline, Defender for Cloud, Sentinel, incident runbook |

## Order of things

```text
Entra ID tenant
  Management group         rules for everything below
    Subscription           bill, limits, access
      Resource group       things that live and die together
        Resource
```

Access and policies go **down**. Deleting a resource group deletes **everything** in it.

Use a subscription for each environment, not one for all.

## Where am I?

```bash
az login
az account show --query '{name:name, id:id, tenant:tenantId, user:user.name}' -o table   # always check first
az account set --subscription "shop-prod"
az configure --defaults group=rg-shop location=westeurope
```

| Option | Use |
|---|---|
| `--query "[].name"` | Choose fields |
| `-o table`, `tsv`, `json` | Format. `tsv` for scripts |
| `--what-if` | For Bicep deployments: show the changes |
| `az find "az aks create"` | Examples |

## Compared with AWS

With Google Cloud too: [gcp/README.md](../gcp/README.md#compared-with-aws-and-azure).

| AWS | Azure |
|---|---|
| Account | Subscription |
| Organization, OU | Management group |
| IAM role for a service | Managed identity |
| IAM policy | Role assignment (RBAC) |
| SCP | Azure Policy, for the most part |
| VPC, security group | VNet, NSG |
| ALB, NLB | Application Gateway, Load Balancer |
| CloudFront and WAF | Front Door |
| S3 | Blob Storage |
| Secrets Manager, KMS | Key Vault |
| EKS, ECR | AKS, ACR |
| CloudTrail | Activity log |
| CloudWatch | Azure Monitor |
| GuardDuty, Security Hub | Defender for Cloud |

## Problem to runbook

| Problem | Go to |
|---|---|
| Pods cannot pull from ACR | [aks.md](aks.md#runbook-imagepullbackoff-from-acr) |
| `AuthorizationFailed` | [identity.md](identity.md#runbook-authorizationfailed) |
| A private service resolves to a public address | [networking.md](networking.md#runbook-private-endpoint-does-not-work) |
| Key Vault gives 403 | [key-vault.md](key-vault.md#problem-to-fix) |
| New VMs have no internet | [networking.md](networking.md#outgoing-traffic) |
| `RequestDisallowedByPolicy` | [governance.md](governance.md#problem-to-fix) |
| An account or secret was stolen | [security.md](security.md#runbook-an-identity-was-stolen) |
