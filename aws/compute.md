# Compute and load balancers

[Back to AWS](README.md)

## Which one

| Service | You look after | Good for |
|---|---|---|
| Lambda | Code | Events, short work, uneven load. At most 15 minutes |
| ECS on Fargate | Containers | Most web services, small teams |
| ECS on EC2 | Containers and servers | Steady load, lower price |
| EKS | Kubernetes, nodes, add-ons | Teams that need its ecosystem |
| EC2 | Everything | Special software |

Fargate is not an orchestrator. It is a way to run ECS tasks or EKS pods without servers.

## EC2

| Command | Use |
|---|---|
| `aws ec2 describe-instances --filters Name=instance-state-name,Values=running --query "Reservations[].Instances[].[InstanceId,InstanceType,PrivateIpAddress,Tags[?Key=='Name']\|[0].Value]" --output table` | List |
| `aws ssm start-session --target i-ID` | Shell, **without SSH, key or open port** |
| `aws ssm start-session --target i-ID --document-name AWS-StartPortForwardingSession --parameters 'portNumber=5432,localPortNumber=5432'` | Tunnel |
| `aws ec2 get-console-output --instance-id i-ID --latest --output text` | Boot log |
| `aws ec2 describe-instance-status --instance-ids i-ID` | Status checks |
| `aws ec2 modify-instance-metadata-options --instance-id i-ID --http-tokens required --http-put-response-hop-limit 1` | IMDSv2 only |

Find servers that still allow the old metadata service. A web bug there gives away the role's credentials:

```bash
aws ec2 describe-instances --query \
  'Reservations[].Instances[?MetadataOptions.HttpTokens!=`required`].InstanceId' --output text
aws ec2 modify-instance-metadata-defaults --http-tokens required --http-put-response-hop-limit 2   # new ones in this region
```

A hop limit of 1 also keeps containers on the server away from it. Use 2 only if containers need the server's role.

## Prices

| Way to buy | Saves | Use for |
|---|---|---|
| On-Demand | nothing | Short or unknown |
| Savings Plan, 1 or 3 years | up to about 70% | The part that always runs |
| Spot | up to 90% | Work that can stop with two minutes' notice: CI, batch |
| Graviton (ARM) | often 20% | Everything that runs on ARM |

Make servers the right size **before** you commit.

## Auto Scaling

| Command | Use |
|---|---|
| `aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names G` | Size and health |
| `aws autoscaling describe-scaling-activities --auto-scaling-group-name G --max-items 10` | **Why** did it start or stop something? |
| `aws autoscaling start-instance-refresh --auto-scaling-group-name G` | Replace all, step by step, after a new image |
| `aws autoscaling set-desired-capacity --auto-scaling-group-name G --desired-capacity 6` | By hand |

- Target tracking on requests per target often fits better than CPU.
- Set `HealthCheckType` to `ELB`. Otherwise a server with a dead app stays.
- Do not patch running servers. Build a new image and refresh.

## Load balancers

| | ALB | NLB |
|---|---|---|
| Works with | HTTP, HTTPS, gRPC | TCP, UDP, TLS |
| Routes by | Path, host, header | Port |
| Fixed addresses | no | yes |
| WAF | yes | no |
| Use for | Web | Other protocols, very high load |

| Command | Use |
|---|---|
| `aws elbv2 describe-target-health --target-group-arn ARN` | **Look here first** |
| `aws elbv2 describe-load-balancers --query "LoadBalancers[?Scheme=='internet-facing'].[LoadBalancerName,DNSName]" --output table` | What is public? |
| `aws elbv2 describe-listeners --load-balancer-arn ARN --query 'Listeners[].[Port,Protocol,SslPolicy]'` | TLS policy |

Good settings: redirect HTTP to HTTPS, a TLS 1.2 or 1.3 policy, access logs to S3, deletion protection, drop invalid headers.

## ECS

| Command | Use |
|---|---|
| `aws ecs describe-services --cluster C --services S --query 'services[0].events[:5]'` | What is happening? |
| `aws ecs list-tasks --cluster C --service-name S --desired-status STOPPED` | Tasks that ended |
| `aws ecs describe-tasks --cluster C --tasks T --query 'tasks[0].[stoppedReason,containers[].reason]'` | Why did it end? |
| `aws ecs update-service --cluster C --service S --force-new-deployment` | Start again |
| `aws ecs execute-command --cluster C --task T --container N --interactive --command sh` | Shell. Log its use |

| Role | For |
|---|---|
| Execution role | ECS itself: pull the image, read secrets, write logs |
| Task role | Your **app** |

Mixing up these two is the most common ECS error. Turn on the deployment circuit breaker with rollback.

## EKS

```bash
aws eks update-kubeconfig --name C --alias prod
aws eks describe-cluster --name C \
  --query 'cluster.{v:version,public:resourcesVpcConfig.endpointPublicAccess,cidrs:resourcesVpcConfig.publicAccessCidrs,logs:logging.clusterLogging[0].enabled,kms:encryptionConfig[0].provider.keyArn}'
aws eks list-access-entries --cluster-name C
aws eks list-insights --cluster-name C --query 'insights[].[name,insightStatus.status]' --output table   # ready to upgrade?
```

The rest is in [kubernetes/](../kubernetes/README.md).

## Lambda

| Limit | Value |
|---|---|
| Time | 15 minutes |
| Memory | 10 GB. CPU grows with it |
| `/tmp` | 512 MB, up to 10 GB |

| Command | Use |
|---|---|
| `aws logs tail /aws/lambda/F --follow` | Live log |
| `aws lambda get-function-configuration --function-name F` | Settings. **Shows environment variables** |
| `aws lambda get-policy --function-name F` | Who may call it? |
| `aws lambda list-functions --query 'Functions[].[FunctionName,Runtime]' --output table` | Old runtimes |
| `aws lambda put-function-concurrency --function-name F --reserved-concurrent-executions 20` | Protect the database behind it. 0 stops it |

- One role for each function.
- Secrets from Secrets Manager, not in variables.
- A function URL with `AuthType: NONE` is open to the whole internet.
- Failed events go to a queue (DLQ or destination). Otherwise they are lost.
