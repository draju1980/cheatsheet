# Terraform in CI/CD

[Back to Terraform](README.md)

```text
pull request:  fmt, validate, scan, plan   ->  a person reads the plan
merge:         plan again, approval, apply that plan
every night:   plan, message if something changed
```

## GitHub Actions

```yaml
name: terraform
on:
  pull_request:
    paths: ["live/prod/app/**", "modules/**"]
  push:
    branches: [main]
    paths: ["live/prod/app/**", "modules/**"]

permissions:
  contents: read

env:
  TF_IN_AUTOMATION: "true"
  TF_INPUT: "false"

jobs:
  check:
    runs-on: ubuntu-24.04
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: aquasecurity/trivy-action@ed142fd0673e97e23eac54620cfb913e5ce36c25 # v0.36.0
        with:
          scan-type: config
          scan-ref: .
          severity: CRITICAL,HIGH
          exit-code: "1"

  plan:
    if: github.event_name == 'pull_request'
    needs: check
    runs-on: ubuntu-24.04
    timeout-minutes: 20
    permissions:
      contents: read
      id-token: write
    defaults:
      run:
        working-directory: live/prod/app
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: aws-actions/configure-aws-credentials@789683517d297d8e6dae7a179e3ab5483a61a739 # v6.3.3
        with:
          role-to-assume: arn:aws:iam::123456789012:role/tf-plan
          aws-region: eu-west-1
      - run: terraform fmt -check -recursive
      - run: terraform init -lockfile=readonly
      - run: terraform validate
      - run: terraform plan -lock=false -no-color | tee "$RUNNER_TEMP/plan.txt"
        shell: bash
      - name: Show the plan on the run page
        run: |
          {
            echo '```'
            tail -c 60000 "$RUNNER_TEMP/plan.txt"
            echo '```'
          } >> "$GITHUB_STEP_SUMMARY"

  apply:
    if: github.event_name == 'push'
    needs: check
    runs-on: ubuntu-24.04
    timeout-minutes: 60
    environment: production
    permissions:
      contents: read
      id-token: write
    concurrency:
      group: tf-prod-app
      cancel-in-progress: false
    defaults:
      run:
        working-directory: live/prod/app
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: aws-actions/configure-aws-credentials@789683517d297d8e6dae7a179e3ab5483a61a739 # v6.3.3
        with:
          role-to-assume: arn:aws:iam::123456789012:role/tf-apply
          aws-region: eu-west-1
      - run: terraform init -lockfile=readonly
      - run: terraform plan -lock-timeout=5m -out="$RUNNER_TEMP/tf.plan"
      - name: Stop if anything would be destroyed
        env:
          ALLOW_DESTROY: ${{ vars.ALLOW_DESTROY }}
        run: |
          n=$(terraform show -json "$RUNNER_TEMP/tf.plan" \
            | jq '[.resource_changes[]? | select(.change.actions | index("delete"))] | length')
          echo "to destroy or replace: $n"
          [ "$n" -eq 0 ] || [ "$ALLOW_DESTROY" = "true" ]
      - run: terraform apply "$RUNNER_TEMP/tf.plan"
```

Points to notice:

- Approval happens on the `production` environment, **before** the job starts. The reviewer reads the plan of the pull request. The new plan can be a little different, so the job also stops when something would be destroyed.
- `cancel-in-progress: false`. A cut-off apply leaves a lock and half the changes.
- Two roles. The plan role can only read.
- The plan file is not uploaded as an artifact, because it can hold secrets.
- The runner needs a fixed Terraform version. Install it in your runner image, or with a pinned setup action.

## Night check for drift

```bash
set +e
terraform plan -detailed-exitcode -lock=false -no-color > plan.txt
case $? in
  0) echo "no drift" ;;
  2) echo "DRIFT"; grep -E '^  # ' plan.txt; exit 1 ;;
  *) echo "plan failed"; exit 1 ;;
esac
```

## Tools that do this for you

| Tool | Is |
|---|---|
| Atlantis | Self-hosted. Plan and apply by comment on the pull request |
| HCP Terraform, Spacelift, env0, Scalr | As a service, with rules and history |
| Terragrunt | Less copied code between many states |

Atlantis holds strong cloud rights. Never let it plan pull requests from forks, and require approval before apply.
