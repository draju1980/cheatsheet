# Terraform language

[Back to Terraform](README.md)

## Variables, locals, outputs

```hcl
variable "instance_type" {
  type        = string
  description = "Size of the app servers"
  default     = "t3.small"
  validation {
    condition     = can(regex("^(t3|m7g)\\.", var.instance_type))
    error_message = "Use a t3 or m7g type."
  }
}

variable "db_password" {
  type      = string
  sensitive = true
  ephemeral = true
}

locals {
  tags = {
    app   = "shop"
    env   = "prod"
    owner = "payments"
  }
}

output "url" {
  value = "https://shop.example.com"
}
```

| | Is |
|---|---|
| `variable` | Input |
| `local` | A value you work out once and use often |
| `output` | A result for people, pipelines and other states |

Which value wins, from weak to strong:

1. `default`
2. `TF_VAR_name` in the environment
3. `terraform.tfvars`
4. `*.auto.tfvars`, in order of name
5. `-var` and `-var-file`, the last one wins

`sensitive` hides the value on the screen only. `ephemeral` (Terraform 1.10 and later) keeps it out of the state and the plan.

## count or for_each

| | `count` | `for_each` |
|---|---|---|
| Address | `x[0]`, `x[1]` | `x["alice"]` |
| Remove one from the middle | The others move up, and are **changed or rebuilt** | Only that one goes |
| Use for | On or off | Everything else |

```hcl
resource "aws_iam_role" "team" {
  for_each           = toset(["payments", "search"])
  name               = "team-${each.key}"
  assume_role_policy = data.aws_iam_policy_document.trust.json
}

resource "aws_cloudwatch_log_group" "debug" {
  count = var.debug ? 1 : 0
  name  = "/shop/debug"
}
```

The keys must be known during the plan. IDs of things that do not exist yet do not work as keys.

Repeat a block inside a resource:

```hcl
resource "aws_security_group" "web" {
  name = "web"
  dynamic "ingress" {
    for_each = toset([80, 443])
    content {
      from_port   = ingress.value
      to_port     = ingress.value
      protocol    = "tcp"
      cidr_blocks = ["10.0.0.0/8"]
    }
  }
}
```

## Order

Terraform finds the order from the references. What does not depend on each other runs at the same time.

Use `depends_on` only when the link is not visible in the code, such as a server that needs a policy before it starts. Write a comment that says why.

A `Cycle` error means two things need each other. Move one part into its own resource, for example `aws_vpc_security_group_ingress_rule`.

## Lifecycle

```hcl
resource "aws_db_instance" "orders" {
  identifier          = "orders"
  deletion_protection = true

  lifecycle {
    prevent_destroy = true
    ignore_changes  = [engine_version]
  }
}
```

| Setting | Does |
|---|---|
| `create_before_destroy` | New one first, then delete the old one. Names must be able to exist twice: use `name_prefix` |
| `prevent_destroy` | The plan fails if it would delete this. Use it on databases and state buckets |
| `ignore_changes` | Leaves this field to someone else. Not a way to hide drift |
| `replace_triggered_by` | Rebuild when something else changes |
| `precondition`, `postcondition` | Your own checks, with a message |

`prevent_destroy` helps only while the block is **in the code**. If someone deletes the block, the protection goes with it. That is why you also set `deletion_protection` in the cloud.

## Data sources

They read something that exists. They create nothing.

```hcl
data "aws_vpc" "main" {
  tags = { Name = "prod" }
}

data "aws_caller_identity" "current" {}
```

Do not take "the newest image" in production (`most_recent = true` without a fixed name). The servers would be rebuilt whenever a new image comes out. Set `owners` too, or you may get an image from a stranger.

## Useful functions

| Function | Example |
|---|---|
| `merge` | `merge(local.tags, { Name = "web" })` |
| `try` | `try(var.settings.size, "small")` |
| `coalesce` | First value that is not empty |
| `cidrsubnet` | `cidrsubnet("10.0.0.0/16", 8, 3)` gives `10.0.3.0/24` |
| `jsonencode` | Write policies without quoting errors |
| `templatefile` | Fill in a file |
| `one` | The only item of a list, or `null` |
