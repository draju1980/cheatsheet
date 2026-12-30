# Checkov

[Back to DevSecOps](README.md)

Reads infrastructure code and finds insecure settings before `terraform apply`.

## Commands

| Command | Use |
|---|---|
| `checkov -d .` | Scan a folder |
| `checkov -f main.tf` | Scan one file |
| `checkov -d . --framework terraform kubernetes dockerfile helm github_actions` | Choose what to scan |
| `checkov -d . --compact --quiet` | Failed checks only, without code |
| `checkov -d . --check CKV_AWS_24,CKV_AWS_260` | Run only these checks |
| `checkov -d . --skip-check CKV_AWS_144` | Run all but these |
| `checkov -d . --soft-fail` | Report only, exit code 0 |
| `checkov -d . --soft-fail-on CKV_AWS_18` | These do not block, others do |
| `checkov -d . -o cli -o sarif --output-file-path console,results.sarif` | Two outputs at once |
| `checkov --list` | All checks |

Checkov exits with 1 when a check fails, so it blocks by default. Trivy and Semgrep do not.

## Scan the plan, not only the code

The code can hide values in variables and modules. The plan has the real ones.

```bash
terraform init
terraform plan -out tf.plan
terraform show -json tf.plan > tf.json
checkov -f tf.json --framework terraform_plan
```

`tf.json` can contain secrets. Do not upload it as a build artifact. Delete it after the scan.

## Config file: .checkov.yaml

```yaml
framework:
  - terraform
  - kubernetes
  - dockerfile
  - github_actions
skip-path:
  - examples/
skip-check:
  - CKV_AWS_144   # Cross-region replication. Not needed here, see ADR-12
compact: true
quiet: true
```

## Accept one finding

Put it in the code, next to the resource. The reason after the second colon is shown in the report:

```hcl
resource "aws_s3_bucket" "website" {
  # checkov:skip=CKV_AWS_18: public website, access logs come from CloudFront. SEC-151
  bucket = "acme-website"
}
```

In Kubernetes YAML use an annotation:

```yaml
metadata:
  annotations:
    checkov.io/skip1: CKV_K8S_22=The app writes to its own folder, SEC-152
```

## Existing code with hundreds of findings

```bash
checkov -d . --create-baseline              # writes .checkov.baseline, commit it
checkov -d . --baseline .checkov.baseline   # from now on only new findings fail
```

Then make the baseline smaller every sprint.

## What to fix first

| Finding | Why | Fix in Terraform |
|---|---|---|
| Security group open to `0.0.0.0/0` on 22 or 3389 | Scanned within minutes | A VPN range, or SSM Session Manager and no open port |
| Public S3 bucket | Data leak | `aws_s3_bucket_public_access_block` with all four set to `true` |
| Database `publicly_accessible = true` | Open to the internet | `false`, in a private subnet |
| IAM with `Action: "*"` and `Resource: "*"` | One leaked key gives everything | List the real actions and resources |
| No encryption on disks, buckets, RDS | Compliance | `encrypted = true`, `kms_key_id` |
| EKS public endpoint open to all | Attack surface | `endpoint_public_access = false`, or `public_access_cidrs` |
| EC2 allows IMDSv1 | A web bug can read the role's credentials | `metadata_options { http_tokens = "required" }` |
| No CloudTrail | No evidence after an incident | A trail for all regions |

For Kubernetes manifests: run as non-root, no privilege escalation, read-only filesystem, limits set, no `latest`. See [docker/security.md](../docker/security.md#hardened-run).

## Your own rule

`checks/require_owner.yaml`:

```yaml
metadata:
  id: CKV2_ACME_1
  name: "S3 buckets must have an owner tag"
  category: GENERAL_SECURITY
definition:
  cond_type: attribute
  resource_types:
    - aws_s3_bucket
  attribute: tags.owner
  operator: exists
```

```bash
checkov -d . --external-checks-dir checks/ --check CKV2_ACME_1
```

## Checkov or Trivy

Both read the same files. `trivy config` is enough if you already use Trivy and want one tool. Checkov has more rules, checks that connect several resources, and a baseline. Do not block on both, or every finding needs two exceptions.

`tfsec` is now part of Trivy. Move old jobs to `trivy config`.

Code scanning only sees code. Changes made by hand in the console need [Prowler](prowler.md), AWS Config, Security Hub, or a scheduled `terraform plan -detailed-exitcode`, which returns 2 when reality has drifted.
