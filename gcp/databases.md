# Databases and BigQuery

[Back to Google Cloud](README.md)

| Service | For |
|---|---|
| Cloud SQL | PostgreSQL, MySQL, SQL Server |
| AlloyDB | PostgreSQL, faster, for large systems |
| Spanner | Relational, world-wide, very large |
| Firestore | Documents, mobile apps |
| Bigtable | Huge amounts of key and value, time series |
| Memorystore | Redis, Valkey |
| BigQuery | Analysis of large data |

## Cloud SQL

```bash
gcloud sql instances create orders --database-version=POSTGRES_17 --region=europe-west1 \
  --edition=ENTERPRISE --tier=db-custom-2-8192 \
  --availability-type=REGIONAL --no-assign-ip --network=projects/P/global/networks/prod \
  --ssl-mode=ENCRYPTED_ONLY \
  --backup-start-time=02:00 --enable-point-in-time-recovery --retained-backups-count=30 \
  --database-flags=cloudsql.iam_authentication=on,cloudsql.enable_pgaudit=on \
  --storage-auto-increase --deletion-protection
```

| Setting | Why |
|---|---|
| `REGIONAL` | A second machine in another zone. Changes over by itself. **Not a backup** |
| `--no-assign-ip` | No public address |
| `--ssl-mode` | Refuses connections without TLS |
| `iam_authentication` | People and apps log in with IAM. No passwords |
| Point-in-time recovery | Back to any minute |
| `--deletion-protection` | Must be switched off before a delete |

| Command | Use |
|---|---|
| `gcloud sql instances list --format='table(name,databaseVersion,settings.availabilityType,settings.ipConfiguration.ipv4Enabled,settings.ipConfiguration.sslMode)'` | **The most important settings at once** |
| `gcloud sql users create alice@example.com --instance=orders --type=cloud_iam_user` | IAM user |
| `gcloud sql backups create --instance=orders` | Backup now |
| `gcloud sql instances clone orders orders-restored --point-in-time=2026-12-29T10:00:00Z` | Back to a minute. Makes a **new** instance |
| `gcloud sql instances failover orders` | Test the change-over |
| `gcloud sql operations list --instance=orders --limit=10` | What happened? |

An IAM user has no rights **in** the database yet. Give them with `GRANT`.

Open to the world? This must be empty:

```bash
gcloud sql instances list --filter='settings.ipConfiguration.authorizedNetworks.value:0.0.0.0/0' --format='value(name)'
```

### Connect

```bash
cloud-sql-proxy --private-ip --auto-iam-authn P:europe-west1:orders --port=5432
psql 'host=127.0.0.1 port=5432 user=alice@example.com dbname=shop sslmode=disable'
```

The Auth Proxy encrypts the way to the database by itself, so `sslmode=disable` is right **here only**. You need `roles/cloudsql.client` and `roles/cloudsql.instanceUser`, and a way into the VPC.

| Problem | Fix |
|---|---|
| Timeout | Private address: you are not in the VPC. Or private services access is missing |
| `cloudsql.instances.get` 403 | `roles/cloudsql.client`, and the Cloud SQL Admin API must be on |
| `too many connections` | Connection pool. Often with many Cloud Run instances: lower `--max-instances` |
| `password authentication failed` for an IAM user | Name of a service account without `.gserviceaccount.com`, in PostgreSQL |

## BigQuery

| Command | Use |
|---|---|
| `bq ls --project_id=P` | Datasets |
| `bq show --schema --format=prettyjson P:DS.T` | Columns |
| `bq query --use_legacy_sql=false --dry_run 'SELECT ...'` | **How much would it read?** You pay for that |
| `bq query --use_legacy_sql=false --maximum_bytes_billed=10000000000 'SELECT ...'` | Stop above 10 GB |
| `bq show --format=prettyjson P:DS` | Settings and rights of a dataset |

- `SELECT *` reads all columns, and `LIMIT` does **not** make it cheaper.
- Partition by date, and force a filter: `--require_partition_filter`.
- Set a daily limit for each user under Quotas.
- Rights: `roles/bigquery.dataViewer` on a **dataset** to read, and `roles/bigquery.jobUser` on the project to run queries.
- Personal data: policy tags for columns, rules for rows, and Sensitive Data Protection to find it.
- Deleted a table? Up to seven days back:

  ```sql
  CREATE TABLE ds.t_restored AS
  SELECT * FROM ds.t FOR SYSTEM_TIME AS OF TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 1 HOUR);
  ```

  This works for changed rows. For a table that is gone: `bq cp ds.t@-3600000 ds.t_restored`.
