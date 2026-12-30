# Google Cloud (GCP)

[Back to all topics](../README.md)

## Files

| File | Covers |
|---|---|
| [iam.md](iam.md) | Roles, service accounts, login without keys, finding too many rights |
| [networking.md](networking.md) | VPC, firewall, NAT, private access, load balancers, Cloud Armor |
| [gke.md](gke.md) | Kubernetes on Google Cloud: safe cluster, access, node pools, upgrades |
| [compute.md](compute.md) | VMs, instance groups, Cloud Run, functions |
| [storage.md](storage.md) | Cloud Storage buckets, disks, snapshots |
| [databases.md](databases.md) | Cloud SQL, Spanner, Firestore, BigQuery |
| [secrets-kms.md](secrets-kms.md) | Secret Manager, Cloud KMS |
| [registry-build.md](registry-build.md) | Artifact Registry, Cloud Build, Binary Authorization |
| [monitoring.md](monitoring.md) | Cloud Logging, audit logs, alerts |
| [security.md](security.md) | Baseline, organization policies, VPC Service Controls, incident runbooks |
| [resilience-cost.md](resilience-cost.md) | Zones and regions, backup, cost |
| [troubleshooting.md](troubleshooting.md) | Runbooks: permission denied, no internet, load balancer errors |

## Order of things

```text
Organization            your domain, rules for everything
  Folder                team or environment
    Project             resources, APIs, bill, limits
      Resource
```

Rights and policies go **down**. A right given on the organization cannot be taken away in a project, unless you use a deny policy.

A project is the wall between environments. Use one for each app **and** environment. It has three names: the **ID** (`shop-prod-4821`, for commands, never changes), the **number**, and the display name.

## Where am I?

```bash
gcloud auth list                                  # which account?
gcloud config list                                # project, region
gcloud config configurations list                 # named sets of settings
gcloud config configurations create prod
gcloud config set project shop-prod-4821
gcloud projects describe shop-prod-4821 --format='value(projectNumber)'
```

There are **two logins**. This confuses many people:

| Command | Used by |
|---|---|
| `gcloud auth login` | The `gcloud` command |
| `gcloud auth application-default login` | Terraform, SDKs, your own code |

| Option | Use |
|---|---|
| `--project=ID` | Say it in scripts, do not trust the default |
| `--format='value(name)'` | One value, for scripts. Also `json`, `yaml`, `table(name,zone)` |
| `--filter='labels.env=prod'` | Choose |
| `--quiet` | No questions. **Dangerous with delete** |
| `--impersonate-service-account=SA` | Work as a service account, without a key |
| `gcloud services enable compute.googleapis.com` | Each API must be switched on in each project |

## Compared with AWS and Azure

| Google Cloud | AWS | Azure |
|---|---|---|
| Project | Account | Subscription |
| Folder, organization | OU, organization | Management group |
| Service account | IAM role | Managed identity |
| Organization policy | SCP, in part | Azure Policy |
| VPC (**global**), firewall rule | VPC, security group | VNet, NSG |
| Cloud Load Balancing | ALB, NLB | Application Gateway, Front Door |
| Cloud Armor | WAF, Shield | WAF |
| Cloud Storage | S3 | Blob Storage |
| Cloud SQL | RDS | Azure SQL, PostgreSQL |
| Secret Manager, Cloud KMS | Secrets Manager, KMS | Key Vault |
| GKE, Artifact Registry | EKS, ECR | AKS, ACR |
| Cloud Run | Fargate, App Runner, Lambda | Container Apps, Functions |
| Cloud Audit Logs | CloudTrail | Activity log |
| Security Command Center | Security Hub, GuardDuty | Defender for Cloud |

Two big differences to AWS: the **network is global**, subnets are regional and cover all zones. And a firewall rule belongs to the network, not to the machine.

## Problem to runbook

| Problem | Go to |
|---|---|
| `PERMISSION_DENIED`, 403 | [troubleshooting.md](troubleshooting.md#runbook-permission-denied) |
| `API has not been used in project` | [troubleshooting.md](troubleshooting.md#messages) |
| VM has no internet, or no way in | [troubleshooting.md](troubleshooting.md#runbook-vm-not-reachable) |
| 502 from the load balancer | [troubleshooting.md](troubleshooting.md#runbook-load-balancer-errors) |
| `ImagePullBackOff` on GKE | [gke.md](gke.md#runbook-imagepullbackoff) |
| A service account key leaked | [security.md](security.md#runbook-a-service-account-key-leaked) |
| The bill jumped | [resilience-cost.md](resilience-cost.md#runbook-the-bill-jumped) |

## A typical web application

```text
Cloud DNS -> global load balancer + Cloud Armor + managed certificate
               -> Cloud Run, or GKE in private subnets
                    -> Cloud SQL (private address, regional)
                    -> Cloud Storage, Memorystore
Secret Manager, KMS, audit logs, Security Command Center.  All built with Terraform.
```
