# DevSecOps

[Back to all topics](../README.md)

Security checks run inside the pipeline, early and automatically. The aim is to find a problem while the author still has the code open.

## Files

One file per component.

### Secrets

| File | Tool | Finds or does |
|---|---|---|
| [secrets.md](secrets.md) | Gitleaks, Vault, OIDC | Leaked passwords and keys, and how to hand secrets to a pipeline |
| [vault.md](vault.md) | HashiCorp Vault, OpenBao | Stores secrets, and makes temporary ones |
| [sops.md](sops.md) | SOPS, Sealed Secrets | Encrypted secrets in Git |

### Code and dependencies

| File | Tool | Finds or does |
|---|---|---|
| [sonarqube.md](sonarqube.md) | SonarQube | Bugs, code security, coverage, quality gate |
| [semgrep.md](semgrep.md) | Semgrep | Insecure code patterns, your own rules |
| [codeql.md](codeql.md) | CodeQL | Unsafe data flow through many files |
| [dependencies.md](dependencies.md) | Renovate, Dependabot, OSV-Scanner | Updates, and protection from new bad packages |

### Images and supply chain

| File | Tool | Finds or does |
|---|---|---|
| [trivy.md](trivy.md) | Trivy | Known vulnerabilities in packages and images |
| [sbom.md](sbom.md) | Syft, Grype | The list of everything inside a build |
| [cosign.md](cosign.md) | Cosign | Signatures: this image came from our pipeline |
| [supply-chain.md](supply-chain.md) | GitHub Actions, runners | Protecting the pipeline itself |
| [workflow-scanners.md](workflow-scanners.md) | actionlint, zizmor | Unsafe workflow files |

### Infrastructure, cloud and cluster

| File | Tool | Finds or does |
|---|---|---|
| [checkov.md](checkov.md) | Checkov | Insecure Terraform, Kubernetes, Dockerfiles, workflows |
| [opa.md](opa.md) | OPA, Conftest, Gatekeeper | Your own rules as code |
| [prowler.md](prowler.md) | Prowler | Wrong settings in the real cloud account |
| [cluster-scanners.md](cluster-scanners.md) | kube-bench, Kubescape, KubeLinter | Wrong settings in Kubernetes |
| [kyverno.md](kyverno.md) | Kyverno, Pod Security | What the cluster refuses to run |
| [server-hardening.md](server-hardening.md) | Lynis, OpenSCAP, auditd | Linux servers |

### Running systems

| File | Tool | Finds or does |
|---|---|---|
| [zap.md](zap.md) | ZAP | Problems in the running application |
| [nuclei.md](nuclei.md) | Nuclei | Known holes on many hosts |
| [falco.md](falco.md) | Falco | Strange behaviour in containers |

### Process

| File | Tool | Finds or does |
|---|---|---|
| [threat-modeling.md](threat-modeling.md) | STRIDE, OWASP Top 10 | Design mistakes, before you build |
| [vulnerabilities.md](vulnerabilities.md) | Process | Triage, deadlines, exceptions, critical CVE runbook |
| [defectdojo.md](defectdojo.md) | DefectDojo | All findings in one place |
| [incident-response.md](incident-response.md) | Process | What to do when it happens, with links to every runbook |

## Words to know

| Word | Looks at | Needs the app running | Example |
|---|---|---|---|
| SAST | Your source code | no | Semgrep, SonarQube, CodeQL |
| SCA | Libraries you use | no | Trivy, Grype, Dependabot |
| Secret scanning | Code and Git history | no | Gitleaks |
| IaC scanning | Terraform, Kubernetes YAML, Dockerfiles | no | Checkov, Trivy |
| Image scanning | Operating system packages and libraries in the image | no | Trivy, Grype |
| DAST | The app from outside, over HTTP | **yes** | ZAP |
| IAST | The app from inside, during tests | yes | Commercial agents |
| Runtime detection | System calls in production | yes | Falco |

No single type is enough. SAST cannot see a wrong server setting, DAST cannot see code it never reaches, and neither knows about a vulnerable library.

## The whole pipeline

```text
Laptop         Pull request             Build               After deploy        Always on
------         ------------             -----               ------------        ---------
pre-commit     Gitleaks                 build image         ZAP baseline        admission policy
Gitleaks       Checkov, trivy config    Trivy image         on staging          (Kyverno)
hadolint       Semgrep                  SBOM (Syft)         ZAP full scan       registry rescan
               trivy fs (libraries)     push by digest      at night            runtime (Falco)
               unit tests               sign (Cosign)                           audit logs
               SonarQube gate           attest SBOM                             Prowler
               zizmor, CodeQL                                                   kube-bench
```

A working GitHub Actions version is in [cicd/github-actions.md](../cicd/github-actions.md#complete-secure-pipeline).

## What blocks, and what only reports

A gate that is always red gets switched off. Block on things that are certain and fixable. Report the rest.

| Check | Block the merge or release | Report only |
|---|---|---|
| Secrets | Any new finding | |
| Libraries and image | Critical or high **with a fix available** | No fix yet, medium, low |
| Code (SAST) | High confidence, in **new** code | Old code |
| IaC | Public access, no encryption, admin rights | Style and tagging rules |
| DAST | High risk | Informational |
| Quality gate | New code fails the gate | Overall debt |
| Unsigned image | Refused by the cluster | |

Start every new tool in report mode, fix or accept what it finds, then turn on blocking.

## Problem to runbook

| Problem | Go to |
|---|---|
| A secret was pushed | [secrets.md](secrets.md#runbook-a-secret-leaked) |
| A critical CVE is in the news | [vulnerabilities.md](vulnerabilities.md#runbook-critical-cve-lands) |
| The scan blocks an urgent release | [vulnerabilities.md](vulnerabilities.md#runbook-scan-blocks-an-urgent-release) |
| Hundreds of findings, nobody acts | [vulnerabilities.md](vulnerabilities.md#runbook-too-many-findings) |
| The SonarQube gate is stuck or red | [sonarqube.md](sonarqube.md#runbook-quality-gate-never-returns) |
| A third-party action or scanner was hacked | [supply-chain.md](supply-chain.md#runbook-a-tool-in-the-pipeline-was-compromised) |
| We were attacked | [incident-response.md](incident-response.md) |
| A package we use was taken over | [dependencies.md](dependencies.md#runbook-a-package-was-taken-over) |
| The cluster refuses my pod | [kyverno.md](kyverno.md#runbook-policy-blocks-a-deployment) |

## Start from nothing

In this order. Each step is useful by itself.

1. Gitleaks in pre-commit and CI. Rotate what it finds.
2. Dependabot or Renovate, and `trivy fs` in report mode.
3. `trivy image` before the push, blocking on fixable criticals.
4. OIDC instead of stored cloud keys.
5. Actions pinned by SHA, read-only default token.
6. Checkov on Terraform and Kubernetes files.
7. Semgrep or SonarQube on new code.
8. SBOM for every release, so you can answer "are we affected?".
9. Sign images, then verify them in the cluster.
10. ZAP baseline on staging.

## Rules

- Rotate a leaked secret first. Clean the history second.
- A scanner is software with access to your code and secrets. Pin it and give it as little as possible.
- Every exception has a reason, an owner and an end date.
- Security rules live in Git and change through pull requests.
- Scan again after release. New CVEs appear in images that have not changed.
