# GitHub Actions

[Back to CI/CD](README.md)

## Parts

| Part | Is |
|---|---|
| Workflow | A YAML file in `.github/workflows/` |
| Event | What starts it: `push`, `pull_request`, `schedule`, `workflow_dispatch` |
| Job | Runs on its own machine. Jobs run **at the same time** unless you use `needs` |
| Step | A command (`run`) or an action (`uses`). Steps share the machine |
| Environment | A deploy target with its own secrets and approval rules |

Jobs share no files. Pass files with artifacts, short values with `outputs`.

## Everyday syntax

```yaml
on:
  pull_request:
    paths: ["src/**", "package-lock.json"]     # only when these change
  push:
    branches: [main]
  schedule:
    - cron: "17 3 * * 1-5"                     # UTC
  workflow_dispatch:                           # a button

permissions:
  contents: read                               # the default for all jobs

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}
```

| Condition | Runs |
|---|---|
| `if: github.ref == 'refs/heads/main'` | Only on main |
| `if: failure()` | After a failed step |
| `if: always()` | In every case, also when cancelled |
| `if: ${{ !cancelled() }}` | After success or failure. Better for reports |

| Need | Write |
|---|---|
| Pass a value to later steps | `echo "tag=1.4.2" >> "$GITHUB_OUTPUT"`, read `steps.ID.outputs.tag` |
| Set a variable for later steps | `echo "KEY=value" >> "$GITHUB_ENV"` |
| Write a summary on the run page | `echo "### Done" >> "$GITHUB_STEP_SUMMARY"` |
| Hide a value in logs | `echo "::add-mask::$VALUE"` |
| Show a message on the run | `echo "::error::Build failed"` |

If a **required** check has a `paths` filter and is skipped, the pull request waits for ever. Let the job run, and skip the work inside it.

## Complete secure pipeline

Scan first, then build once, scan the image **before** the push, sign, and deploy the same digest everywhere.

```yaml
name: release
on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

env:
  AWS_REGION: eu-west-1
  REGISTRY: 123456789012.dkr.ecr.eu-west-1.amazonaws.com
  IMAGE: 123456789012.dkr.ecr.eu-west-1.amazonaws.com/shop-api

jobs:
  secrets:
    runs-on: ubuntu-24.04
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          fetch-depth: 0
          persist-credentials: false
      - name: Gitleaks
        run: docker run --rm -v "$PWD:/repo" ghcr.io/gitleaks/gitleaks:v8.30.1 git --redact /repo

  static:
    runs-on: ubuntu-24.04
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - name: Infrastructure code
        run: |
          pipx install checkov==3.4.20
          checkov -d . --framework terraform kubernetes dockerfile github_actions --compact --quiet
      - name: Code
        run: |
          pipx install semgrep==1.190.0
          semgrep scan --config p/ci --error --metrics=off
      - name: Libraries
        uses: aquasecurity/trivy-action@ed142fd0673e97e23eac54620cfb913e5ce36c25 # v0.36.0
        with:
          scan-type: fs
          scan-ref: .
          scanners: vuln
          severity: CRITICAL,HIGH
          ignore-unfixed: true
          exit-code: "1"

  test:
    runs-on: ubuntu-24.04
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce # v7.2.0
        with:
          node-version-file: .nvmrc
          cache: npm
      - run: npm ci --ignore-scripts
      - run: npm run lint
      - run: npm test -- --coverage

  image:
    needs: [secrets, static, test]
    runs-on: ubuntu-24.04
    timeout-minutes: 20
    permissions:
      contents: read
      id-token: write
    outputs:
      digest: ${{ steps.push.outputs.digest }}
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: docker/setup-buildx-action@f87e5991a6d7451dcb8d9637bfbc97413f497069 # v4.4.1

      - name: Build, and keep it on this machine
        uses: docker/build-push-action@c3c9e263c25d99ce0380d002d59b67737d91b0dc # v7.4.0
        with:
          load: true
          tags: ${{ env.IMAGE }}:${{ github.sha }}
          provenance: false
          cache-from: type=gha
          cache-to: type=gha,mode=max

      - name: Scan before the push
        uses: aquasecurity/trivy-action@ed142fd0673e97e23eac54620cfb913e5ce36c25 # v0.36.0
        with:
          image-ref: ${{ env.IMAGE }}:${{ github.sha }}
          severity: CRITICAL,HIGH
          ignore-unfixed: true
          exit-code: "1"

      - name: AWS login without stored keys
        if: github.ref == 'refs/heads/main'
        uses: aws-actions/configure-aws-credentials@789683517d297d8e6dae7a179e3ab5483a61a739 # v6.3.3
        with:
          role-to-assume: arn:aws:iam::123456789012:role/ci-push
          aws-region: ${{ env.AWS_REGION }}
      - if: github.ref == 'refs/heads/main'
        uses: aws-actions/amazon-ecr-login@4e2d8e39d7a39068ab482ed3757ebcfbe06f5e47 # v2.2.1

      - name: Push the image that was scanned
        id: push
        if: github.ref == 'refs/heads/main'
        run: |
          docker push "$IMAGE:$GITHUB_SHA"
          digest=$(docker buildx imagetools inspect "$IMAGE:$GITHUB_SHA" --format '{{.Manifest.Digest}}')
          echo "digest=$digest" >> "$GITHUB_OUTPUT"

      - if: github.ref == 'refs/heads/main'
        uses: sigstore/cosign-installer@881c63bd87e38389154debd8331404ce7ca8a3ab # v4.1.4
      - name: SBOM and signature
        if: github.ref == 'refs/heads/main'
        env:
          DIGEST: ${{ steps.push.outputs.digest }}
        run: |
          docker run --rm -v "$HOME/.docker:/root/.docker:ro" -v "$PWD:/out" \
            anchore/syft:v1.58.0 scan "registry:$IMAGE@$DIGEST" -o cyclonedx-json=/out/sbom.cdx.json
          cosign sign --yes "$IMAGE@$DIGEST"
          cosign attest --yes --type cyclonedx --predicate sbom.cdx.json "$IMAGE@$DIGEST"

  deploy-qa:
    if: github.ref == 'refs/heads/main'
    needs: image
    uses: ./.github/workflows/deploy.yml
    permissions:
      contents: read
      id-token: write
    with:
      environment: qa
      digest: ${{ needs.image.outputs.digest }}

  deploy-production:
    if: github.ref == 'refs/heads/main'
    needs: [image, deploy-qa]
    uses: ./.github/workflows/deploy.yml
    permissions:
      contents: read
      id-token: write
    with:
      environment: production
      digest: ${{ needs.image.outputs.digest }}
```

Points to notice:

- Cosign writes to a **public** log. For a private project read [private signing](../devsecops/cosign.md#private-signing) first.
- The image is built once and loaded locally. The scan and the push use that same image.
- Only `image` and the deploy jobs may request cloud credentials.
- Production waits for approval, because the `production` environment has required reviewers. That is a setting in the repository, not in this file.

## Reusable deploy workflow

`.github/workflows/deploy.yml`, called by both environments above:

```yaml
name: deploy
on:
  workflow_call:
    inputs:
      environment:
        type: string
        required: true
      digest:
        type: string
        required: true

permissions:
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-24.04
    timeout-minutes: 15
    environment: ${{ inputs.environment }}
    permissions:
      contents: read
      id-token: write
    concurrency:
      group: deploy-${{ inputs.environment }}
      cancel-in-progress: false
    steps:
      - uses: aws-actions/configure-aws-credentials@789683517d297d8e6dae7a179e3ab5483a61a739 # v6.3.3
        with:
          role-to-assume: ${{ vars.DEPLOY_ROLE_ARN }}
          aws-region: eu-west-1
      - name: Deploy
        env:
          CLUSTER: ${{ vars.CLUSTER }}
          DIGEST: ${{ inputs.digest }}
          IMAGE: 123456789012.dkr.ecr.eu-west-1.amazonaws.com/shop-api
        run: |
          aws eks update-kubeconfig --name "$CLUSTER"
          kubectl -n shop set image deployment/shop-api "api=$IMAGE@$DIGEST"
          if ! kubectl -n shop rollout status deployment/shop-api --timeout=5m; then
            kubectl -n shop rollout undo deployment/shop-api
            exit 1
          fi
```

With GitOps, the last step changes a file in the config repository instead: [deployments.md](deployments.md#push-or-gitops).

## Environment settings

In the repository: Settings, Environments.

| Setting | Use |
|---|---|
| Required reviewers | A person must approve |
| Prevent self-review | Not the person who started it |
| Deployment branches | Only `main` or release tags |
| Environment secrets | Visible only to jobs of this environment, after approval |

Some of these need a paid plan for private repositories.

## Cache

```yaml
- uses: actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0
  with:
    path: ~/.m2/repository
    key: m2-${{ runner.os }}-${{ hashFiles('**/pom.xml') }}
    restore-keys: m2-${{ runner.os }}-
```

`setup-node`, `setup-java`, `setup-python` and `setup-go` have a built-in cache. Use that first.

| | Cache | Artifact |
|---|---|---|
| For | Going faster. May be missing | Passing results on, keeping reports |
| Between runs | yes | by download only |

Never cache secrets. Do not share a cache between pull requests and release builds, because a pull request could put something in it.

## Share steps

| Way | Shares | Use when |
|---|---|---|
| Reusable workflow (`workflow_call`) | Whole jobs | Every repository deploys the same way |
| Composite action | Some steps in a job | The same setup in many jobs |

Pin shared workflows from another repository by SHA too.

## Test many versions

```yaml
strategy:
  fail-fast: false
  matrix:
    node: [22, 24]
```

## Command line

| Command | Use |
|---|---|
| `gh run list --workflow release.yml --limit 10` | Last runs |
| `gh run watch` | Follow a run |
| `gh run view RUN_ID --log-failed` | Only the failed steps |
| `gh run rerun RUN_ID --failed --debug` | Run failed jobs again, with debug logs |
| `gh workflow run release.yml --ref main` | Start by hand |
| `gh secret set NAME --env production` | Set a secret, asks for the value |
| `actionlint` | Check workflow files |

Pinning, token rights and script injection are in [supply-chain.md](../devsecops/supply-chain.md).

## Problem to fix

| Problem | Fix |
|---|---|
| Workflow does not start | It must be on the default branch for `schedule` and `workflow_dispatch`. Check `paths` and `branches` |
| `Resource not accessible by integration` | Add the right to `permissions` on that job |
| Secret is empty | Forks get none. Or it belongs to an environment that the job does not name |
| `Credentials could not be loaded` | `id-token: write` is missing |
| `Not authorized to perform sts:AssumeRoleWithWebIdentity` | The `sub` in the trust policy does not match. With an environment it is `repo:ORG/REPO:environment:NAME` |
| Works on `push`, fails on a pull request | Other token rights, and the code is a test merge with `main` |
| Job was skipped | Something in `needs` failed or was skipped |
