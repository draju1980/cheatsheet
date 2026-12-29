# Trivy

[Back to DevSecOps](README.md)

One scanner for packages, images, configuration files and secrets.

> **March 2026:** attackers published a malicious Trivy release (0.69.4) and moved most version tags of `trivy-action` and all tags of `setup-trivy` to code that stole CI secrets. Use a later clean release, pin actions by **commit SHA**, and check old pipelines. See [supply-chain.md](supply-chain.md).

## What to scan

| Command | Scans |
|---|---|
| `trivy fs .` | Libraries in lock files, and secrets |
| `trivy image IMAGE` | Operating system packages and libraries in an image |
| `trivy config .` | Terraform, Kubernetes, Helm, Dockerfiles |
| `trivy repo URL` | A remote repository |
| `trivy sbom sbom.cdx.json` | An SBOM, without the image |
| `trivy k8s --report summary` | A running cluster |
| `trivy image --input app.tar` | An image saved with `docker save` |

## Flags

| Flag | Does |
|---|---|
| `--severity CRITICAL,HIGH` | Only these levels |
| `--ignore-unfixed` | Leave out problems that have no fix yet |
| `--exit-code 1` | Fail the pipeline. **The default is 0**, also with findings |
| `--scanners vuln,secret,misconfig,license` | What to look for |
| `--pkg-types os` or `library` | Only one kind of package |
| `--format json --output out.json` | Also `sarif`, `cyclonedx`, `spdx-json`, `table` |
| `--exit-on-eol 1` | Fail if the operating system version is no longer supported |
| `--ignorefile .trivyignore.yaml` | Your accepted exceptions |
| `--show-suppressed` | Also list what was ignored, and why |
| `--skip-dirs tests` | Leave out folders |

## The two commands a pipeline needs

```bash
# Gate: block on what is serious and can be fixed
trivy image --severity CRITICAL,HIGH --ignore-unfixed --exit-code 1 IMAGE

# Record: everything, never blocks
trivy image --format json --output trivy.json IMAGE
```

Scan the image **before** the push. Scan what is in the registry again every day, because new CVEs are found in old images.

Turn a saved report into another format without a new scan:

```bash
trivy convert --format sarif --output trivy.sarif trivy.json
jq -r '.Results[]? | .Vulnerabilities[]? | select(.Severity=="CRITICAL")
       | [.VulnerabilityID, .PkgName, .InstalledVersion, .FixedVersion] | @tsv' trivy.json
```

## In GitHub Actions

```yaml
- uses: aquasecurity/trivy-action@ed142fd0673e97e23eac54620cfb913e5ce36c25 # v0.36.0
  with:
    image-ref: shop-api:${{ github.sha }}
    severity: CRITICAL,HIGH
    ignore-unfixed: true
    exit-code: '1'
    trivyignores: .trivyignore.yaml
```

## Read a finding

```text
Library   Vulnerability    Severity   Status   Installed   Fixed    Title
pyyaml    CVE-2020-14343   CRITICAL   fixed    5.3         5.4      PyYAML: incomplete fix for ...
```

| Status | Means | Do |
|---|---|---|
| `fixed` | There is a fixed version | Upgrade |
| `affected` | Vulnerable, no fix yet | Watch it, reduce exposure |
| `will_not_fix` | The distribution will not fix it | Remove the package or change the base image |
| `end_of_life` | The system version is no longer supported | Change the base image |

| Where it is | Fix |
|---|---|
| Operating system package | Newer base image, or a smaller one without that package |
| Your library | Upgrade the direct dependency that brings it in |
| `npm` packages in a Node image you never installed | They belong to npm itself. Use a base image without npm |
| `gobinary` | The tool was built with an old Go version. Get a newer build of the tool |

## Accept a finding

Use `.trivyignore.yaml`, so each exception carries a reason and ends by itself:

```yaml
vulnerabilities:
  - id: CVE-2020-14343
    paths:
      - requirements.txt
    expired_at: 2027-03-31
    statement: "yaml.load is never called. SEC-142, owner: payments team"
misconfigurations:
  - id: AWS-0132
    paths:
      - modules/logs/main.tf
    expired_at: 2027-06-30
    statement: "Access logs hold no personal data. SEC-150, owner: platform team"
```

```bash
trivy fs --ignorefile .trivyignore.yaml --show-suppressed .
```

After `expired_at` the finding comes back and blocks again. Trivy finds plain `.trivyignore` by itself, but the YAML file must be passed with `--ignorefile`.

## Speed and offline use

| Problem | Fix |
|---|---|
| The database downloads in every job | Cache `~/.cache/trivy` |
| `TOOMANYREQUESTS` when downloading | Mirror the database in your registry, use `--db-repository REGISTRY/trivy-db:2` |
| No internet | `trivy image --download-db-only` on another machine, copy the cache, then `--skip-db-update --offline-scan` |
| Many jobs | `trivy server`, then `trivy image --server http://trivy:4954 IMAGE` |
| Large image | `--scanners vuln` turns off the slow secret scan |

## Common mistakes

| Mistake | Result |
|---|---|
| No `--exit-code 1` | Finds everything, blocks nothing |
| Scanning after the push | The bad image is already in the registry |
| Blocking on findings with no fix | Teams learn to skip the scan |
| `trivy fs` on a project without a lock file | Finds no libraries and looks clean |
| `uses: aquasecurity/trivy-action@master` | You run whatever someone pushes there |
