# Databases

[Back to AWS](README.md)

## Which one

| Service | For |
|---|---|
| RDS | PostgreSQL, MySQL, SQL Server, Oracle |
| Aurora | PostgreSQL or MySQL, faster failover, more replicas |
| DynamoDB | Key and value, huge scale, no joins. You design for your queries |
| ElastiCache | Cache, sessions |

## Multi-AZ is not a read replica

| | Multi-AZ | Read replica |
|---|---|---|
| For | Staying up | More reading |
| Copies | At once (synchronous) | A little later |
| Failover | By itself, same address | You promote it by hand (RDS) |
| Can you read from it? | No, with one standby | Yes |
| Other region | No | Yes |

Neither is a **backup**. A `DELETE` without `WHERE` is copied everywhere at once.

## Commands

| Command | Use |
|---|---|
| `aws rds describe-db-instances --query 'DBInstances[].[DBInstanceIdentifier,Engine,EngineVersion,MultiAZ,PubliclyAccessible,StorageEncrypted,BackupRetentionPeriod]' --output table` | **The most important settings at once** |
| `aws rds create-db-snapshot --db-instance-identifier D --db-snapshot-identifier before-change` | Snapshot |
| `aws rds restore-db-instance-to-point-in-time --source-db-instance-identifier D --target-db-instance-identifier D-restored --restore-time 2026-12-29T10:00:00Z` | Back to a minute. Makes a **new** database |
| `aws rds reboot-db-instance --db-instance-identifier D --force-failover` | Test the failover |
| `aws rds describe-events --source-identifier D --source-type db-instance --duration 1440` | Last 24 hours |
| `aws rds describe-pending-maintenance-actions` | Updates that wait |

## Security

| Setting | Good |
|---|---|
| `PubliclyAccessible` | `false`, in a private subnet |
| Security group | Only from the security group of the app |
| Encryption | On from the start. Later it needs a copy of the database |
| Password | `--manage-master-user-password`: Secrets Manager keeps and rotates it |
| Sign-in | IAM authentication for people: tokens that last 15 minutes |
| TLS | `rds.force_ssl = 1` (PostgreSQL), and the client checks the certificate: `sslmode=verify-full` |
| Snapshots | Never public. A copy in another account |
| `deletion-protection` | On |
| Logs | To CloudWatch, with `pgaudit` for sensitive data |

```bash
# Public databases. Must be empty
aws rds describe-db-instances --query 'DBInstances[?PubliclyAccessible].DBInstanceIdentifier' --output text

# Snapshots that anyone can copy. Must print nothing
for s in $(aws rds describe-db-snapshots --snapshot-type manual --query 'DBSnapshots[].DBSnapshotIdentifier' --output text); do
  aws rds describe-db-snapshot-attributes --db-snapshot-identifier "$s" \
    --query 'DBSnapshotAttributesResult.DBSnapshotAttributes[?AttributeName==`restore`].AttributeValues[]' --output text \
    | grep -qw all && echo "PUBLIC: $s"
done
```

## Reach a private database

```bash
aws ssm start-session --target i-ID --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters '{"host":["DB_ENDPOINT"],"portNumber":["5432"],"localPortNumber":["5433"]}'

export PGPASSWORD=$(aws rds generate-db-auth-token --hostname DB_ENDPOINT --port 5432 --username alice)
psql "host=localhost port=5433 user=alice dbname=shop sslmode=require"
```

`verify-full` fails here, because the name is `localhost`. Add `DB_ENDPOINT` to `/etc/hosts` for `127.0.0.1` if you need it.

## DynamoDB

- Turn on point-in-time recovery and deletion protection.
- On-demand capacity for uneven load.
- `scan` reads the whole table and costs a lot. Use `query`.
- One key that gets all the traffic is slowed down. Spread the keys.

## Problem to fix

| Problem | Check |
|---|---|
| Cannot connect, timeout | Security group, subnet, route |
| `too many connections` | Connection pool, or RDS Proxy. Often with Lambda |
| Slow | Performance Insights: which query? |
| Storage full | The database stops. Turn on storage autoscaling, set an alarm |
| Replica is behind | One long write, or the replica is too small |
