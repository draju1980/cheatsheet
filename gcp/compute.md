# VMs, Cloud Run, functions

[Back to Google Cloud](README.md)

## Which one

| Service | You look after | Good for |
|---|---|---|
| **Cloud Run** | A container | Web services, APIs, jobs. Scales to zero |
| Cloud Run functions | Code only | Small reactions to events |
| GKE | Kubernetes | Many services, special needs |
| Compute Engine | Everything | Special software |

## Compute Engine

| Command | Use |
|---|---|
| `gcloud compute instances list --format='table(name,zone.basename(),machineType.basename(),status,networkInterfaces[0].accessConfigs[0].natIP)'` | List, with public addresses |
| `gcloud compute ssh VM --zone=Z --tunnel-through-iap` | Shell without a public address |
| `gcloud compute instances get-serial-port-output VM --zone=Z` | Boot log |
| `gcloud compute instances stop VM --zone=Z` | Stop. Disks still cost money |
| `gcloud compute instances describe VM --zone=Z --format='value(serviceAccounts)'` | Which identity? |
| `gcloud compute os-config patch-jobs execute --instance-filter-all --dry-run` | Patch all machines |

Create one safely:

```bash
gcloud compute instances create app-1 --zone=europe-west1-b --machine-type=e2-medium \
  --image-family=debian-12 --image-project=debian-cloud \
  --subnet=app --no-address \
  --service-account=web@P.iam.gserviceaccount.com --scopes=cloud-platform \
  --shielded-secure-boot --shielded-vtpm --shielded-integrity-monitoring \
  --metadata=enable-oslogin=TRUE,block-project-ssh-keys=TRUE,serial-port-enable=FALSE
```

| Setting | Why |
|---|---|
| `--no-address` | Not reachable from the internet |
| Own `--service-account` | Not the default one |
| `--scopes=cloud-platform` | Scopes are an old second gate. Open it, and decide with **IAM roles** |
| `enable-oslogin=TRUE` | SSH with IAM. No keys in the metadata. Set it for the whole project |
| Shielded VM | The start-up was not changed |

The metadata server gives the token of the service account to **every** process on the VM. A web bug that fetches addresses (SSRF) can reach it, though Google asks for the header `Metadata-Flavor: Google`. Give the account few rights.

## Managed instance groups

| Command | Use |
|---|---|
| `gcloud compute instance-groups managed list-instances MIG --region=R` | State of each VM |
| `gcloud compute instance-groups managed rolling-action start-update MIG --region=R --version=template=T2 --max-surge=3 --max-unavailable=0` | New version, step by step |
| `gcloud compute instance-groups managed list-errors MIG --region=R` | **Why** does it not start VMs? |
| `gcloud compute instance-groups managed set-autoscaling MIG --region=R --min-num-replicas=3 --max-num-replicas=20 --target-load-balancing-utilization=0.7` | Scale |

Set a health check for auto-healing, with a longer delay than the start takes. Otherwise the VMs are deleted before they are ready, again and again.

## Cloud Run

```bash
gcloud run deploy shop-api --region=europe-west1 \
  --image=europe-west1-docker.pkg.dev/P/shop/api@sha256:DIGEST \
  --service-account=web@P.iam.gserviceaccount.com \
  --no-allow-unauthenticated --ingress=internal-and-cloud-load-balancing \
  --set-secrets=DB_PASSWORD=db-password:3 \
  --cpu=1 --memory=512Mi --concurrency=80 --min-instances=1 --max-instances=20 \
  --no-traffic --tag=next
```

| Setting | Why |
|---|---|
| `--no-allow-unauthenticated` | Callers need `roles/run.invoker`. `--allow-unauthenticated` is **public** |
| `--ingress` | Nobody can go around the load balancer and Cloud Armor |
| `--set-secrets` | From Secret Manager. Fix the version, not `latest` |
| `--max-instances` | Protects the database and your bill |
| `--no-traffic --tag=next` | The new version runs, with its own address, and gets no visitors yet |

Release in steps:

```bash
gcloud run services update-traffic shop-api --region=R --to-tags=next=10
gcloud run services update-traffic shop-api --region=R --to-latest
gcloud run revisions list --service=shop-api --region=R
gcloud run services update-traffic shop-api --region=R --to-revisions=shop-api-00041-abc=100     # back
```

Call a private service:

```bash
curl -H "Authorization: Bearer $(gcloud auth print-identity-token)" https://SERVICE_URL/health
gcloud run services proxy shop-api --region=R --port=8080
```

```bash
# Which services are public?
for s in $(gcloud run services list --format='csv[no-heading](metadata.name,region)'); do
  gcloud run services get-iam-policy "${s%,*}" --region="${s#*,}" --format=json | grep -q allUsers && echo "PUBLIC $s"
done
```

| Problem | Fix |
|---|---|
| `failed to start and listen on the port defined by the PORT` | Listen on `0.0.0.0:$PORT`, not `localhost`. See the log for a crash |
| 403 | `run.invoker` is missing, or `--ingress` blocks it |
| 429, 500 under load | `--max-instances` reached, or too little memory |
| First request is slow | `--min-instances=1`, `--cpu-boost` |
| Work after the answer stops | The CPU sleeps then: `--no-cpu-throttling`, or a Cloud Run job |
| Cannot reach a private address | Direct VPC egress: `--network`, `--subnet` |

Jobs for batch and migrations: `gcloud run jobs deploy`, then `gcloud run jobs execute NAME --wait`.
