# Rename, move, import, remove

[Back to Terraform](README.md)

Terraform knows things by their address. Change the address, and it wants to delete the old one and create a new one. These blocks tell it what you mean. They are in the code, so they are reviewed, and they work in every environment.

The goal is always a plan that shows **0 to destroy**.

## Rename or move into a module

```hcl
moved {
  from = aws_vpc.main
  to   = module.network.aws_vpc.this
}
```

From `count` to `for_each`:

```hcl
moved {
  from = aws_subnet.private[0]
  to   = aws_subnet.private["a"]
}
```

Keep the `moved` blocks until every environment has been applied. In a shared module, keep them for longer.

## Take over something that exists

```hcl
import {
  to = aws_db_instance.orders
  id = "orders-prod"
}
```

```bash
terraform plan -generate-config-out=generated.tf     # writes a first draft of the code
```

1. Write the `import` block.
2. Let Terraform write the draft. Often it is **not valid** yet: delete read-only fields such as `id` and `arn`, empty values, and fields that exclude each other. Then use variables, and take out any secret.
3. `terraform plan` until it says `1 to import, 0 to add, 0 to change, 0 to destroy`.
4. Apply. Then you can delete the `import` block.

Import one thing into **one** state only. Two states that own the same object will fight.

`for_each` also works in `import` blocks, for many at once.

## Stop managing something, but keep it

```hcl
removed {
  from = aws_s3_bucket.legacy
  lifecycle {
    destroy = false
  }
}
```

Delete the resource block at the same time. Someone must still look after the bucket, so write down who.

## Move to another state

1. Save both states: `terraform state pull > before.tfstate` in each.
2. In the new state: an `import` block.
3. In the old state: a `removed` block with `destroy = false`.
4. Apply the new one first, then the old one.
5. Both plans must be empty.

## The old way

`terraform state mv`, `terraform import` and `terraform state rm` change the state at once, on your machine, without review. Use them only for repairs, after `terraform state pull > backup.tfstate`.
