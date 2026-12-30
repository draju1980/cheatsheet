# VMs, scale sets, App Service, Functions

[Back to Azure](README.md)

## Stay up

| | Protects from |
|---|---|
| One VM | Nothing |
| Availability set | A rack fails, or a planned restart, in **one** data centre |
| Availability zones | A whole data centre fails |
| VM Scale Set over zones | The same, and it repairs and scales by itself |

## VMs

| Command | Use |
|---|---|
| `az vm list -d --query "[].{name:name, state:powerState, ip:publicIps}" -o table` | List, with public addresses |
| `az vm run-command invoke -g RG -n VM --command-id RunShellScript --scripts "df -h"` | Run a command without SSH |
| `az ssh vm -g RG -n VM` | SSH with Entra ID. No keys. Needs the `ssh` extension |
| `az vm boot-diagnostics get-boot-log -g RG -n VM` | Boot log |
| `az vm deallocate -g RG -n VM` | Stop **and** stop paying. `az vm stop` alone still costs money |
| `az vm auto-shutdown -g RG -n VM --time 1900` | Every evening (UTC) |
| `az vm assess-patches -g RG -n VM` | Missing updates |
| `az vmss list-instances -g RG -n VMSS -o table` | Scale set |

Good settings: Trusted Launch, encryption at host, no public address, managed identity, Azure Update Manager for patches.

The metadata address `169.254.169.254` gives tokens of the managed identity to **every** process on the VM. Give the identity few rights.

## App Service

| Command | Use |
|---|---|
| `az webapp deploy -g RG -n APP --slot staging --src-path app.zip --type zip` | Deploy to a slot |
| `az webapp deployment slot swap -g RG -n APP --slot staging --target-slot production` | Go live. The same command brings the old one back |
| `az webapp log tail -g RG -n APP` | Live log |
| `az webapp config appsettings list -g RG -n APP` | Settings. **Shows secrets** |

Release without downtime:

1. Deploy to the slot `staging`.
2. Test its own address.
3. Swap. Azure warms it up first.
4. Trouble? Swap back.

Mark settings that belong to one environment as **slot settings**. Otherwise the database address of staging moves to production.

Safe settings:

```bash
az webapp update -g RG -n APP --https-only true
az webapp config set -g RG -n APP --min-tls-version 1.2 --ftps-state Disabled --remote-debugging-enabled false
az webapp identity assign -g RG -n APP
az webapp config appsettings set -g RG -n APP \
  --settings 'DB_PASSWORD=@Microsoft.KeyVault(SecretUri=https://kv-shop.vault.azure.net/secrets/db)'
az resource update -g RG --name scm --namespace Microsoft.Web --resource-type basicPublishingCredentialsPolicies \
  --parent sites/APP --set properties.allow=false
```

The last one switches off the old publishing password.

## Functions

| Plan | Good for |
|---|---|
| Flex Consumption | The new default: scales to zero, VNet, fast start |
| Consumption | Older. Slow first start |
| Premium | Always warm, long runs |

HTTP functions use a key in the URL (`authLevel: function`). A key is not a login. For users put Entra ID in front.
