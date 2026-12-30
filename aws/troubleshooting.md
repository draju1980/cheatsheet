# AWS troubleshooting

[Back to AWS](README.md)

## Runbook: access denied

1. **Who is calling?** Often it is not who you think.

   ```bash
   aws sts get-caller-identity
   ```

2. **Read the whole message.** It says who, what, on which resource, and often **which kind of policy** refused:

   ```text
   User: arn:aws:sts::123456789012:assumed-role/app/i-0a1 is not authorized to perform: s3:GetObject
   on resource: "arn:aws:s3:::acme-orders/x.csv" because no identity-based policy allows the s3:GetObject action
   ```

   | Message says | Look at |
   |---|---|
   | `no identity-based policy allows` | The policy of the role |
   | `no resource-based policy allows` | Bucket, key or queue policy |
   | `with an explicit deny in a service control policy` | SCP. Ask the organization's admins |
   | `with an explicit deny in a resource-based policy` | Bucket policy: VPC endpoint, TLS, organization |
   | `no permissions boundary allows` | The boundary |
   | `no session policy allows` | How the role was taken on |
   | `Encoded authorization failure message` | `aws sts decode-authorization-message` |

3. Not clear? CloudTrail has the call with `errorCode` and `errorMessage`.
4. Test: `aws iam simulate-principal-policy`.
5. Add **that one action on that one resource**. Not `*`.

`AccessDenied` for `sts:AssumeRole`: the caller needs the right, **and** the trust policy must name the caller.

New rights can take some seconds to work.

## Runbook: S3 access denied

| Check | Command |
|---|---|
| 1. Who? | `aws sts get-caller-identity` |
| 2. Does the object exist? Without `ListBucket` you get **403 and not 404** | `aws s3 ls s3://B/KEY` |
| 3. Action on the right ARN: `bucket` or `bucket/*` | Policy of the role |
| 4. A deny in the bucket policy | `aws s3api get-bucket-policy --bucket B --query Policy --output text \| jq` |
| 5. Encrypted with a KMS key? Then `kms:Decrypt` too, and the key policy | `aws s3api head-object --bucket B --key KEY --query '[ServerSideEncryption,SSEKMSKeyId]'` |
| 6. VPC endpoint with its own policy | `aws ec2 describe-vpc-endpoints --query 'VpcEndpoints[].PolicyDocument'` |
| 7. Another account | Both sides must allow it. A key `aws/s3` cannot be shared |
| 8. Block Public Access | Stops public policies, also when the policy allows it |

If `head-object` itself is refused, look at 3, 4 and 5 in the policies.

## Runbook: load balancer errors

```bash
aws elbv2 describe-target-health --target-group-arn ARN \
  --query 'TargetHealthDescriptions[].[Target.Id,TargetHealth.State,TargetHealth.Reason,TargetHealth.Description]' --output table
```

| Code | Means | Check |
|---|---|---|
| **502** | The target gave a bad answer, or hung up | App crashes. Keep-alive of the app is **shorter** than the idle timeout of the ALB (60 seconds): set it longer, for example 65 |
| **503** | No healthy target | Nothing registered, or all health checks fail |
| **504** | The target was too slow, or not reachable | Slow query. Security group of the target does not allow the ALB |
| **460** | The visitor gave up | Too slow for the client |
| **403** | WAF | WAF logs |

| Health check reason | Means |
|---|---|
| `Target.Timeout` | Security group, or the app hangs |
| `Target.ResponseCodeMismatch` | Wrong path, or it needs a login |
| `Target.FailedHealthChecks` | Connection refused: wrong port, app is not running |
| `Elb.InitialHealthChecking` | Wait |

Two metrics tell you where the error comes from: `HTTPCode_ELB_5XX_Count` is the load balancer, `HTTPCode_Target_5XX_Count` is your app. The access log has both codes for each request.

## Runbook: EC2 not reachable

**No way in**

1. Use Session Manager, not SSH: `aws ssm start-session --target i-ID`. It needs the agent, the policy `AmazonSSMManagedInstanceCore` on the role, and a way out to SSM (NAT or endpoints).
2. With SSH: running? Status checks fine? Public address? Route to the internet gateway? Security group allows **your** address? NACL?
3. `aws ec2 get-console-output` shows start-up problems such as a full disk.

**No way out, from a private subnet**

1. Route table of the subnet: `0.0.0.0/0` to a NAT gateway.
2. The NAT gateway is in a **public** subnet, and that one has `0.0.0.0/0` to an internet gateway.
3. Security group allows outgoing traffic. NACL allows the answers on ports 1024 to 65535.
4. DNS: `enableDnsSupport` on the VPC.

```bash
aws ec2 describe-route-tables --filters Name=association.subnet-id,Values=subnet-ID --query 'RouteTables[].Routes[]' --output table
aws ec2 describe-nat-gateways --query 'NatGateways[].[NatGatewayId,State,SubnetId]' --output table
```

No result from the first command means that the subnet uses the main route table of the VPC.

Let AWS find it: VPC Reachability Analyzer names the exact rule that blocks. Flow logs with `REJECT` point to a security group or NACL.

## More messages

| Message | Fix |
|---|---|
| `ExpiredToken` | Sign in again: `aws sso login` |
| `InvalidClientTokenId` | Key deleted, or wrong account |
| `SignatureDoesNotMatch` | Wrong secret key, or the clock of the machine is wrong |
| `UnauthorizedOperation` on EC2 | See [access denied](#runbook-access-denied) |
| `ThrottlingException`, `RequestLimitExceeded` | Too many calls. `AWS_RETRY_MODE=adaptive` |
| `VcpuLimitExceeded` | Ask for a higher limit in Service Quotas |
| `InsufficientInstanceCapacity` | Another type or zone |
| `ResourceNotFoundException` | Nearly always the wrong **region** |
