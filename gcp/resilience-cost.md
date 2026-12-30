# Resilience and cost

[Back to Google Cloud](README.md)

## Stay up

| Resource | One zone | Regional |
|---|---|---|
| VMs | Single VM | Regional managed instance group |
| GKE | Zonal cluster | `--region` |
| Cloud SQL | `ZONAL` | `REGIONAL` |
| Disk | Normal | Regional disk: two zones |
| Cloud Run, Cloud Storage in a region | | Always regional |

For the loss of a **region**: dual-region or multi-region buckets, a Cloud SQL replica in another region, images and secrets in both, and the global load balancer in front.

RTO, RPO and the four strategies are explained in [aws/resilience-cost.md](../aws/resilience-cost.md#disaster-recovery). They are the same here.

## Backup

- **Backup and DR** vaults: nobody can delete a backup before its time, not even an owner. This is your protection against ransomware.
- Copies in another project, with other admins.
- Backup for GKE for cluster objects and volumes.
- **Practise the restore.**

A deleted **project** can come back for 30 days: `gcloud projects undelete P`. Some data in it, such as Cloud Storage, can be gone earlier. Protect important projects:

```bash
gcloud alpha resource-manager liens create --project=P \
  --restrictions=resourcemanager.projects.delete --reason='production'
```

## Lower the bill

| Step | Do |
|---|---|
| 1. See it | **Export the bill to BigQuery** now. It does not fill in the past. Labels for `team` and `env` |
| 2. Delete | Disks without a VM, unused addresses, old snapshots, idle projects |
| 3. Smaller | Recommender. `e2`, `n4` or ARM (`c4a`, `t2a`) |
| 4. Switch off | Instance schedules for test VMs. Cloud Run and Autopilot cost little when idle |
| 5. Move | Storage classes, lifecycle |
| 6. Logs | Exclude health checks, shorter storage |
| 7. Commit | Committed use discounts, **last**. Spot VMs for CI and batch |

Google gives a discount by itself for some VM types that run most of the month.

```bash
gcloud compute addresses list --filter='status=RESERVED' --format='table(name,region.basename(),address)'
gcloud compute disks list --filter='-users:*' --format='table(name,zone.basename(),sizeGb)'
gcloud recommender recommendations list --recommender=google.compute.instance.MachineTypeRecommender \
  --location=europe-west1-b --format='table(description)'
```

Which services cost the most? With the export:

```sql
SELECT service.description AS service, project.id AS project,
       ROUND(SUM(cost) + SUM(IFNULL((SELECT SUM(c.amount) FROM UNNEST(credits) c), 0)), 2) AS net
FROM `P.billing.gcp_billing_export_v1_XXXXXX`
WHERE usage_start_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
GROUP BY service, project
ORDER BY net DESC
LIMIT 20;
```

## Budgets

```bash
gcloud billing budgets create --billing-account=BILLING_ID --display-name=shop-prod \
  --budget-amount=1000EUR --filter-projects=projects/P \
  --threshold-rule=percent=0.5 --threshold-rule=percent=0.9 --threshold-rule=percent=1.0,basis=forecasted-spend
```

A budget only **sends messages**. It stops nothing. What really limits: quotas, `--max-instances`, `--maximum_bytes_billed`. For test projects, a function can switch off billing, but then everything stops and data can be lost.

## Runbook: the bill jumped

1. **An attack?** GPUs, many VMs in strange regions, many AI calls: go to [a service account key leaked](security.md#runbook-a-service-account-key-leaked). Check [API keys](security.md#api-keys) too.
2. Billing reports: group by service, then SKU, then project. Look at the day it started.
3. The usual suspects: a BigQuery query without a partition filter, logs in debug mode, traffic between regions, NAT, Cloud Run that calls itself, forgotten test systems.
4. Fix it, then set a quota so that it cannot happen again.
