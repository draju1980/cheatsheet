# AWS security

[Back to AWS](README.md)

## Baseline for every account

- [ ] Root: hardware MFA, no access keys, address of a group mailbox
- [ ] People through IAM Identity Center with MFA. No IAM users
- [ ] Separate accounts: production, staging, security, logs
- [ ] CloudTrail for the organization, to the log account
- [ ] GuardDuty, Security Hub, Config, Access Analyzer in **all** regions
- [ ] S3 public access blocked for the account
- [ ] EBS encryption by default, IMDSv2 by default
- [ ] Unused regions closed with an SCP
- [ ] Budget and anomaly alarm
- [ ] Security contact is set, and someone reads that mailbox

Check them all with one tool: [Prowler](../devsecops/prowler.md).

## Services

| Service | Does |
|---|---|
| GuardDuty | Finds attacks in logs: mining, strange calls, stolen credentials. **Turn it on first** |
| Security Hub | One list with the findings of all services, and a score |
| Config | History of each resource, and rules |
| Inspector | CVEs on EC2, in ECR images and in Lambda |
| Access Analyzer | What is open to the outside, and unused rights |
| Macie | Personal data in S3 |
| Detective | Helps you to investigate |
| WAF, Shield | Protects web apps |
| Network Firewall, DNS Firewall | Controls outgoing traffic |

```bash
aws guardduty list-detectors                              # empty: it is off
D=$(aws guardduty list-detectors --query 'DetectorIds[0]' --output text)
aws guardduty list-findings --detector-id "$D" \
  --finding-criteria '{"Criterion":{"severity":{"Gte":7},"service.archived":{"Eq":["false"]}}}' \
  --query FindingIds --output text

# Security groups open to the world
aws ec2 describe-security-groups --filters Name=ip-permission.cidr,Values=0.0.0.0/0 \
  --query 'SecurityGroups[].[GroupId,GroupName,IpPermissions[?IpRanges[?CidrIp==`0.0.0.0/0`]].FromPort|[]]' --output json | jq -c '.[]'
```

## Guard rails with SCPs

An SCP limits everybody in the account, also administrators. It gives no rights.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ProtectLogging",
      "Effect": "Deny",
      "Action": [
        "cloudtrail:StopLogging",
        "cloudtrail:DeleteTrail",
        "guardduty:DeleteDetector",
        "config:StopConfigurationRecorder",
        "s3:PutAccountPublicAccessBlock"
      ],
      "Resource": "*",
      "Condition": {
        "ArnNotLike": { "aws:PrincipalArn": "arn:aws:iam::*:role/security-admin" }
      }
    },
    {
      "Sid": "NoIamUsers",
      "Effect": "Deny",
      "Action": ["iam:CreateUser", "iam:CreateAccessKey"],
      "Resource": "*"
    },
    {
      "Sid": "OnlyOurRegions",
      "Effect": "Deny",
      "NotAction": [
        "iam:*", "sts:*", "organizations:*", "route53:*", "cloudfront:*",
        "waf:*", "wafv2:*", "support:*", "budgets:*", "ce:*", "health:*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": { "aws:RequestedRegion": ["eu-west-1", "eu-central-1", "us-east-1"] }
      }
    }
  ]
}
```

Test it on an account that nobody needs. A wrong SCP stops everything. It does not apply to the management account, so run nothing there.

## WAF

1. Start with the AWS managed rules: common, known bad inputs, IP reputation.
2. Set them to `Count` for a week or two. Look for false alarms.
3. Then `Block`.
4. Add a rate limit for each address, stricter on the login page.
5. Turn on logging.

Make sure nobody can go **around** it: the ALB must accept only CloudFront (prefix list and a secret header).

## Runbook: an access key leaked

Attackers use leaked keys within minutes, usually for mining.

```bash
KEY=AKIAEXAMPLE; WHO=USER
aws iam update-access-key --user-name "$WHO" --access-key-id "$KEY" --status Inactive    # 1. off
aws sts get-access-key-info --access-key-id "$KEY"                                       # which account?
aws cloudtrail lookup-events --lookup-attributes AttributeKey=AccessKeyId,AttributeValue="$KEY" \
  --query 'Events[].[EventTime,EventName,EventSource]' --output table                   # 2. what did it do?
```

3. Temporary credentials made with the key **still work**. Cut them off too:

   ```bash
   aws iam put-user-policy --user-name "$WHO" --policy-name deny-all \
     --policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Deny","Action":"*","Resource":"*"}]}'
   ```

4. Look for what they left behind, **in all regions**: users, keys, roles, trust policies, EC2, ECS, Lambda, SageMaker.

   ```bash
   aws iam list-users --query 'Users[?CreateDate>=`2026-12-28`].UserName' --output text
   for r in $(aws ec2 describe-regions --query 'Regions[].RegionName' --output text); do
     n=$(aws ec2 describe-instances --region "$r" --filters Name=instance-state-name,Values=running \
         --query 'length(Reservations[].Instances[])' --output text)
     [ "$n" != 0 ] && echo "$r $n"
   done
   ```

5. Remove it, after you saved the evidence.
6. Open a case with AWS Support. They help, also with the bill.
7. Replace the key with a role, so that it cannot happen again.

## Runbook: a role's credentials are stolen

You cannot delete temporary credentials, but you can refuse all that were made before now. In the console: IAM, Roles, the role, "Revoke active sessions". It adds this:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Deny",
    "Action": "*",
    "Resource": "*",
    "Condition": { "DateLessThan": { "aws:TokenIssueTime": "2026-12-29T10:00:00Z" } }
  }]
}
```

The real app gets new credentials and goes on. Then close the hole they came through, or the attacker gets new ones too.

## Runbook: an EC2 server is compromised

1. **Do not switch it off.** The memory would be lost.
2. Give it a security group **without any rule**. Connections that are already open may go on, so use a NACL if you must cut at once.
3. Take it out of the load balancer and the Auto Scaling group: `aws autoscaling detach-instances`, or it will be deleted.
4. Snapshot all disks. Tag them. Copy them to the security account.
5. Revoke the sessions of its role (above).
6. Save the memory, if you can do that.
7. Look at VPC flow logs, CloudTrail and GuardDuty for the same time.
8. Build a new server from a clean image. Never "clean" the old one.
