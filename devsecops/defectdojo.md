# DefectDojo

[Back to DevSecOps](README.md)

One place for the findings of all scanners. It removes doubles, knows the deadlines, and shows whether things get better.

You need it when you have five tools and twenty repositories. With one repository, GitHub code scanning is enough.

| Word | Is |
|---|---|
| Product | An app or service |
| Engagement | A period of testing, such as "CI" or "Pentest 2026" |
| Test | One scan |
| Finding | One problem |

## Send a report from CI

```bash
curl -sSf -X POST "$DOJO_URL/api/v2/reimport-scan/" \
  -H "Authorization: Token $DOJO_TOKEN" \
  -F scan_type="Trivy Scan" \
  -F file=@trivy.json \
  -F product_type_name=Shop -F product_name=shop-api \
  -F engagement_name=ci-main -F auto_create_context=true \
  -F minimum_severity=Medium \
  -F close_old_findings=true \
  -F version="$GITHUB_SHA"
```

| Setting | Why |
|---|---|
| `reimport-scan`, not `import-scan` | Compares with the last time. New ones are added, gone ones are closed. `import` makes a new pile each time |
| `auto_create_context` | Makes product and engagement by itself |
| `close_old_findings` | Fixed things disappear |

Send only the scans of `main`. Pull requests would fill it with things that never came to production.

| Tool | `scan_type` |
|---|---|
| Trivy (JSON) | `Trivy Scan` |
| Semgrep (JSON) | `Semgrep JSON Report` |
| Checkov (JSON) | `Checkov Scan` |
| ZAP (XML) | `ZAP Scan` |
| Gitleaks (JSON) | `Gitleaks Scan` |
| Grype (JSON) | `Anchore Grype` |
| Nuclei (JSON lines) | `Nuclei Scan` |
| Any tool with SARIF | `SARIF` |

The names must match exactly. Yours are at `/api/v2/test_types/`.

## Set it up

1. Product types for teams, one product for each service.
2. Deadlines in days for each level: [an example](vulnerabilities.md#deadlines).
3. Turn on deduplication.
4. Connect Jira only for critical and high. If not, you drown in tickets.
5. Risk acceptance with an end date. It opens again by itself.
6. An own user for CI, which may only import.

## Numbers that help

| Number | Tells you |
|---|---|
| Open critical and high, over time | Better or worse? |
| How many are past the deadline | Is the promise kept? |
| Average days until fixed | How fast are you? |
| Findings that came back | Real fixes, or only for the scanner? |

"Number of findings found" says nothing. A new scanner makes it jump.

## Protect it

It holds a list of all your holes. Single sign-on, not on the internet, rights for each product, backup, regular updates.

## Alternatives

| Tool | For |
|---|---|
| GitHub Security overview | Everything is on GitHub |
| Dependency-Track | Packages and SBOMs only, but very good at it: [sbom.md](sbom.md#send-it-to-dependency-track) |
| Faraday, ArcherySec | Similar |
| Snyk, Wiz, Aikido and others | To buy, with their own scanners |
