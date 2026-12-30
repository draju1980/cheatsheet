# Resilience and cost

[Back to AWS](README.md)

## Disaster recovery

| | Means |
|---|---|
| RTO | How long may it be down? |
| RPO | How much data may be lost, in time? |

The business decides these, for each system.

| Strategy | Back in | Cost |
|---|---|---|
| Backup and restore | Hours | $ |
| Pilot light: data is copied, servers are off | Tens of minutes | $$ |
| Warm standby: small copy runs | Minutes | $$$ |
| Active in two regions | Seconds | $$$$ |

- Backups in **another account**, with a vault lock. Whoever takes over your account cannot delete them. This is your protection against ransomware.
- Copy them to another region.
- **Practise the restore.** A plan nobody has tried does not work.

```bash
aws backup list-backup-jobs --by-state FAILED --query 'BackupJobs[].[ResourceArn,StatusMessage]' --output table
aws backup list-recovery-points-by-backup-vault --backup-vault-name V --query 'RecoveryPoints[].[CreationDate,ResourceArn,Status]' --output table
```

## Route 53

| Routing | Does |
|---|---|
| Simple | One answer |
| Weighted | 90% here, 10% there |
| Latency | The fastest region |
| Failover | The second one when the health check fails |
| Geolocation | By country |
| Multivalue | Several healthy addresses |

- An `alias` record is free and works at the top of the domain. A `CNAME` does not.
- Low TTL (60 seconds) on records that must switch quickly.
- **Dangling records:** delete the DNS record **before** the bucket, load balancer or IP address. If not, someone else can take that name and speak for your domain.

```bash
aws route53 list-resource-record-sets --hosted-zone-id Z --query "ResourceRecordSets[?Type=='CNAME'].[Name,ResourceRecords[0].Value]" --output text
```

## Lower the bill

| Step | Do |
|---|---|
| 1. See it | Cost Explorer, tags for team and environment, budgets, anomaly alarm |
| 2. Delete | Unused disks, old snapshots, idle load balancers, public IPv4 addresses, old log groups |
| 3. Make it smaller | Compute Optimizer, Graviton, `gp3` instead of `gp2` |
| 4. Switch off | Test systems at night and at weekends: about 65% less |
| 5. Move | S3 lifecycle, log retention |
| 6. Traffic | **Gateway endpoints** for S3 and DynamoDB are free. NAT gateways charge for each GB |
| 7. Commit | Savings Plans, **last**, when the size is right. Spot for CI and batch |

```bash
aws ce get-cost-and-usage --time-period Start=2026-12-01,End=2026-12-29 --granularity MONTHLY \
  --metrics UnblendedCost --group-by Type=DIMENSION,Key=SERVICE \
  --query 'reverse(sort_by(ResultsByTime[0].Groups,&to_number(Metrics.UnblendedCost.Amount)))[:10].[Keys[0],Metrics.UnblendedCost.Amount]' --output table
aws ec2 describe-addresses --query 'Addresses[?!AssociationId].[PublicIp,AllocationId]' --output table
```

## Runbook: the bill jumped

1. **Could it be an attack?** EC2 or GPU servers in a region you never use, many Lambda or AI calls: go to [an access key leaked](security.md#runbook-an-access-key-leaked).
2. Cost Explorer, by day. Then group by service, account, region, usage type.
3. The usual suspects: NAT traffic, logs in debug mode, a loop between Lambda and S3, forgotten test servers, snapshots, traffic between zones.
4. Fix it, then add an alarm that would have told you on the first day.
