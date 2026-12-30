# Terraform state

[Back to Terraform](README.md)

The state links each block in your code to a real object, with its ID. Without it, Terraform does not know what it owns.

> The state can hold passwords and keys in **plain text**. Treat it like a password store.

## Remote backend on AWS

```hcl
terraform {
  backend "s3" {
    bucket       = "acme-tfstate"
    key          = "prod/network/terraform.tfstate"
    region       = "eu-west-1"
    encrypt      = true
    kms_key_id   = "alias/tfstate"
    use_lockfile = true
  }
}
```

`use_lockfile` puts a lock file next to the state (Terraform 1.10 and later). The older way with a DynamoDB table (`dynamodb_table`) is deprecated. To change over, set both for a while, then remove the table.

| Cloud | Backend | Lock |
|---|---|---|
| AWS | `s3` | `use_lockfile = true` |
| Azure | `azurerm` | Built in (blob lease) |
| Google | `gcs` | Built in |

The bucket for the state:

| Setting | Why |
|---|---|
| Versioning on | You can go back after a mistake |
| Public access blocked | |
| Own KMS key | A second lock on the door |
| Only the pipeline role may write | |
| Access log | Who read it? |
| `prevent_destroy` | Nobody deletes it by mistake |

The role needs `s3:GetObject`, `s3:PutObject` and `s3:DeleteObject` on the state **and** on `*.tflock`, plus `s3:ListBucket` on the bucket.

## Split it

One state for everything is slow, and one mistake can hit everything.

```text
prod/network      changes rarely
prod/database     changes rarely, must be protected
prod/cluster
prod/app          changes often
```

Share values between them with a data source or a parameter store. `terraform_remote_state` also works, but the reader can then see the **whole** other state, with its secrets.

## Commands

| Command | Use |
|---|---|
| `terraform state list` | All addresses |
| `terraform state show ADDRESS` | One object. **May print secrets** |
| `terraform state pull > backup.tfstate` | Copy. Do this before any state command |
| `terraform state rm ADDRESS` | Forget it. The real object stays |
| `terraform state mv A B` | New address. Better: a [`moved` block](refactoring.md) |
| `terraform force-unlock ID` | Remove a stuck lock. [Read this first](troubleshooting.md#runbook-state-is-locked) |
| `terraform init -migrate-state` | Move to another backend |
| `terraform init -reconfigure` | Use another backend, copy nothing |

Never edit the file by hand.

## Drift

Someone changed the real thing outside Terraform.

```bash
terraform plan -detailed-exitcode     # 0: no changes, 1: error, 2: there are changes
```

Run this every night in CI and send a message on 2.

| The change was | Do |
|---|---|
| Wrong | `terraform apply` puts it back |
| Right | Put it into the code until the plan is empty |
| Made by another system, such as an autoscaler | `ignore_changes` for that one field |

**Ask why before you revert.** It may have been an emergency fix. Then stop the cause: no write access to the console in production.

A plan sees changes to things Terraform manages. It does **not** see new things that someone added by hand, such as another IAM user. For that use AWS Config or [Prowler](../devsecops/prowler.md).
