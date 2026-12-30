# CloudWatch and CloudTrail

[Back to AWS](README.md)

| | CloudWatch | CloudTrail |
|---|---|---|
| Answers | How is it doing? | **Who** did **what**, when, from where? |
| Holds | Metrics, logs, alarms | API calls |

## CloudTrail

```bash
# Who changed this security group?
aws cloudtrail lookup-events --lookup-attributes AttributeKey=ResourceName,AttributeValue=sg-ID \
  --query 'Events[].[EventTime,EventName,Username]' --output table

# Everything one user or session did
aws cloudtrail lookup-events --lookup-attributes AttributeKey=Username,AttributeValue=NAME \
  --query 'Events[].[EventTime,EventName,EventSource]' --output table

# One kind of action, with address
aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=ConsoleLogin \
  --query 'Events[].CloudTrailEvent' --output text | tr '\t' '\n' \
  | jq -r '[.eventTime, .userIdentity.arn, .sourceIPAddress, .responseElements.ConsoleLogin] | @tsv'
```

`lookup-events` covers 90 days, one region, and only management events. IAM events are in `us-east-1`.

Set it up properly:

- [ ] One trail for the whole organization, all regions
- [ ] To a bucket in a **separate log account**, with Object Lock
- [ ] Log file validation on
- [ ] Data events for sensitive buckets and Lambda
- [ ] An SCP that stops anyone from turning it off
- [ ] An alarm on `StopLogging` and `DeleteTrail`

## Search the trail with Athena

```sql
SELECT eventtime, useridentity.arn, eventname, sourceipaddress, errorcode
FROM cloudtrail_logs
WHERE eventtime > '2026-12-01'
  AND errorcode IN ('AccessDenied', 'Client.UnauthorizedOperation')
ORDER BY eventtime DESC
LIMIT 100;
```

## Events to get a message for

| Event | Why |
|---|---|
| Root sign-in | Should never happen |
| Console sign-in without MFA | |
| `StopLogging`, `DeleteTrail`, `DeleteDetector`, `DeleteFlowLogs` | Someone hides tracks |
| `CreateAccessKey`, `CreateUser`, `CreateLoginProfile` | A way back in |
| `AttachRolePolicy`, `PutRolePolicy` with admin rights | More rights |
| `AuthorizeSecurityGroupIngress` with `0.0.0.0/0` | Opened to the world |
| `PutBucketPolicy`, `DeletePublicAccessBlock` | Data made public |
| `ScheduleKeyDeletion` | Data will be lost |
| Many `AccessDenied` from one identity | Somebody tries what a stolen key can do |

Send them with EventBridge:

```json
{
  "source": ["aws.iam"],
  "detail-type": ["AWS API Call via CloudTrail"],
  "detail": { "eventName": ["CreateAccessKey", "CreateUser", "AttachUserPolicy"] }
}
```

IAM is a global service. The rule must be in `us-east-1`.

## CloudWatch Logs

| Command | Use |
|---|---|
| `aws logs tail /aws/lambda/F --follow --since 10m` | Live |
| `aws logs filter-log-events --log-group-name G --filter-pattern ERROR` | Search |
| `aws logs put-retention-policy --log-group-name G --retention-in-days 90` | The default is **for ever**, and you pay |
| `aws logs describe-log-groups --query 'logGroups[?!retentionInDays].logGroupName'` | Without a limit |

Logs Insights:

```text
fields @timestamp, @message
| filter @message like /(?i)error|exception/
| stats count() as errors by bin(5m)
| sort errors desc
```

## Alarms worth having

| Alarm | On |
|---|---|
| ALB `HTTPCode_ELB_5XX_Count`, `UnHealthyHostCount` | Site is down |
| ALB `TargetResponseTime` p99 | Site is slow |
| RDS `FreeStorageSpace`, `DatabaseConnections`, `CPUUtilization` | Before it stops |
| Lambda `Errors`, `Throttles` | |
| SQS `ApproximateAgeOfOldestMessage` | The worker is stuck |
| NAT gateway `ErrorPortAllocation` | Out of ports |
| Billing anomaly | Often the **first** sign of a stolen key |

Alarm on what users feel, with an action and an owner. Set "missing data" to "bad" when no data means that it is dead.
