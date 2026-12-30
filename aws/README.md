# AWS

[Back to all topics](../README.md)

## Files

| File | Covers |
|---|---|
| [iam.md](iam.md) | Roles, policies, sign-in, EKS pods, finding too many rights |
| [compute.md](compute.md) | EC2, Auto Scaling, load balancers, ECS, EKS, Lambda |
| [storage.md](storage.md) | S3, EBS, encryption |
| [databases.md](databases.md) | RDS, Aurora, DynamoDB, backup |
| [secrets-kms.md](secrets-kms.md) | Secrets Manager, Parameter Store, KMS |
| [monitoring.md](monitoring.md) | CloudWatch, CloudTrail, useful queries |
| [security.md](security.md) | Baseline, GuardDuty, Security Hub, SCPs, WAF, incident runbook |
| [resilience-cost.md](resilience-cost.md) | Zones, Route 53, disaster recovery, cost |
| [troubleshooting.md](troubleshooting.md) | Runbooks: access denied, S3, load balancer errors, EC2 not reachable |
| [../networking/aws.md](../networking/aws.md) | VPC, subnets, security groups, NACLs, endpoints |

## Where am I?

```bash
aws sts get-caller-identity          # account, user or role. Always check this first
aws configure list                   # which profile and region, and where they come from
aws sso login --profile prod
export AWS_PROFILE=prod AWS_REGION=eu-west-1
```

| Option | Use |
|---|---|
| `--query 'Reservations[].Instances[].InstanceId'` | Choose fields |
| `--filters Name=tag:env,Values=prod` | Filter on the server |
| `--output table`, `text`, `json` | Format |
| `--dry-run` | EC2 only: do I have the right? |
| `--no-cli-pager` | Do not open `less`, for scripts |

## Who secures what

| AWS | You |
|---|---|
| Buildings, hardware, network | Data, and who can read it |
| The hypervisor | IAM |
| Managed services themselves | Their settings: public or private, encryption |
| | Patches on EC2, code, dependencies |

Most incidents are on your side: a leaked key, a public bucket, too many rights.

## Region and zone

| | Is |
|---|---|
| Region | A place, such as `eu-west-1`. Data stays there unless you copy it |
| Availability Zone | One or more data centres in a region, with own power and network |
| Edge location | For CloudFront and Route 53, close to users |

Production runs in at least two zones, better three.

## Problem to runbook

| Problem | Go to |
|---|---|
| `AccessDenied` | [troubleshooting.md](troubleshooting.md#runbook-access-denied) |
| S3 gives 403 | [troubleshooting.md](troubleshooting.md#runbook-s3-access-denied) |
| 502, 503, 504 from the load balancer | [troubleshooting.md](troubleshooting.md#runbook-load-balancer-errors) |
| Cannot reach a server, or it has no internet | [troubleshooting.md](troubleshooting.md#runbook-ec2-not-reachable) |
| An access key leaked | [security.md](security.md#runbook-an-access-key-leaked) |
| The bill jumped | [resilience-cost.md](resilience-cost.md#runbook-the-bill-jumped) |

## A typical web application

```text
Route 53 -> CloudFront + WAF -> ALB (public subnets, 3 zones)
                                  -> app on ECS, EKS or EC2 (private subnets)
                                       -> Aurora or RDS Multi-AZ (isolated subnets)
                                       -> ElastiCache, S3 through an endpoint
Secrets Manager, KMS, CloudTrail, GuardDuty, AWS Backup.  All built with Terraform.
```
