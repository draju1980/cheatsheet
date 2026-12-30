# Google Cloud troubleshooting

[Back to Google Cloud](README.md)

## Runbook: permission denied

```text
ERROR: (gcloud.storage.cp) PERMISSION_DENIED: web@shop-prod-4821.iam.gserviceaccount.com does not have
storage.objects.create access to the Google Cloud Storage object.
```

1. The message names **who** and **which right**.
2. Is it who you think? `gcloud auth list` for the command line. For Terraform and SDKs it is the [other login](README.md#where-am-i). In a VM or pod, it is the attached service account.
3. Right project? `gcloud config get-value project`
4. Ask Google why:

   ```bash
   gcloud policy-intelligence troubleshoot-policy iam \
     //storage.googleapis.com/projects/_/buckets/acme-orders \
     --principal-email=web@P.iam.gserviceaccount.com --permission=storage.objects.create
   ```

5. Which role has this right? `gcloud iam roles list --filter='includedPermissions:storage.objects.create'` gives names only for custom roles. For predefined ones look in the IAM reference, or check with `gcloud iam roles describe`.
6. Give it on the **one resource**.

| It has the role, but still 403 | Look at |
|---|---|
| New right | Can take some minutes, rarely more than seven |
| `Request is prohibited by organization's policy`, with `vpcServiceControlsUniqueIdentifier` | [VPC Service Controls](security.md#vpc-service-controls). Not a matter of IAM |
| `Constraint constraints/... violated` | [Organization policy](security.md#organization-policies) |
| Condition on the binding | Time over, or another resource name |
| Deny policy | Wins over every allow |
| `Request had insufficient authentication scopes` | Old scopes of the VM. Stop it, `gcloud compute instances set-service-account --scopes=cloud-platform`, start it |
| `iam.serviceAccounts.actAs` | You need `serviceAccountUser` on the account that you attach |
| The name of a **service agent** (`service-123@...`) | A Google service itself lacks the right, such as for a KMS key |

## Runbook: VM not reachable

**No way in**

| Check | Command |
|---|---|
| Runs? | `gcloud compute instances describe VM --zone=Z --format='value(status)'` |
| IAP | `gcloud compute ssh VM --zone=Z --tunnel-through-iap --troubleshoot` |
| Firewall for `35.235.240.0/20` on port 22 | [networking.md](networking.md#firewall) |
| Rights | `roles/iap.tunnelResourceAccessor`, and `roles/compute.osLogin` |
| Boot problem | `gcloud compute instances get-serial-port-output VM --zone=Z \| tail -50` |

**No way out**

1. No external address? Then you need [Cloud NAT](networking.md#out-to-the-internet) in **this region**, for this subnet.
2. Only Google APIs? `Private Google Access` on the subnet is enough.
3. Is there a route `0.0.0.0/0`, and no egress rule that denies?

Let Google find it:

```bash
gcloud network-management connectivity-tests create t1 \
  --source-instance=projects/P/zones/Z/instances/VM \
  --destination-ip-address=8.8.8.8 --destination-port=443 --protocol=TCP
gcloud network-management connectivity-tests describe t1 --format='value(reachabilityDetails.result,reachabilityDetails.traces[0].steps[-1].description)'
```

## Runbook: load balancer errors

```bash
gcloud compute backend-services get-health BACKEND --global
gcloud logging read 'resource.type="http_load_balancer" AND httpRequest.status>=500' --freshness=1h --limit=20 \
  --format='table(timestamp,httpRequest.status,jsonPayload.statusDetails,httpRequest.requestUrl)'
```

`statusDetails` tells you the reason:

| `statusDetails` | Means | Fix |
|---|---|---|
| `failed_to_pick_backend` | No healthy backend | Health check: path, port, and the **firewall** for `130.211.0.0/22` and `35.191.0.0/16` |
| `failed_to_connect_to_backend` | Refused or timeout | Wrong port, app not running |
| `backend_connection_closed_before_data_sent_to_client` | The app hung up | Keep-alive of the app must be **longer** than 600 seconds |
| `backend_timeout` | Too slow | Raise the timeout of the backend service, or make the app faster |
| `denied_by_security_policy` | Cloud Armor | Look at the rule in the log |
| `response_sent_by_backend` | The error comes from **your app** | Look at its log |

A new managed certificate stays in `PROVISIONING` until DNS points to the load balancer. This can take an hour.

## Messages

| Message | Fix |
|---|---|
| `API ... has not been used in project ... before or it is disabled` | `gcloud services enable NAME.googleapis.com`. Is it the right project? Wait some minutes |
| `Quota '...' exceeded` | `gcloud compute regions describe R --format='table(quotas.metric,quotas.usage,quotas.limit)'`, then ask for more under IAM, Quotas |
| `ZONE_RESOURCE_POOL_EXHAUSTED` | Google has no machine of this type there now. Other zone or type |
| `RESOURCE_EXHAUSTED`, 429 | Too many calls. Wait longer after each try |
| `Reauthentication failed`, `invalid_grant` | `gcloud auth login`, and `gcloud auth application-default login` |
| `Billing account for project ... is not found` or `disabled` | Link a billing account |
| `The user-provided quota project` warning | `gcloud auth application-default set-quota-project P` |
| `resourceInUseByAnotherResource` | Delete the other one first. The message names it |

## Look deeper

```bash
gcloud COMMAND --verbosity=debug
gcloud COMMAND --log-http            # shows the calls. Tokens are hidden, other data is not
gcloud info --run-diagnostics
```

Is it Google? Look at `status.cloud.google.com`, and at **Personalized Service Health** in your project.
