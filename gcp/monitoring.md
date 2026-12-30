# Cloud Logging, audit logs, alerts

[Back to Google Cloud](README.md)

## Audit logs

Who did what?

| Log | Holds | On? | Kept |
|---|---|---|---|
| **Admin Activity** | Changes | Always, cannot be switched off | 400 days |
| System Event | Changes made by Google | Always | 400 days |
| Policy Denied | Refused by VPC Service Controls | Always | 30 days |
| **Data Access** | Who **read** data or settings | **Off**, except BigQuery | 30 days |

Switch on Data Access for Secret Manager, KMS, IAM, Cloud Storage with sensitive data. It can be a lot of data and cost money. Do it in the IAM policy of the organization, under `auditConfigs`:

```yaml
auditConfigs:
  - service: secretmanager.googleapis.com
    auditLogConfigs:
      - logType: DATA_READ
      - logType: DATA_WRITE
      - logType: ADMIN_READ
```

## Search

```bash
# Who changed rights in the last day?
gcloud logging read 'log_id("cloudaudit.googleapis.com/activity") AND protoPayload.methodName:"SetIamPolicy"' \
  --freshness=1d --format='table(timestamp,protoPayload.authenticationInfo.principalEmail,protoPayload.requestMetadata.callerIp,protoPayload.resourceName)'

# Everything one identity did
gcloud logging read 'log_id("cloudaudit.googleapis.com/activity") AND protoPayload.authenticationInfo.principalEmail="SA_EMAIL"' \
  --freshness=7d --format='table(timestamp,protoPayload.methodName,protoPayload.requestMetadata.callerIp,protoPayload.resourceName)'

# Who deleted something?
gcloud logging read 'log_id("cloudaudit.googleapis.com/activity") AND protoPayload.methodName:"delete"' \
  --freshness=2d --limit=50 --format='table(timestamp,protoPayload.authenticationInfo.principalEmail,protoPayload.methodName,protoPayload.resourceName)'

# Errors of a Cloud Run service
gcloud logging read 'resource.type="cloud_run_revision" AND resource.labels.service_name="shop-api" AND severity>=ERROR' \
  --freshness=1h --limit=20
```

`gcloud logging read` looks back only **one day** without `--freshness`.

| In a query | Means |
|---|---|
| `=` | Exactly |
| `:` | Contains |
| `=~` | Regular expression |
| `severity>=ERROR` | This level and worse |
| `log_id("...")` | One log. Makes it fast |

## Keep the logs safe

One sink for the organization, to a project that others cannot reach:

```bash
gcloud logging sinks create org-audit \
  storage.googleapis.com/acme-audit-logs \
  --organization=ORG --include-children \
  --log-filter='log_id("cloudaudit.googleapis.com/activity") OR log_id("cloudaudit.googleapis.com/data_access") OR log_id("cloudaudit.googleapis.com/policy")'
```

The command prints a `writerIdentity`. Give it `roles/storage.objectCreator` on the bucket, or **nothing arrives**. Put a locked retention policy on the bucket.

For searching, send them to a log bucket with Log Analytics (SQL), or to BigQuery.

Exclusions save money: health checks and debug logs. Never exclude audit logs.

## Events to get a message for

| Event | Why |
|---|---|
| `SetIamPolicy` with `owner`, `editor` or `allUsers` | More rights, or public |
| `CreateServiceAccountKey` | A way back in |
| `google.iam.admin.v1.CreateServiceAccount` | |
| Organization policy changed | A guard rail is gone |
| Log sink changed or deleted | Someone hides tracks |
| Firewall rule with `0.0.0.0/0` | Open |
| KMS key version destroyed | Data will be lost |
| Break-glass account used | Should never happen |
| VPC Service Controls refusals | Somebody tries to take data out |

```bash
gcloud logging metrics create iam-owner-granted --description='owner role given' \
  --log-filter='log_id("cloudaudit.googleapis.com/activity") AND protoPayload.methodName:"SetIamPolicy" AND protoPayload.serviceData.policyDelta.bindingDeltas.action="ADD" AND protoPayload.serviceData.policyDelta.bindingDeltas.role="roles/owner"'
```

Then make an alert on this metric, or a **log-based alert** directly from the query in the console.

## Metrics and alerts

| Watch | With |
|---|---|
| Is it up? | Uptime check from several places |
| Is it slow or failing? | Load balancer: `https/request_count` with 5xx, `https/total_latencies` |
| Are we keeping our promise? | An SLO with a burn rate alert. Better than fixed limits |
| Will it run out? | Disk of Cloud SQL, quotas |

Metrics can be asked with **PromQL**. On GKE use Managed Service for Prometheus.

Inside a VM you see memory and disk only with the **Ops Agent**.
