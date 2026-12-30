# Terraform commands

[Back to Terraform](README.md)

## Every day

| Command | Use |
|---|---|
| `terraform init` | Get providers and modules, connect to the state |
| `terraform fmt -recursive` | Format. `-check` for CI |
| `terraform validate` | Check the code. Does not call the cloud |
| `terraform plan -out=tf.plan` | Show the changes and save them |
| `terraform show tf.plan` | Read a saved plan |
| `terraform apply tf.plan` | Do exactly what was saved |
| `terraform output -raw db_host` | One value, for scripts |
| `terraform console` | Try out expressions |
| `terraform test` | Run the tests in `*.tftest.hcl` |
| `terraform providers` | Which provider is used where |
| `terraform destroy` | **Destructive.** Removes everything in this state |

`terraform apply` without a plan file makes a **new** plan. What you reviewed may not be what you get.

## Read a plan

| Sign | Means |
|---|---|
| `+` | Create |
| `~` | Change in place |
| `-` | Destroy |
| `-/+` | Destroy, then create. **Data is lost** |
| `+/-` | Create, then destroy |
| `<=` | Read a data source |
| `# forces replacement` | This field is the reason |
| `(known after apply)` | Not known yet |
| `(sensitive value)` | Hidden here. Still in the state |

```bash
terraform show -json tf.plan > plan.json      # can hold secrets: delete it afterwards

# What will be destroyed or replaced?
jq -r '.resource_changes[] | select(.change.actions | index("delete")) | "\(.change.actions | join("+"))\t\(.address)"' plan.json
```

## Limit what happens

| Flag | Use |
|---|---|
| `-target=ADDRESS` | Only this and what it needs. For repairs, not for daily work |
| `-replace=ADDRESS` | Build this one again. `taint` is the old way |
| `-refresh-only` | Only update the state from the real world |
| `-var-file=prod.tfvars` | Values for an environment |
| `-parallelism=5` | Fewer calls at a time, against rate limits |
| `-lock-timeout=5m` | Wait for a lock |

## Versions

```hcl
terraform {
  required_version = "~> 1.11"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}
```

| Written | Accepts |
|---|---|
| `~> 6.0` | 6.x |
| `~> 6.2.0` | 6.2.x |
| `= 6.2.1` | Only this one |

`terraform init` writes the exact versions and checksums to `.terraform.lock.hcl`. **Commit it.** Without it, tomorrow's build may use another provider.

| Command | Use |
|---|---|
| `terraform init -upgrade` | Take newer versions, update the lock file |
| `terraform init -lockfile=readonly` | CI: fail if the file would change |
| `terraform providers lock -platform=linux_amd64 -platform=darwin_arm64` | Add checksums for CI and laptops |

`doesn't match any of the checksums previously recorded` usually means a missing platform. If the platform is there already, **stop** and find out why the provider changed.

## .gitignore

```text
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
tf.plan
plan.json
crash.log
*.auto.tfvars
```

## Speed

```bash
export TF_PLUGIN_CACHE_DIR="$HOME/.terraform.d/plugin-cache"
mkdir -p "$TF_PLUGIN_CACHE_DIR"
```

A slow plan usually means the state is too large. Split it.
