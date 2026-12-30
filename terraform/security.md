# Terraform security

[Back to Terraform](README.md)

## Secrets

`sensitive = true` hides a value on the screen. It is **still in the state and the plan file**, in plain text.

From best to worst:

| Way | In the state? |
|---|---|
| The cloud makes and keeps it: `manage_master_user_password = true` on RDS | No, only the ARN |
| Write-only argument with an ephemeral value | No |
| Data source that reads from Vault or a secret store | **Yes** |
| `TF_VAR_password` from the environment | **Yes**, if a resource uses it |
| In `terraform.tfvars` in Git | Yes, and in Git for ever |

Let the cloud do it:

```hcl
resource "aws_db_instance" "orders" {
  identifier                  = "orders"
  engine                      = "postgres"
  instance_class              = "db.t4g.medium"
  allocated_storage           = 50
  username                    = "app"
  manage_master_user_password = true
  storage_encrypted           = true
  deletion_protection         = true
}
```

Or an ephemeral value and a write-only argument (Terraform 1.11 and later):

```hcl
ephemeral "random_password" "db" {
  length = 32
}

resource "aws_secretsmanager_secret" "db" {
  name = "shop/db"
}

resource "aws_secretsmanager_secret_version" "db" {
  secret_id                = aws_secretsmanager_secret.db.id
  secret_string_wo         = ephemeral.random_password.db.result
  secret_string_wo_version = 1
}
```

Raise `secret_string_wo_version` to set a new value.

OpenTofu can also encrypt the whole state itself.

## Scan the code

| Tool | Finds |
|---|---|
| `terraform validate`, `tflint` | Mistakes, wrong instance types |
| [Checkov](../devsecops/checkov.md) | Insecure settings |
| `trivy config .` | The same. Choose one of the two to block |
| [Conftest](../devsecops/opa.md) | Your own rules, on the plan |
| [Gitleaks](../devsecops/secrets.md) | Passwords in the code |
| `infracost` | What will it cost? |

`tfsec` is now part of Trivy. Terrascan is archived. Do not start with either.

```bash
terraform fmt -check -recursive
tflint --recursive
trivy config --severity HIGH,CRITICAL --exit-code 1 .
```

## A plan can run code

`terraform plan` is not only reading. The `external` data source runs a program, and a provider is a program too. So a pull request from a stranger can **steal the credentials of the plan job**.

| Do | Why |
|---|---|
| Plan with a read-only role | A stolen token cannot change anything |
| That role should not read the values of secrets | "Read only" often can |
| No plan for forks before a person has looked | |
| Allow only known providers | Below |
| Pin modules to a commit | [modules.md](modules.md) |

Allow only your mirror, in `~/.terraformrc` on the runner:

```hcl
provider_installation {
  network_mirror {
    url     = "https://nexus.example.com/repository/terraform/"
    include = ["registry.terraform.io/hashicorp/*"]
  }
  direct {
    exclude = ["*/*"]
  }
}
```

Avoid `local-exec`, `remote-exec` and `external`. Nobody sees in the plan what they do.

## Who may do what

| Who | Rights |
|---|---|
| Developers | Read, and plan in development |
| Plan role | Read only, trusted for pull requests |
| Apply role | Write, trusted for the `production` environment only: [OIDC](../devsecops/secrets.md#no-stored-cloud-keys-oidc) |
| State bucket | Only these two roles |

The apply role should not be a full administrator. Set a permissions boundary, and forbid it to change its own rights, CloudTrail and the state bucket.

## Guard rails

| Layer | Example |
|---|---|
| In the module | Safe defaults |
| In the code | `validation`, `precondition`, `prevent_destroy` |
| In the pipeline | Checkov, Conftest, approval for every destroy |
| In the cloud | Service control policies, Azure Policy. **They also cover the console** |

## Runbook: a secret is in the state

1. **Rotate the secret.** Everyone who could read the state may have it. Versions of the bucket keep it.
2. Change the code, so that it no longer goes into the state (see above). Apply.
3. Check: `terraform state pull | grep -c 'PART_OF_THE_VALUE'` should give 0.
4. Old versions in the bucket still hold the old value. After rotating, that does no harm. If rules require it, delete those versions. **Destructive:** you lose the way back.
5. Look at who read the bucket, in CloudTrail data events.
6. Plan files and CI artifacts can hold it too. Delete them.
