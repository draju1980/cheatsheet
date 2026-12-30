# Azure networking

[Back to Azure](README.md)

## Network and firewall rules

| Part | Is |
|---|---|
| VNet | Private network in a region. Covers all zones |
| Subnet | Part of it |
| NSG | Firewall rules for a subnet or network card. Remembers connections |
| Application security group | A name for a group of VMs, for use in rules |
| Peering | Connects two VNets. **Not** passed on: A to B and B to C is not A to C |
| Hub and spoke | Firewall, VPN and Bastion in one VNet in the middle |

NSG rules: the **lowest number wins**, and the first match decides. Allowed by default: everything inside the VNet and peered VNets. Denied by default: everything from outside.

| Command | Use |
|---|---|
| `az network nsg rule list -g RG --nsg-name NSG --include-default -o table` | Rules |
| `az network nic list-effective-nsg -g RG -n NIC` | What really applies, subnet and card together |
| `az network nic show-effective-route-table -g RG -n NIC -o table` | Routes |
| `az network watcher test-ip-flow -g RG --vm VM --direction Inbound --protocol TCP --local 10.0.1.4:443 --remote 1.2.3.4:60000` | Allowed or not, and **by which rule** |
| `az network vnet peering list -g RG --vnet-name V -o table` | Both sides must say `Connected` |

```bash
# Rules that let the whole internet in
az network nsg list --query "[].{nsg:name, rules:securityRules[?direction=='Inbound' && access=='Allow' && (sourceAddressPrefix=='*' || sourceAddressPrefix=='Internet' || sourceAddressPrefix=='0.0.0.0/0')].[name,destinationPortRange]}" -o json \
  | jq -r '.[] | .nsg as $n | .rules[] | "\($n)\t\(.[0])\t\(.[1])"'
```

Admin access: Azure Bastion, or just-in-time access from Defender. Never open 22 or 3389.

Use **VNet flow logs**. NSG flow logs are being retired in September 2027, and you can no longer make new ones.

## Outgoing traffic

Since 31 March 2026, new VNets are private by default. **VMs in them have no internet** until you add a way out. Older VNets still have the automatic one, but its address can change.

| Way out | For |
|---|---|
| NAT Gateway | The normal choice. Fixed address |
| Azure Firewall in the hub | You want to control and log where traffic goes |
| Load balancer outbound rule | You already have one |
| Public address on the VM | Avoid |

```bash
az network public-ip create -g RG -n pip-nat --sku Standard --zone 1 2 3
az network nat gateway create -g RG -n nat --public-ip-addresses pip-nat --idle-timeout 10
az network vnet subnet update -g RG --vnet-name V -n app --nat-gateway nat
```

## Service endpoint or private endpoint

| | Service endpoint | Private endpoint |
|---|---|---|
| Address of the service | Still public | **Private, in your VNet** |
| From on-premises or peered VNets | no | yes |
| Can you switch off public access? | no | yes |
| One account only | no, the whole service | yes |
| Price | free | per hour and GB |

Production: private endpoint, public access off.

```bash
ID=$(az storage account show -g RG -n stshop --query id -o tsv)
az network private-endpoint create -g RG -n pe-blob --vnet-name V --subnet pe \
  --private-connection-resource-id "$ID" --group-id blob --connection-name blob
az network private-dns zone create -g RG -n privatelink.blob.core.windows.net
az network private-dns link vnet create -g RG -n link -z privatelink.blob.core.windows.net -v V -e false
az network private-endpoint dns-zone-group create -g RG --endpoint-name pe-blob -n default \
  --private-dns-zone privatelink.blob.core.windows.net --zone-name blob
az storage account update -g RG -n stshop --public-network-access Disabled
```

| Service | DNS zone |
|---|---|
| Blob | `privatelink.blob.core.windows.net` |
| Key Vault | `privatelink.vaultcore.azure.net` |
| SQL | `privatelink.database.windows.net` |
| ACR | `privatelink.azurecr.io` |
| App Service | `privatelink.azurewebsites.net` |

## Runbook: private endpoint does not work

It is nearly always **DNS**.

1. From a VM in the VNet: `nslookup stshop.blob.core.windows.net`. It must give a **private** address.
2. Public address? The private DNS zone is missing, has the wrong name, or is not **linked** to this VNet.
3. Own DNS servers? They must forward to `168.63.129.16`, from inside the VNet.
4. Address is right, but timeout: NSG or route table.
5. `az network private-endpoint-connection list --id "$ID" -o table`: is it `Approved`?

## Load balancing

| | Region or world | Layer | For |
|---|---|---|---|
| Load Balancer | Region | 4 | TCP, UDP |
| Application Gateway | Region | 7 | Web, WAF, paths |
| Front Door | **World** | 7 | Web in several regions, cache, WAF |
| Traffic Manager | World | DNS only | Any protocol |

Usual: Front Door with WAF, then Application Gateway or the AKS ingress. The app must accept only your Front Door: service tag `AzureFrontDoor.Backend` **and** a check of the header `X-Azure-FDID`. The tag alone lets in Front Doors of other customers.
