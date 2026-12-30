# Artifact Registry, Cloud Build, Binary Authorization

[Back to Google Cloud](README.md)

## Artifact Registry

Images, and packages for npm, Maven, Python, Go and others. **Container Registry (`gcr.io`) was shut down in 2025.** Old `gcr.io` names work only if you moved them to Artifact Registry.

```bash
gcloud artifacts repositories create shop --repository-format=docker --location=europe-west1 \
  --immutable-tags --allow-vulnerability-scanning
gcloud auth configure-docker europe-west1-docker.pkg.dev
docker push europe-west1-docker.pkg.dev/P/shop/api:1.4.2
```

| Command | Use |
|---|---|
| `gcloud artifacts docker images list europe-west1-docker.pkg.dev/P/shop --include-tags` | Images |
| `gcloud artifacts docker images describe IMAGE --show-package-vulnerability` | Known holes |
| `gcloud artifacts repositories set-cleanup-policies shop --location=L --policy=cleanup.json --dry-run` | Delete old ones. Look at the dry run first |
| `gcloud artifacts repositories add-iam-policy-binding shop --location=L --member=M --role=roles/artifactregistry.reader` | Rights for one repository |

| Repository type | Like in [Nexus](../cicd/nexus.md#repository-types) |
|---|---|
| Standard | Hosted: your own |
| Remote | Proxy: a copy of Docker Hub, npm, PyPI |
| Virtual | Group: one address for several, with a priority. Put your own first, against [dependency confusion](../cicd/nexus.md#dependency-confusion) |

## Cloud Build

`cloudbuild.yaml`:

```yaml
steps:
  - id: build
    name: gcr.io/cloud-builders/docker
    args: [build, -t, "${_IMAGE}:${SHORT_SHA}", .]
  - id: scan
    name: aquasec/trivy:0.77.0
    args: [image, --severity, "CRITICAL,HIGH", --ignore-unfixed, --exit-code, "1", "${_IMAGE}:${SHORT_SHA}"]
  - id: test
    name: "${_IMAGE}:${SHORT_SHA}"
    entrypoint: sh
    args: [-c, 'npm test -- --token="$$TEST_TOKEN"']
    secretEnv: [TEST_TOKEN]
images: ["${_IMAGE}:${SHORT_SHA}"]
substitutions:
  _IMAGE: europe-west1-docker.pkg.dev/${PROJECT_ID}/shop/api
availableSecrets:
  secretManager:
    - versionName: projects/${PROJECT_ID}/secrets/test-token/versions/2
      env: TEST_TOKEN
serviceAccount: projects/${PROJECT_ID}/serviceAccounts/build@${PROJECT_ID}.iam.gserviceaccount.com
options:
  logging: CLOUD_LOGGING_ONLY
  requestedVerifyOption: VERIFIED
timeout: 1200s
```

- The push happens **after** all steps, because the image is under `images`. So the scan comes first.
- `$$` gives one `$` to the shell. A single one is replaced by Cloud Build.
- `requestedVerifyOption: VERIFIED` makes a signed statement about where the image came from (SLSA provenance).

| Command | Use |
|---|---|
| `gcloud builds submit --config=cloudbuild.yaml --substitutions=SHORT_SHA=$(git rev-parse --short HEAD)` | Start from your machine |
| `gcloud builds list --limit=10 --region=R` | Last builds |
| `gcloud builds log BUILD_ID --region=R` | Log |
| `gcloud builds triggers list --region=R` | Triggers |

| Do | Why |
|---|---|
| Own service account with few rights | The build runs code of everybody who can open a pull request |
| `--comment-control=COMMENTS_ENABLED` on pull request triggers | A person must say `/gcbrun` for strangers |
| Approval on the production trigger | `--require-approval` |
| Private pool for access to the VPC | Not the shared machines |

Deploy in stages with approval: **Cloud Deploy**. It moves one release through dev, staging and production, for GKE and Cloud Run.

## Binary Authorization

GKE and Cloud Run start only images that the policy allows.

```yaml
defaultAdmissionRule:
  evaluationMode: REQUIRE_ATTESTATION
  enforcementMode: DRYRUN_AUDIT_LOG_ONLY
  requireAttestationsBy:
    - projects/P/attestors/built-by-cloud-build
globalPolicyEvaluationMode: ENABLE
```

```bash
gcloud container binauthz policy export > policy.yaml
gcloud container binauthz policy import policy.yaml
gcloud container binauthz attestors list
```

1. Start with `DRYRUN_AUDIT_LOG_ONLY`. See in the log what would be refused.
2. Then `ENFORCED_BLOCK_AND_AUDIT_LOG`.
3. In an emergency there is a way around it: the pod label `image-policy.k8s.io/break-glass: "true"`. Every use is in the audit log. **Set an alert on it.**

Images must be given by digest. Do you use several clouds? [Kyverno with Cosign](../devsecops/kyverno.md#only-signed-images) works the same everywhere.
