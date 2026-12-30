# AKS

[Back to Azure](README.md)

Azure runs the control plane. You run the node pools. Everything about Kubernetes itself is in [kubernetes/](../kubernetes/README.md).

## Good settings

| Setting | Choose |
|---|---|
| Network | Azure CNI Overlay, with Cilium. **kubenet** is retired in March 2028: use it for nothing new |
| Outgoing traffic | NAT Gateway or firewall |
| API server | Private, or `--api-server-authorized-ip-ranges` |
| Sign-in | Entra ID, `--disable-local-accounts` |
| Rights | Azure RBAC for Kubernetes, or Entra groups |
| Pods to Azure | [Workload identity](identity.md#workload-identity-for-aks-pods) |
| Secrets | Key Vault provider for the CSI driver, or External Secrets |
| Node pools | One `System` pool, others `User`, over three zones |
| Upgrades | Automatic: `patch` for the cluster, `NodeImage` for the nodes, with a maintenance window |
| Watch | Defender for Containers, managed Prometheus, `kube-audit-admin` log |

`--disable-local-accounts` matters. Without it, `az aks get-credentials --admin` gives a certificate that skips Entra ID.

## Commands

| Command | Use |
|---|---|
| `az aks get-credentials -g RG -n AKS` | kubeconfig. Then `kubelogin convert-kubeconfig -l azurecli` |
| `az aks show -g RG -n AKS --query "{v:kubernetesVersion, net:networkProfile.networkPluginMode, local:disableLocalAccounts, private:apiServerAccessProfile.enablePrivateCluster}"` | Main settings |
| `az aks nodepool list -g RG --cluster-name AKS -o table` | Pools |
| `az aks nodepool add -g RG --cluster-name AKS -n apps --mode User --zones 1 2 3 --enable-cluster-autoscaler --min-count 3 --max-count 10` | Add a pool |
| `az aks get-upgrades -g RG -n AKS -o table` | Versions |
| `az aks upgrade -g RG -n AKS --node-image-only` | Patch the nodes |
| `az aks command invoke -g RG -n AKS --command "kubectl get pods -A"` | `kubectl` for a private cluster, without VPN |
| `az aks stop -g RG -n AKS` | Stop a test cluster at night |

Keep your apps off the system pool: `--node-taints CriticalAddonsOnly=true:NoSchedule` on that pool.

## ACR

| Command | Use |
|---|---|
| `az aks update -g RG -n AKS --attach-acr ACR` | Gives the nodes the right to pull. No secret needed |
| `az aks check-acr -g RG -n AKS --acr ACR.azurecr.io` | **Tests the whole way** |
| `az acr login -n ACR` | Log in Docker |
| `az acr repository show-tags -n ACR --repository shop --orderby time_desc --top 10 -o table` | Tags |
| `az acr update -n ACR --admin-enabled false` | Switch off the shared admin login |
| `az acr import -n ACR --source docker.io/library/nginx:1.29` | Copy an image without a local Docker |

- Premium has private endpoints and copies in other regions.
- Lock release tags: `az acr repository update -n ACR --image shop:1.4.2 --write-enabled false`

## Runbook: ImagePullBackOff from ACR

```bash
kubectl describe pod POD | grep -A3 -i failed
az aks check-acr -g RG -n AKS --acr ACR.azurecr.io
```

| Message | Cause | Fix |
|---|---|---|
| `not found`, `manifest unknown` | Wrong name or tag | `az acr repository show-tags` |
| `401 Unauthorized` | The **kubelet identity** has no `AcrPull` | `az aks update --attach-acr ACR` |
| `403 Forbidden` | The network rules of ACR refuse it | Private endpoint, or allow the address |
| `i/o timeout`, `no such host` | DNS or route to the private endpoint | Zone `privatelink.azurecr.io` linked to the AKS VNet |
| `no match for platform` | Built for ARM, nodes are AMD | [Build for several platforms](../docker/dockerfile.md#several-platforms) |

To attach, you need the right to give roles (`Owner` or `User Access Administrator`) on the registry. If you do not have it, `attach-acr` fails, and somebody else must do it:

```bash
KUBELET=$(az aks show -g RG -n AKS --query identityProfile.kubeletidentity.objectId -o tsv)
ACR_ID=$(az acr show -n ACR --query id -o tsv)
az role assignment create --assignee-object-id "$KUBELET" --assignee-principal-type ServicePrincipal \
  --role AcrPull --scope "$ACR_ID"
```

Put this in Terraform, so that every new cluster works from the first day.

## Other problems

| Problem | Fix |
|---|---|
| Node pool does not grow | Quota for this VM family: `az vm list-usage -l westeurope -o table` |
| `SubnetIsFull` | Without overlay, each pod needs an address from the subnet. Move to overlay |
| Outgoing connections fail under load | SNAT ports used up. NAT Gateway |
| Load balancer stays `pending` | `kubectl describe svc`. Often rights on a subnet in another resource group |
| Cannot sign in | `kubelogin` missing, or not in the group |
