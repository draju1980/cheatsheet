# Modules and environments

[Back to Terraform](README.md)

A module is a folder with inputs, resources and outputs. Platform teams use them to give everyone the same safe settings.

## Use a module

```hcl
module "logs" {
  source = "git::https://github.com/ACME/tf-modules.git//s3?ref=v1.4.0"

  name = "acme-app-logs"
  tags = local.tags
}

module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "6.0.1"
}
```

| Source | Pin with |
|---|---|
| Git | `?ref=` and a tag. A **commit SHA** is safest, because a tag can be moved |
| Registry | `version = "6.0.1"` |
| Local folder | Nothing, it is in the same repository |

The lock file covers **providers only**, not modules. A module without a version changes when its author wants.

A module runs with your cloud rights. Read it before you use one from a stranger. It can hold `external` data sources and provisioners, which run programs, some of them already during `plan`.

## Write a module

```text
modules/s3/
  main.tf  variables.tf  outputs.tf  versions.tf  README.md
  tests/defaults.tftest.hcl
```

| Do | Why |
|---|---|
| Safe defaults | Encryption on, public access off, without asking |
| Few inputs | One for every provider option is only a copy of the provider |
| No `provider` blocks inside | The caller decides |
| `description` and `type` on every variable | |
| Tags for releases | |

A test:

```hcl
# tests/defaults.tftest.hcl
run "bucket_is_private" {
  command = plan

  variables {
    name = "test-bucket"
  }

  assert {
    condition     = aws_s3_bucket_public_access_block.this.block_public_acls == true
    error_message = "The bucket must block public access."
  }
}
```

`mock_provider "aws" {}` in the test file lets it run without a cloud account.

## Environments: folders or workspaces

| | Folder for each environment | Workspace |
|---|---|---|
| State | Own backend key, can be another account | Same backend |
| Which environment am I in? | You see it in the path | You must ask: `terraform workspace show` |
| Different rights | yes | hard |
| Use for | **dev, staging, production** | Short copies, such as one for each branch |

```text
live/
  dev/app/       main.tf  backend.tf  terraform.tfvars
  prod/app/      main.tf  backend.tf  terraform.tfvars
modules/
  app/
```

Each `main.tf` only calls the module. Test a new module version in dev, then raise it in production.

| Workspace command | Use |
|---|---|
| `terraform workspace list` | All, with a star at the current one |
| `terraform workspace new pr-123` | Make one |
| `terraform workspace select pr-123` | Switch |
| `terraform workspace delete pr-123` | Remove. Run `destroy` first |
