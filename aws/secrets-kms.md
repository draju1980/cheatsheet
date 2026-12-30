# Secrets Manager, Parameter Store, KMS

[Back to AWS](README.md)

## Secrets Manager or Parameter Store

| | Secrets Manager | Parameter Store |
|---|---|---|
| For | Passwords, keys | Settings, simple secrets (`SecureString`) |
| Rotates by itself | yes | no |
| Copies to other regions | yes | no |
| Shared with other accounts | yes | only the advanced tier |
| Price | for each secret | standard is free |

| Command | Use |
|---|---|
| `aws secretsmanager create-secret --name shop/prod/db --secret-string file://secret.json` | New. From a file, so not in the shell history |
| `aws secretsmanager get-secret-value --secret-id shop/prod/db --query SecretString --output text` | Read |
| `aws secretsmanager put-secret-value --secret-id shop/prod/db --secret-string file://new.json` | New version |
| `aws secretsmanager rotate-secret --secret-id shop/prod/db` | Rotate now |
| `aws secretsmanager list-secrets --query 'SecretList[?!RotationEnabled].Name'` | Not rotated |
| `aws secretsmanager restore-secret --secret-id shop/prod/db` | Undo a delete, inside the waiting time |
| `aws ssm get-parameters-by-path --path /shop/prod/ --recursive --with-decryption` | All settings of an app |

A role that may read only its own secrets:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "secretsmanager:GetSecretValue",
    "Resource": "arn:aws:secretsmanager:eu-west-1:123456789012:secret:shop/prod/*"
  }]
}
```

AWS adds six random characters to the name, so an exact ARN without `-??????` at the end does not match.

- Apps read the secret at start **and again** when a login fails. Then rotation causes no downtime.
- Cache it for a few minutes. Every call costs money.
- In Kubernetes: [External Secrets](../devsecops/secrets.md#secrets-in-kubernetes).

## KMS

KMS keeps the key. You never see it. Services ask KMS to decrypt, and every use is in CloudTrail.

| Key | Who controls it | Use |
|---|---|---|
| AWS owned | AWS | Default. You see nothing |
| AWS managed (`aws/s3`) | AWS | You see its use. Cannot be shared with other accounts |
| Customer managed | **You** | Sensitive data, other accounts, own rules |

| Command | Use |
|---|---|
| `aws kms list-aliases` | Keys by name |
| `aws kms get-key-policy --key-id alias/orders --policy-name default --output text` | Who may use it? |
| `aws kms enable-key-rotation --key-id KEY_ID` | New key material every year. Old data still works |
| `aws kms schedule-key-deletion --key-id KEY_ID --pending-window-in-days 30` | **Destructive.** Everything encrypted with it is lost for ever |
| `aws kms cancel-key-deletion --key-id KEY_ID` | Stop it in time |

- The **key policy** decides. An IAM policy alone is not enough, unless the key policy hands over to IAM.
- Separate people who manage keys from people who use them.
- `AccessDenied` on an encrypted object often means that `kms:Decrypt` is missing.
- Before you delete a key: disable it for a few weeks and watch for errors. Set an alarm on `ScheduleKeyDeletion`.
