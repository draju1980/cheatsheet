# OPA, Conftest and Gatekeeper

[Back to DevSecOps](README.md)

Your own rules as code, in the language Rego.

| Tool | Checks |
|---|---|
| OPA | The engine. Also for decisions in your own apps |
| **Conftest** | Files in a pipeline: Terraform plan, YAML, Dockerfile, JSON |
| Gatekeeper | Kubernetes admission, like [Kyverno](kyverno.md) |

For Kubernetes alone, Kyverno is easier. Rego is worth it when you want **the same rules** for Terraform, Kubernetes and more.

## A rule for Terraform

`policy/terraform.rego`:

```rego
package main

import rego.v1

required_tags := {"owner", "env"}

changed contains r if {
	some r in input.resource_changes
	some a in r.change.actions
	a in {"create", "update"}
}

deny contains msg if {
	some r in input.resource_changes
	"delete" in r.change.actions
	r.type in {"aws_db_instance", "aws_s3_bucket", "aws_kms_key"}
	msg := sprintf("%s would be destroyed. This needs an approval", [r.address])
}

deny contains msg if {
	some r in changed
	r.type == "aws_s3_bucket"
	missing := required_tags - {k | some k, _ in object.get(r.change.after, "tags", {})}
	count(missing) > 0
	msg := sprintf("%s has no tag: %s", [r.address, concat(", ", sort(missing))])
}

warn contains msg if {
	some r in changed
	r.type == "aws_instance"
	not startswith(r.change.after.instance_type, "t4g.")
	msg := sprintf("%s: a Graviton type is cheaper", [r.address])
}
```

```bash
terraform show -json tf.plan > plan.json
conftest test plan.json --policy policy/
```

`deny` fails the job. `warn` only shows a message.

## Test the rule

`policy/terraform_test.rego`:

```rego
package main

import rego.v1

test_database_destroy_is_denied if {
	count(deny) > 0 with input as {"resource_changes": [{
		"address": "aws_db_instance.orders",
		"type": "aws_db_instance",
		"change": {"actions": ["delete"], "after": null},
	}]}
}

test_tagged_bucket_is_allowed if {
	count(deny) == 0 with input as {"resource_changes": [{
		"address": "aws_s3_bucket.a",
		"type": "aws_s3_bucket",
		"change": {"actions": ["create"], "after": {"tags": {"owner": "x", "env": "prod"}}},
	}]}
}
```

```bash
conftest verify --policy policy/
opa fmt --diff policy/
opa check --strict policy/
```

A rule with a typing error in a field name never matches, and **looks as if everything is fine**. Always write a test for the bad case.

## More with Conftest

| Command | Use |
|---|---|
| `conftest test manifests/*.yaml` | Kubernetes |
| `conftest test Dockerfile --parser dockerfile` | Dockerfile |
| `conftest test plan.json -o github` | Messages in the pull request |
| `conftest test plan.json --all-namespaces` | Rules in all packages |
| `conftest parse FILE` | **Show how the file looks as input.** Start here when you write a rule |
| `conftest pull oci://REGISTRY/policies:v3` | Shared rules for all teams |

## Read Rego

| Written | Means |
|---|---|
| Lines in one rule | **And** |
| Two rules with the same name | **Or** |
| `some x in list` | For any one of them |
| `every x in list { ... }` | For all of them |
| `not x` | `x` is false, or **does not exist** |
| `:=` and `==` | Set, compare |

## Gatekeeper

A `ConstraintTemplate` holds the Rego, a `Constraint` uses it. Start with `enforcementAction: warn` or `dryrun`, then `deny`. AKS uses it for Azure Policy, so you may have it already.
