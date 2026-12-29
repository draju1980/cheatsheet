# Cosign

[Back to DevSecOps](README.md)

Signs images, so that you can prove an image came from your pipeline and has not changed. A signature says **who built it**. It does not say the image is safe.

Always sign and verify by **digest**. A tag can move after you sign it.

```bash
DIGEST=$(docker buildx imagetools inspect REGISTRY/app:1.4.2 --format '{{.Manifest.Digest}}')
IMAGE=REGISTRY/app@$DIGEST
```

> By default, signing writes a **public, permanent** record to the Rekor log: the digest and, without a key, the identity that signed, such as your repository and workflow name. If that must stay private, see [Private signing](#private-signing).

## Keyless: best for CI

No key to store or lose. The CI job proves its identity with OIDC and gets a certificate that lives for ten minutes.

```yaml
sign:
  permissions:
    id-token: write     # needed for keyless signing
    contents: read
  steps:
    - uses: sigstore/cosign-installer@881c63bd87e38389154debd8331404ce7ca8a3ab # v4.1.4
    - run: cosign sign --yes "$IMAGE"
```

Verify, and always say **who** must have signed:

```bash
cosign verify "$IMAGE" \
  --certificate-identity https://github.com/ACME/shop/.github/workflows/release.yml@refs/heads/main \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

A loose pattern such as `--certificate-identity-regexp '.*'` accepts a signature from anyone in the world.

## With a key

```bash
cosign generate-key-pair                       # cosign.key and cosign.pub. Never commit cosign.key
cosign sign --yes --key cosign.key "$IMAGE"
cosign verify --key cosign.pub "$IMAGE"
```

Better, keep the key in a KMS, where it can be used but not copied:

```bash
cosign generate-key-pair --kms awskms:///alias/cosign
cosign sign --yes --key awskms:///alias/cosign "$IMAGE"
```

## Private signing

Nothing is written to the public log. An empty signing configuration names no log:

```bash
cosign signing-config create --out private.json
cosign sign --yes --key cosign.key --signing-config private.json "$IMAGE"
cosign verify --key cosign.pub --rekor-threshold=0 "$IMAGE"
```

You lose the public proof of when it was signed. Larger companies run their own Sigstore services.

Cosign 3 changed these options. Older guides use `--tlog-upload=false` and `--insecure-ignore-tlog`.

## Attestations

An attestation is a signed statement about an image: its SBOM, a scan result, or how it was built.

```bash
cosign attest --yes --type cyclonedx --predicate sbom.cdx.json "$IMAGE"

cosign verify-attestation --type cyclonedx "$IMAGE" \
  --certificate-identity https://github.com/ACME/shop/.github/workflows/release.yml@refs/heads/main \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  | jq -r .payload | base64 -d | jq '.predicate.components | length'

cosign tree "$IMAGE"        # everything attached to this image
```

| Statement | Answers |
|---|---|
| Signature | Did our pipeline make this? |
| SBOM | What is inside? |
| Provenance (SLSA) | Which commit, which workflow, which runner? |

GitHub can create provenance for you: the `actions/attest-build-provenance` action, checked with `gh attestation verify oci://IMAGE --owner ACME`.

## SLSA in one table

| Build level | You have |
|---|---|
| 1 | Provenance exists |
| 2 | It is signed, and made by a hosted build service |
| 3 | The build is isolated, and the job cannot forge its own provenance |

## Verify where it counts

Signing alone protects nothing. Something must refuse unsigned images:

- In the cluster: [kyverno.md](kyverno.md#only-signed-images)
- Before the deploy: run `cosign verify` as a pipeline step

## Problem to fix

| Message | Fix |
|---|---|
| `no signatures found` | Signed another digest, or the signature was not copied with the image. Copy with `cosign copy SOURCE TARGET` |
| `none of the expected identities matched` | Compare the identity in the message with yours. The branch or workflow file name often differs |
| `UNAUTHORIZED` | Log in to the registry. Signing needs push rights |
| Registry cleanup deleted the signatures | Leave them out of the cleanup rule. Signatures are stored as extra items beside the image |
| Tag is immutable and signing fails | Update Cosign. Older versions wrote a tag for each signature |
