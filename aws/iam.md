# IAM

[Back to AWS](README.md)

| Word | Is |
|---|---|
| User | A person or program with **long-lived** keys. Avoid |
| Role | Rights without keys. You take it on and get temporary credentials |
| Policy | JSON that allows or denies |
| Trust policy | Who may take on this role |
| Permissions boundary | The most that a role can ever have |
| SCP | The most that a whole account can ever do |

People sign in with IAM Identity Center (single sign-on). Programs use roles. The root user is locked away with a hardware key and has no access keys.

## How AWS decides

1. An explicit **Deny** anywhere? Denied. Always.
2. Not allowed by the SCP, boundary or session policy? Denied.
3. Is there an **Allow** in the identity policy or the resource policy? Allowed.
4. Otherwise denied.

In another account, **both** sides must allow it.

## Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListOrders",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::acme-orders"
    },
    {
      "Sid": "ReadOrders",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::acme-orders/*"
    }
  ]
}
```

`ListBucket` is for the bucket. `GetObject` is for `bucket/*`. Mixing them up is the most common mistake.

| Condition | Does |
|---|---|
| `aws:PrincipalOrgID` | Only accounts of my organization |
| `aws:SourceVpce` | Only through this endpoint |
| `aws:SecureTransport` | Only with TLS |
| `aws:SourceAccount`, `aws:SourceArn` | Stops a service from being used against you by someone else |
| `aws:ResourceTag/env` | By tag |

## Commands

| Command | Use |
|---|---|
| `aws sts get-caller-identity` | Who am I? |
| `aws sts assume-role --role-arn ARN --role-session-name NAME` | Take on a role |
| `aws iam list-attached-role-policies --role-name R` | Policies of a role |
| `aws iam list-role-policies --role-name R` | And the ones written into it |
| `aws iam get-role --role-name R --query Role.AssumeRolePolicyDocument` | Who may use it? |
| `aws iam simulate-principal-policy --policy-source-arn ARN --action-names s3:GetObject --resource-arns ARN` | Would it be allowed? Does not know SCPs and resource policies unless you add them |
| `aws sts decode-authorization-message --encoded-message M --query DecodedMessage --output text` | Read a coded EC2 error |

## Roles for EKS pods

**EKS Pod Identity** is what AWS recommends. IRSA is older and also works, also on Fargate and outside EKS.

```bash
aws eks create-addon --cluster-name C --addon-name eks-pod-identity-agent
aws eks create-pod-identity-association --cluster-name C \
  --namespace shop --service-account web --role-arn arn:aws:iam::123456789012:role/shop-web
```

The trust policy for Pod Identity:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "pods.eks.amazonaws.com" },
    "Action": ["sts:AssumeRole", "sts:TagSession"]
  }]
}
```

Test it in the pod: `aws sts get-caller-identity` must show this role, not the node's role. Then block pods from the node's role: IMDSv2 with a hop limit of 1.

Pipelines: [OIDC](../devsecops/secrets.md#no-stored-cloud-keys-oidc).

## Find what is too much

```bash
# Users with access keys, and their age. Goal: an empty list
aws iam generate-credential-report >/dev/null; sleep 5
aws iam get-credential-report --query Content --output text | base64 -d \
  | awk -F, 'NR>1 && ($9=="true" || $14=="true") {print $1, "key1:", $10, "key2:", $15}'

# Users who can sign in without a second factor
aws iam get-credential-report --query Content --output text | base64 -d \
  | awk -F, 'NR>1 && $4=="true" && $8=="false" {print $1}'

# Who is administrator?
aws iam list-entities-for-policy --policy-arn arn:aws:iam::aws:policy/AdministratorAccess \
  --query '{Roles:PolicyRoles[].RoleName,Users:PolicyUsers[].UserName,Groups:PolicyGroups[].GroupName}'

# When did this role last use each service?
job=$(aws iam generate-service-last-accessed-details --arn ROLE_ARN --query JobId --output text)
aws iam get-service-last-accessed-details --job-id "$job" \
  --query 'ServicesLastAccessed[?LastAuthenticated==null].ServiceNamespace' --output text
```

IAM Access Analyzer does more: it finds what is open to other accounts, unused rights, and can write a smaller policy from CloudTrail.

## Rights that lead to full control

| Right | Why |
|---|---|
| `iam:PassRole` on `*` with `ec2:RunInstances` or `lambda:CreateFunction` | Start something with a stronger role |
| `iam:CreatePolicyVersion`, `iam:PutRolePolicy`, `iam:AttachRolePolicy` | Give yourself more |
| `iam:UpdateAssumeRolePolicy` | Let yourself into any role |
| `iam:CreateAccessKey` on others | Become another user |
| `ssm:SendCommand`, `ssm:StartSession` on `*` | A shell on every server, with its role |
| `lambda:UpdateFunctionCode` | Run your code with the function's role |
| `*` on `*` | Everything |

Limit `iam:PassRole` to exact role ARNs, with the condition `iam:PassedToService`.

## Rules

- No access keys for people. None in code, images or CI.
- One role for each app, with only what it needs.
- Rights for a short time for admin work, with approval.
- Separate accounts for production, staging, security and logs.
- Policies in Terraform, with reviews.
