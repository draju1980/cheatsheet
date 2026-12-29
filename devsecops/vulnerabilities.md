# Vulnerability management

[Back to DevSecOps](README.md)

Scanners find more than anyone can fix. The skill is to choose the right ones and leave a record for the rest.

## Which one first?

Ask in this order:

| Question | Where to look | If yes |
|---|---|---|
| Is it being attacked right now? | CISA KEV list | Today |
| Can the internet reach it? | Your architecture | Higher |
| Is an attack likely? | EPSS score, shown by Grype | Higher if above about 10% |
| Is the vulnerable code used? | Call search, `govulncheck`, the advisory | If never used, lower |
| Is there a fix? | "Fixed version" in the scan | Take it. If not, reduce the exposure |
| What can the app touch? | Data, IAM role | Higher for payments and personal data |

A **high** on a public login page that is being attacked beats a **critical** in a build tool that never reaches production.

| Score | Says | Does not say |
|---|---|---|
| CVSS | How bad it could be, 0 to 10 | How likely it is |
| EPSS | Chance of an attack in the next 30 days | How bad it would be |
| KEV | It is being used in attacks | Anything about those not on the list |

```bash
# Is it on the KEV list?
curl -sSf https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json \
  | jq '.vulnerabilities[] | select(.cveID=="CVE-2021-44228") | {cveID, dateAdded, dueDate}'

# How likely is an attack?
curl -sSf 'https://api.first.org/data/v1/epss?cve=CVE-2021-44228' | jq '.data[0]'
```

## Deadlines

An example. Agree your own, and count from the day it was found:

| Level | Fix within |
|---|---|
| Being attacked, and reachable | 24 to 48 hours |
| Critical | 7 days |
| High | 30 days |
| Medium | 90 days |
| Low | With the next normal update |

Track two numbers: how many are past the deadline, and the average time to fix.

## Exceptions

| Every exception has | Example |
|---|---|
| The exact ID | CVE-2020-14343 |
| The place | `requirements.txt` in shop-api |
| A real reason | "`yaml.load` is never called" and not "low risk" |
| What protects you meanwhile | Not reachable from outside |
| An owner and an approver | Payments team, security lead |
| An end date | 2027-03-31 |

Keep them in Git, next to the code: [Trivy](trivy.md#accept-a-finding), [Checkov](checkov.md#accept-one-finding), [Semgrep](semgrep.md#ignore-a-finding).

If you ship software to customers, publish the same facts as a **VEX** file. It tells their scanner which findings do not affect your product.

## Runbook: critical CVE lands

**1. Are we affected?** Search your SBOMs, not your memory.

```bash
for f in sboms/*.cdx.json; do
  jq -r --arg f "$f" '.components[]? | select(.name=="log4j-core") | "\($f)\t\(.version)"' "$f"
done
```

No SBOMs? List what runs now and scan it:

```bash
kubectl get pods -A -o jsonpath='{range .items[*].spec.containers[*]}{.image}{"\n"}{end}' | sort -u \
  | while read -r image; do
      trivy image -q --format json "$image" \
        | jq -r --arg i "$image" '.Results[]?.Vulnerabilities[]? | select(.VulnerabilityID=="CVE-ID")
                                   | "\($i)\t\(.PkgName)\t\(.InstalledVersion)\t\(.FixedVersion)"'
    done
```

**2. Order the list.** Internet-facing first, then services with sensitive data.

**3. Buy time**, if the fix takes more than a few hours: turn the feature off, a WAF rule, a network policy that blocks outgoing traffic. Write down that it is temporary.

**4. Fix it in the source**, never in a running container:

| Tool | Force the fixed version of a transitive dependency |
|---|---|
| Maven | `dependencyManagement` ([example](../build-tools/maven.md#runbook-dependency-conflict)) |
| Gradle | `constraints` ([example](../build-tools/gradle.md#conflicts)) |
| npm | `overrides` ([example](../build-tools/npm.md#runbook-dependency-conflict)) |
| Python | Add the pin to `requirements.in`, run `pip-compile` |
| .NET | Add a direct `PackageReference` |
| Operating system package | Newer base image, rebuild |

Read the advisory for the right version. The first fix is sometimes incomplete. For Log4Shell, 2.15.0 was not enough and people ended at 2.17.1.

**5. Ship it through the normal pipeline.** Faster, but with tests and a scan that shows the finding is gone.

**6. Were we attacked?** Search logs from **before** the fix, back to the day it became public. Look for odd outgoing connections and new processes.

**7. Tell people** what was affected, what is fixed, what is left. Then a short review: how long did it take to answer question 1?

## Runbook: scan blocks an urgent release

1. Is this finding new, or already in production? If production has it too, this release does not make things worse.
2. Is there a fix? Try the upgrade first. It is often one line.
3. No quick fix: a named approver accepts it, with a ticket and an end date **in days**, in the ignore file. The gate then passes for this one ID.
4. Never remove the scan step or change `--exit-code`. It switches off the check for everything after it too.
5. Fix it before the end date.

## Runbook: too many findings

| Step | Usually removes |
|---|---|
| 1. Smaller base image: slim, distroless, hardened | Most of them |
| 2. Multi-stage build, no build tools at runtime | Compilers, headers, npm itself |
| 3. Rebuild every week on a fresh base | Operating system fixes |
| 4. `--ignore-unfixed` for the gate | What nobody can fix |
| 5. Leave dev dependencies out | Test tools |
| 6. Block on new findings only | The fear of turning the gate on |
| 7. One team owns the base image | The same fix in 40 repositories |

Do these before you write a single exception.

## Keep up without effort

- Dependabot or Renovate opens the pull requests. Group minor updates, merge patches automatically when tests pass.
- Scan the registry every night, not only new builds.
- Delete images nobody uses. They do not need fixing.
- Services with no commits still need a rebuild. Schedule it.
