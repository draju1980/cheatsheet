# IAM

[Back to Google Cloud](README.md)

A binding says: **who** has which **role** on which **resource**.

| Role type | Example | Use |
|---|---|---|
| Basic | `roles/owner`, `roles/editor`, `roles/viewer` | **Never in production.** Editor can change nearly everything |
| Predefined | `roles/storage.objectViewer` | The normal choice |
| Custom | Your own list | When predefined is too much |

| Who | Written as |
|---|---|
| Person | `user:alice@example.com` |
| Group | `group:payments@example.com` |
| Service account | `serviceAccount:web@PROJECT.iam.gserviceaccount.com` |
| Pipeline from outside | `principalSet://iam.googleapis.com/...` |
| Everybody on the internet | `allUsers` |
| Everybody with **any** Google account | `allAuthenticatedUsers`. This is also public |

Give rights to groups, not to people.

## Commands

| Command | Use |
|---|---|
| `gcloud projects get-iam-policy P --flatten='bindings[].members' --format='table(bindings.role,bindings.members)'` | Who has what in this project? |
| `gcloud projects add-iam-policy-binding P --member=group:G --role=ROLE --condition=None` | Give |
| `gcloud projects remove-iam-policy-binding P --member=group:G --role=ROLE --condition=None` | Take away |
| `gcloud iam roles describe roles/run.invoker` | What is in the role? |
| `gcloud iam list-testable-permissions //cloudresourcemanager.googleapis.com/projects/P` | All possible rights |
| `gcloud asset search-all-iam-policies --scope=organizations/ORG --query='policy:roles/owner'` | Search the **whole organization** |
| `gcloud policy-intelligence troubleshoot-policy iam RESOURCE --principal-email=E --permission=storage.objects.get` | Why may he, or why not? |

`set-iam-policy` replaces **all** bindings. Use `add` and `remove`.

Give a role on **one bucket, one secret or one service**, not on the project.

## Service accounts without keys

A key file works from anywhere, for ever, for everybody who has it. You nearly never need one.

| The code runs on | Use |
|---|---|
| VM, Cloud Run, GKE | Attach a service account |
| GitHub, GitLab, AWS, Azure | Workload Identity Federation |
| Your laptop | `gcloud auth application-default login`, with impersonation |
| Something very old | A key, with an expiry and an alert |

Organizations made since May 2024 forbid new keys from the start. If yours is older, switch it on: [organization policies](security.md#organization-policies).

```bash
gcloud iam service-accounts create web --display-name='shop web'
gcloud iam service-accounts list --format='table(email,disabled)'

# Work as a service account, without a key
gcloud storage ls gs://acme-orders --impersonate-service-account=web@P.iam.gserviceaccount.com
gcloud auth application-default login --impersonate-service-account=web@P.iam.gserviceaccount.com
```

For impersonation you need `roles/iam.serviceAccountTokenCreator` **on that service account**.

**Do not use the default service accounts.** In older projects they have `roles/editor`, and every VM without its own account uses them.

## GitHub Actions without a key

```bash
gcloud iam workload-identity-pools create github --location=global
gcloud iam workload-identity-pools providers create-oidc github --location=global \
  --workload-identity-pool=github \
  --issuer-uri=https://token.actions.githubusercontent.com \
  --attribute-mapping='google.subject=assertion.sub,attribute.repository=assertion.repository,attribute.environment=assertion.environment' \
  --attribute-condition="assertion.repository_owner_id == 'ACME_NUMERIC_ID'"

N=$(gcloud projects describe P --format='value(projectNumber)')
gcloud iam service-accounts add-iam-policy-binding deploy@P.iam.gserviceaccount.com \
  --role=roles/iam.workloadIdentityUser \
  --member="principal://iam.googleapis.com/projects/$N/locations/global/workloadIdentityPools/github/subject/repo:ACME/shop:environment:production"
```

```yaml
permissions:
  contents: read
  id-token: write
steps:
  - uses: google-github-actions/auth@9f7340860df7cdfaba9f643d21e26ff0024a5e77 # v3.1.0
    with:
      workload_identity_provider: projects/123456789/locations/global/workloadIdentityPools/github/providers/github
      service_account: deploy@shop-prod-4821.iam.gserviceaccount.com
```

- **`--attribute-condition` is a must.** Without it, any repository on GitHub can get a token from your pool.
- Use the numeric ID of the owner. A name can be taken by someone else after a rename.
- The exact `subject` ties it to one repository **and** one environment.

## Limit and time

A right that ends by itself:

```bash
gcloud projects add-iam-policy-binding P --member=user:alice@example.com \
  --role=roles/cloudsql.admin \
  --condition='expression=request.time < timestamp("2026-12-31T18:00:00Z"),title=incident-412'
```

Privileged Access Manager does this with a request and an approval. Use it for admin rights.

| Tool | Does |
|---|---|
| IAM Conditions | By time, name or tag of the resource |
| Deny policy | Forbids, also against an `owner`: `gcloud iam policies create` with `--kind=denypolicies` |
| Principal access boundary | A person can work only on these projects |
| Organization policy | What resources may look like, for everybody |

## Find what is too much

```bash
# Basic roles in the project. Goal: only a break-glass group
gcloud projects get-iam-policy P --flatten='bindings[].members' \
  --filter='bindings.role:(roles/owner OR roles/editor)' --format='table(bindings.role,bindings.members)'

# Keys made by people. Goal: an empty list
for sa in $(gcloud iam service-accounts list --format='value(email)'); do
  gcloud iam service-accounts keys list --iam-account="$sa" --managed-by=user \
    --format="value[separator='  '](name.basename(),validAfterTime,validBeforeTime)" | sed "s/^/$sa  /"
done

# Anything open to the world, in the whole organization
gcloud asset search-all-iam-policies --scope=organizations/ORG \
  --query='policy:(allUsers OR allAuthenticatedUsers)' --format='table(resource,policy.bindings.role)'

# Google's advice: rights that were not used for 90 days
gcloud recommender recommendations list --recommender=google.iam.policy.Recommender \
  --location=global --format='table(description,priority)'
```

## Rights that lead to full control

| Right | Why |
|---|---|
| `iam.serviceAccounts.getAccessToken` (`serviceAccountTokenCreator`) | Become that service account |
| `iam.serviceAccounts.actAs` (`serviceAccountUser`) with "create VM", "deploy Cloud Run" or "run a build" | Start something as that account, and take its rights |
| `iam.serviceAccountKeys.create` | A key for ever |
| `resourcemanager.projects.setIamPolicy` | Give yourself everything |
| `iam.roles.update` | Put more into a custom role you already have |
| `cloudbuild.builds.create` | Your code runs as the build account |
| `compute.instances.setMetadata` | Add an SSH key to a VM |
| `deploymentmanager`, `cloudfunctions.functions.update` | Run code with other rights |

Give `serviceAccountUser` and `serviceAccountTokenCreator` on **one service account**. On the project, they count for all accounts in it.
