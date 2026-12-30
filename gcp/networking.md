# Networking

[Back to Google Cloud](README.md)

## How it differs

| | Google Cloud |
|---|---|
| VPC | **Global.** Machines in Europe and Asia talk privately without peering |
| Subnet | One region, all its zones |
| Public subnet | Does not exist. A VM is public if it **has an external address** |
| Firewall | Rules of the network. They choose machines by tag or service account |
| Peering | Not passed on: A to B and B to C is not A to C |
| Shared VPC | One project owns the network, others use it. Good for companies |

Delete the `default` network in every project. It lets SSH and RDP in from the whole world.

## Commands

| Command | Use |
|---|---|
| `gcloud compute networks create prod --subnet-mode=custom` | Network |
| `gcloud compute networks subnets create app --network=prod --region=europe-west1 --range=10.0.1.0/24 --enable-private-ip-google-access --enable-flow-logs` | Subnet |
| `gcloud compute firewall-rules list --format='table(name,direction,priority,sourceRanges.list(),allowed[].map().firewall_rule().list(),targetTags.list())'` | Rules |
| `gcloud compute routes list --filter='network:prod'` | Routes |
| `gcloud compute addresses list` | Fixed addresses |
| `gcloud compute instances list --filter='networkInterfaces.accessConfigs.natIP:*'` | **VMs with a public address** |

## Firewall

The **lowest number wins**. Two rules are always there, at the end: outgoing allowed, incoming denied. Connections are remembered, so answers get through.

```bash
gcloud compute firewall-rules create app-from-lb --network=prod --direction=INGRESS \
  --allow=tcp:8080 --source-ranges=130.211.0.0/22,35.191.0.0/16 \
  --target-service-accounts=web@P.iam.gserviceaccount.com --enable-logging

gcloud compute firewall-rules create ssh-from-iap --network=prod --direction=INGRESS \
  --allow=tcp:22 --source-ranges=35.235.240.0/20 --target-tags=ssh --enable-logging
```

| Address range | Is |
|---|---|
| `130.211.0.0/22`, `35.191.0.0/16` | Load balancer and health checks. Without this rule every health check fails |
| `35.235.240.0/20` | Identity-Aware Proxy (IAP), for SSH without a public address |

- Choose machines by **service account**, not by tag. Anyone who may edit a VM can add a tag.
- Rules for the whole organization or a folder: **hierarchical firewall policies**. A project cannot undo them.

```bash
# Open to the world
gcloud compute firewall-rules list --filter='direction=INGRESS AND disabled=false AND sourceRanges:(0.0.0.0/0)' \
  --format='table(name,network,allowed[].map().firewall_rule().list())'
```

## Get in without a public address

```bash
gcloud compute ssh VM --zone=ZONE --tunnel-through-iap
gcloud compute start-iap-tunnel VM 5432 --local-host-port=localhost:5432 --zone=ZONE
```

It needs the firewall rule above, and the role `roles/iap.tunnelResourceAccessor`.

## Out to the internet

```bash
gcloud compute routers create nat-router --network=prod --region=europe-west1
gcloud compute routers nats create nat --router=nat-router --region=europe-west1 \
  --auto-allocate-nat-external-ips --nat-all-subnet-ip-ranges \
  --enable-dynamic-port-allocation --enable-logging --log-filter=ERRORS_ONLY
```

`OUT_OF_RESOURCES` in the NAT log means that a VM has no free ports. Raise the ports for each VM.

## Reach Google services privately

| Way | For |
|---|---|
| Private Google Access | VMs without a public address reach Cloud Storage, BigQuery and others. **Switch it on for every subnet**, it is free |
| Private Service Connect | An own private address for Google APIs, or for a service in another company |
| Private services access | Cloud SQL and Memorystore with a private address |
| VPC Service Controls | A fence around the data: [security.md](security.md#vpc-service-controls) |

## Load balancers

| | Reach | For |
|---|---|---|
| Global external Application | World | Web in several regions, CDN, Cloud Armor |
| Regional external Application | One region | Web with data that must stay |
| Internal Application | Inside | Between services |
| Network (passthrough or proxy) | Region or world | TCP, UDP |

The parts: forwarding rule, target proxy, URL map, **backend service**, health check, backends.

```bash
gcloud compute backend-services get-health BACKEND --global      # look here first
gcloud compute ssl-policies create modern --profile=RESTRICTED --min-tls-version=1.2
gcloud compute ssl-certificates list --format='table(name,type,managed.status,expireTime)'
```

## Cloud Armor

```bash
gcloud compute security-policies create web
gcloud compute security-policies rules create 1000 --security-policy=web --preview \
  --expression="evaluatePreconfiguredWaf('sqli-v33-stable', {'sensitivity': 1})" --action=deny-403
gcloud compute security-policies rules create 2000 --security-policy=web \
  --src-ip-ranges='*' --action=throttle --rate-limit-threshold-count=300 \
  --rate-limit-threshold-interval-sec=60 --conform-action=allow --exceed-action=deny-429 --enforce-on-key=IP
gcloud compute backend-services update BACKEND --global --security-policy=web
```

1. Start with `--preview`. It only logs.
2. Look at the logs for a week or two. Raise the sensitivity slowly.
3. Then `rules update 1000 --no-preview`.
4. Nobody may go **around** it. On Cloud Run set `--ingress=internal-and-cloud-load-balancing`.
