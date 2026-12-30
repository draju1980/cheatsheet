# AWS networking

[Back to Networking](README.md)

Everything else on AWS is in [aws/](../aws/README.md).

## Parts of a VPC

| Part | Job |
| --- | --- |
| VPC | Your isolated network, for example `10.0.0.0/16` |
| Subnet | Part of that range in one availability zone |
| Route table | Where traffic goes |
| Internet gateway | Two-way internet access for resources with a public IP; free |
| NAT gateway | Outbound-only internet for private subnets; paid per hour and per GB |
| Security group | Firewall on an instance or load balancer |
| Network ACL | Firewall on a subnet |

A subnet is public only if its route table sends `0.0.0.0/0` to an internet gateway. Its name does not matter.

Put only load balancers and NAT gateways in public subnets. Apps, nodes and databases go in private ones, across at least two zones.

## Inspect

```bash
aws ec2 describe-vpcs --query 'Vpcs[].[VpcId,CidrBlock,IsDefault]' --output table

aws ec2 describe-subnets --filters Name=vpc-id,Values=VPC_ID \
  --query 'Subnets[].[SubnetId,AvailabilityZone,CidrBlock,AvailableIpAddressCount]' --output table

# public or private? look for igw- or nat-
aws ec2 describe-route-tables --filters Name=association.subnet-id,Values=SUBNET_ID \
  --query 'RouteTables[].Routes[]' --output table

aws ec2 describe-security-groups --group-ids SG_ID \
  --query 'SecurityGroups[].IpPermissions[]' --output json

aws ec2 describe-network-acls --filters Name=association.subnet-id,Values=SUBNET_ID \
  --query 'NetworkAcls[].Entries[]' --output table
```

An empty route table result means the subnet uses the VPC's main route table.

## Security group or NACL

| | Security group | Network ACL |
| --- | --- | --- |
| Applies to | Instance, load balancer | Subnet |
| Return traffic | Allowed automatically | You must allow it: ports 1024–65535 |
| Rules | Allow only | Allow and deny |
| Order | All rules together | Lowest number first; first match wins |

Allow one app to reach the database by group, not by IP:

```bash
aws ec2 authorize-security-group-ingress --group-id DB_SG \
  --protocol tcp --port 5432 --source-group APP_SG
```

Never open a database to `0.0.0.0/0`.

## Connect networks

| Option | Use when | Watch out |
| --- | --- | --- |
| VPC peering | A few VPCs | Not transitive: A–B and B–C does not give A–C |
| Transit gateway | Many VPCs or on-premises links | Paid per attachment and per GB |
| Site-to-site VPN | Quick, encrypted, over the internet | Speed varies |
| Direct Connect | Steady, high bandwidth to a data centre | Takes weeks; not encrypted by default |

The ranges must not overlap, and both sides need routes. Use a VPN as the backup for Direct Connect.

## Reach AWS services privately

| Endpoint | For | Cost |
| --- | --- | --- |
| Gateway | S3 and DynamoDB | Free |
| Interface (PrivateLink) | ECR, Secrets Manager, STS and most others | Per hour and per GB |

```bash
aws ec2 describe-vpc-endpoints --query 'VpcEndpoints[].[ServiceName,VpcEndpointType,State]' --output table
```

- Add the S3 gateway endpoint to every VPC: it removes that traffic from the NAT bill.
- An interface endpoint needs private DNS turned on and port 443 open in its security group.
- Use one NAT gateway per zone, so one zone failing does not cut off the others.

## Shell on a private server

Prefer Session Manager: no open port, no SSH key, access through IAM.

```bash
aws ssm start-session --target INSTANCE_ID

# private database on your localhost:5433
aws ssm start-session --target INSTANCE_ID \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters '{"host":["db.internal"],"portNumber":["5432"],"localPortNumber":["5433"]}'
```

If you must use a bastion, open port 22 only to your VPN or office. See [SSH](../linux/ssh.md#keys-and-access).
