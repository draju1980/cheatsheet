# SBOM: Syft and Grype

[Back to DevSecOps](README.md)

An SBOM (software bill of materials) lists every package inside a build, with its version. When the next Log4Shell arrives, you search the lists and know in minutes which services are affected.

| Tool | Does |
|---|---|
| Syft | Creates the SBOM |
| Grype | Finds known vulnerabilities in an SBOM or image |
| Dependency-Track | Server that stores all SBOMs and watches for new CVEs |

| Format | Good for |
|---|---|
| CycloneDX | Security work, Dependency-Track |
| SPDX | Licences and legal, ISO standard |

Pick one. Most tools read both.

## Syft

| Command | Use |
|---|---|
| `syft scan IMAGE` | Show packages as a table |
| `syft scan IMAGE -o cyclonedx-json=sbom.cdx.json` | Write CycloneDX |
| `syft scan IMAGE -o spdx-json=sbom.spdx.json` | Write SPDX |
| `syft scan dir:.` | Scan source code |
| `syft scan registry:IMAGE` | Read from the registry, no Docker needed |
| `syft scan IMAGE --scope all-layers` | Also files deleted in later layers |

Create the SBOM from the **final image**, not only from the source. The image also holds the operating system packages.

## Grype

| Command | Use |
|---|---|
| `grype IMAGE` | Scan an image |
| `grype sbom:sbom.cdx.json` | Scan an SBOM. Takes seconds, needs no image |
| `grype IMAGE --only-fixed` | Only problems with a fix |
| `grype IMAGE --fail-on high` | Exit code 2 at this level or above |
| `grype IMAGE -o json` | JSON output |
| `grype db update` | Update the database |

Grype also shows **EPSS** (how likely an attack is) and a risk score. Sort by risk, not only by severity.

`.grype.yaml` for exceptions:

```yaml
ignore:
  - vulnerability: GHSA-8q59-q68h-6hv4   # CVE-2020-14343
    package:
      name: pyyaml
    reason: "yaml.load is never called. SEC-142, review 2027-03-31"
```

Grype lists library problems by their **GHSA** ID. A CVE ID here is ignored in silence, unless you run `grype --by-cve`. Copy the ID from the output.

There is no end date here that Grype acts on. Review the file on a schedule, or keep exceptions in [Trivy](trivy.md#accept-a-finding).

## Find a package in all your SBOMs

```bash
# One file
jq -r '.components[] | select(.name=="log4j-core") | "\(.name) \(.version) \(.purl)"' sbom.cdx.json

# A folder of them
for f in sboms/*.cdx.json; do
  jq -r --arg f "$f" '.components[]? | select(.name=="log4j-core") | "\($f)\t\(.version)"' "$f"
done
```

## Store it with the image

An SBOM that disappears with the CI job helps nobody. Attach it to the image, signed:

```bash
cosign attest --yes --type cyclonedx --predicate sbom.cdx.json REGISTRY/app@sha256:DIGEST
```

Read it back: [cosign.md](cosign.md#attestations). This writes to a public log, see the warning there.

Docker can create one during the build too:

```bash
docker buildx build --sbom=true --provenance=mode=max -t REGISTRY/app:1.4.2 --push .
docker buildx imagetools inspect REGISTRY/app:1.4.2 --format '{{ json .SBOM }}'
```

`mode=max` also records the build arguments. This is one more reason not to pass secrets in them.

## Send it to Dependency-Track

```bash
curl -sSf -X POST https://dtrack.example.com/api/v1/bom \
  -H "X-Api-Key: $DTRACK_KEY" \
  -F autoCreate=true -F projectName=shop-api -F projectVersion=1.4.2 \
  -F bom=@sbom.cdx.json
```

It checks all stored SBOMs again as new CVEs arrive, and sends alerts. Your old releases stay covered.

## What an SBOM does not tell you

| Limit | So |
|---|---|
| Lists packages, not whether the code is used | Check if the vulnerable part can be reached |
| Misses files copied in by hand, such as a downloaded binary | Install through a package manager, or record it yourself |
| Is true for one digest only | Create one for every build |
| Proves nothing if it is not signed | Attach it as an attestation |
