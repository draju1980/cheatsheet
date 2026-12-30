# GKE

[Back to Google Cloud](README.md)

Everything about Kubernetes itself is in [kubernetes/](../kubernetes/README.md).

## Autopilot or Standard

| | Autopilot | Standard |
|---|---|---|
| Nodes | Google runs them | You do |
| You pay for | What pods request | Nodes |
| Safe settings | On, and many cannot be switched off | You must choose them |
| Privileged pods, `hostPath` | Mostly blocked | Allowed |
| Use | **Start here** | Special agents, GPUs with own drivers, full control |

## A safe Standard cluster

```bash
gcloud iam service-accounts create gke-nodes
gcloud projects add-iam-policy-binding P --condition=None \
  --member=serviceAccount:gke-nodes@P.iam.gserviceaccount.com --role=roles/container.defaultNodeServiceAccount

gcloud container clusters create prod --region=europe-west1 --num-nodes=1 \
  --release-channel=regular \
  --network=prod --subnetwork=gke --enable-ip-alias \
  --enable-private-nodes --enable-dns-access --no-enable-ip-access \
  --enable-dataplane-v2 \
  --workload-pool=P.svc.id.goog \
  --service-account=gke-nodes@P.iam.gserviceaccount.com \
  --enable-shielded-nodes --shielded-secure-boot --shielded-integrity-monitoring \
  --database-encryption-key=projects/P/locations/europe-west1/keyRings/gke/cryptoKeys/etcd \
  --binauthz-evaluation-mode=PROJECT_SINGLETON_POLICY_ENFORCE \
  --logging=SYSTEM,WORKLOAD,API_SERVER --monitoring=SYSTEM \
  --security-group=gke-security-groups@example.com
```

| Setting | Why |
|---|---|
| `--region` | Control plane in three zones |
| `--enable-private-nodes` | Nodes have no public address. They need [NAT](networking.md#out-to-the-internet) |
| `--enable-dns-access`, `--no-enable-ip-access` | The API is reached by name, and **IAM decides**, from anywhere. No list of addresses, no bastion |
| `--enable-dataplane-v2` | Cilium. Network policies work without anything else |
| `--workload-pool` | Pods get their own rights, not those of the node |
| Own node service account | The default one often has `editor` |
| `--database-encryption-key` | Secrets in etcd encrypted with your KMS key |
| `--binauthz-evaluation-mode` | Only allowed images: [registry-build.md](registry-build.md#binary-authorization) |
| `--security-group` | Google Groups in RBAC. The group must have exactly the name `gke-security-groups@` |

`--num-nodes=1` with a region means one node **in each zone**, so three.

## Access

| Command | Use |
|---|---|
| `gcloud container clusters get-credentials prod --region=europe-west1 --dns-endpoint` | kubeconfig. Needs `gke-gcloud-auth-plugin` |
| `gcloud container clusters list --format='table(name,location,currentMasterVersion,releaseChannel.channel,status)'` | Clusters |
| `gcloud container clusters describe prod --region=europe-west1` | All settings |

IAM and RBAC **both** count. If one of them allows it, it is allowed.

| IAM role | Gives |
|---|---|
| `roles/container.clusterViewer` | May get credentials, sees nothing in the cluster. **Give this, and the rest with RBAC** |
| `roles/container.viewer` | Reads all namespaces, no Secrets |
| `roles/container.developer` | Changes everything in **all** namespaces, **with Secrets** |
| `roles/container.admin` | Everything |

Is the cluster open? In GKE, `system:authenticated` means **everybody with a Google account**. Never bind a role to it:

```bash
kubectl get clusterrolebindings,rolebindings -A -o json | jq -r '.items[]
  | select(any(.subjects[]?; .name=="system:authenticated" or .name=="system:anonymous" or .name=="system:unauthenticated"))
  | "\(.metadata.namespace // "-")\t\(.metadata.name)\t\(.roleRef.name)"'
```

Expect only `system:basic-user`, `system:discovery` and `system:public-info-viewer`.

## Rights for pods

Give the role directly to the Kubernetes service account. No Google service account, no key:

```bash
N=$(gcloud projects describe P --format='value(projectNumber)')
gcloud storage buckets add-iam-policy-binding gs://acme-orders --role=roles/storage.objectViewer \
  --member="principal://iam.googleapis.com/projects/$N/locations/global/workloadIdentityPools/P.svc.id.goog/subject/ns/shop/sa/web"
```

A few services do not support this. For them, link a Google service account with the annotation `iam.gke.io/gcp-service-account`, and give `roles/iam.workloadIdentityUser`.

Namespaces with the same name in two clusters of one project are the **same** identity. Use other projects for other environments.

Existing node pools need `--workload-metadata=GKE_METADATA`. Without it, pods still get the rights of the node.

## Node pools and upgrades

| Command | Use |
|---|---|
| `gcloud container node-pools list --cluster=C --region=R` | Pools |
| `gcloud container node-pools create spot --cluster=C --region=R --spot --enable-autoscaling --min-nodes=0 --max-nodes=10 --node-taints=spot=true:NoSchedule` | Cheap nodes for work that can stop |
| `gcloud container clusters upgrade C --region=R --master --cluster-version=1.37` | Control plane first |
| `gcloud container clusters upgrade C --region=R --node-pool=NP` | Then the nodes |
| `gcloud container operations list --filter='status=RUNNING'` | What is happening? |
| `gcloud container clusters update C --region=R --maintenance-window-start=2027-01-02T02:00:00Z --maintenance-window-end=2027-01-02T06:00:00Z --maintenance-window-recurrence='FREQ=WEEKLY;BYDAY=SA,SU'` | When it may update |

| Release channel | For |
|---|---|
| `rapid` | Test clusters |
| `regular` | Most |
| `stable`, `extended` | Slow, longer support |

GKE upgrades by itself. Prepare for it: two replicas, [disruption budgets](../kubernetes/resources/pod-disruption-budget.md), a maintenance window. Use other channels or windows for staging, so that problems show up there first.

## Runbook: ImagePullBackOff

```bash
kubectl describe pod POD | grep -A3 -i failed
```

| Message | Cause | Fix |
|---|---|---|
| `403 Forbidden`, `denied` | The **node** account cannot read the registry | `roles/artifactregistry.reader` on the repository for `gke-nodes@` |
| `not found` | Wrong name or tag | `gcloud artifacts docker tags list` |
| Name starts with `gcr.io` | Container Registry was shut down in 2025. Only works if it was moved | Use `REGION-docker.pkg.dev/...` |
| `i/o timeout` for Docker Hub | Private nodes without NAT | Cloud NAT, or a remote repository in Artifact Registry |
| `denied by ... Binary Authorization` | The policy works | Sign the image, do not switch it off |

## Other problems

| Problem | Fix |
|---|---|
| Pod gets 403 from a Google API | `kubectl exec POD -- curl -sH 'Metadata-Flavor: Google' http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/email` shows who it is |
| `IP_SPACE_EXHAUSTED` | The range for pods is full. Add another pod range to the subnet and the cluster |
| `GCE quota exceeded` | [Limits](troubleshooting.md#messages) |
| Ingress stays without an address | `kubectl describe ingress`, often the health check path or the firewall |
| `gke-gcloud-auth-plugin not found` | `gcloud components install gke-gcloud-auth-plugin`, or the package of the same name |
