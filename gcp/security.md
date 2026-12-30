# Google Cloud security

[Back to Google Cloud](README.md)

## Baseline

- [ ] Super admins: two or three, separate accounts, hardware keys, not used every day
- [ ] MFA for everyone, passkeys or hardware keys for admins
- [ ] One project for each app and environment, under folders
- [ ] No `owner` or `editor` for people and service accounts
- [ ] No service account keys: organization policy
- [ ] Organization policies from the list below
- [ ] Admin Activity and Data Access logs go to a separate project
- [ ] Security Command Center on, for the organization
- [ ] `default` network deleted, no public addresses on VMs
- [ ] Buckets: public access prevention for all
- [ ] Budget alerts, and somebody reads them
- [ ] Essential Contacts set, so that Google reaches you: `gcloud essential-contacts list --organization=ORG`

[Prowler](../devsecops/prowler.md) checks most of this: `prowler gcp --project-id P`, or against a standard with `--compliance cis_5.0_gcp`.

## Services

| Service | Does |
|---|---|
| Security Command Center | Wrong settings, attacks, attack paths. Standard is free, the paid tiers find threats |
| Cloud Armor | WAF and DDoS protection |
| Identity-Aware Proxy | Login in front of internal web apps and SSH |
| VPC Service Controls | Stops data from leaving |
| Sensitive Data Protection | Finds personal data |
| Assured Workloads | Region and staff rules for authorities |
| Google SecOps | SIEM |

```bash
gcloud scc findings list organizations/ORG --source=- --location=global \
  --filter='state="ACTIVE" AND mute!="MUTED" AND (severity="CRITICAL" OR severity="HIGH")' \
  --format='table(finding.category,finding.severity,finding.resourceName)'
```

## Organization policies

They limit **what** can be made, also for an `owner`.

| Constraint | Stops |
|---|---|
| `iam.managed.disableServiceAccountKeyCreation` | New keys |
| `iam.managed.disableServiceAccountKeyUpload` | Own keys put in |
| `iam.automaticIamGrantsForDefaultServiceAccounts` | `editor` for default accounts |
| `iam.allowedPolicyMemberDomains` | Rights for people outside your company |
| `storage.publicAccessPrevention` | Public buckets |
| `storage.uniformBucketLevelAccess` | Hidden rights on files |
| `compute.vmExternalIpAccess` | Public addresses on VMs |
| `compute.skipDefaultNetworkCreation` | The `default` network |
| `compute.requireOsLogin` | SSH keys in metadata |
| `sql.restrictPublicIp` | Public databases |
| `gcp.resourceLocations` | Other regions |

Organizations made since May 2024 have some of these from the start. Check yours:

```bash
gcloud org-policies list --organization=ORG
gcloud org-policies describe storage.publicAccessPrevention --effective --project=P
```

`policy.yaml`, first as a dry run:

```yaml
name: organizations/ORG/policies/storage.publicAccessPrevention
dryRunSpec:
  rules:
    - enforce: true
```

```bash
gcloud org-policies set-policy policy.yaml --update-mask=dryRunSpec
```

Look in the audit log for what would break. Then write `spec` in place of `dryRunSpec`. A policy works on **new** things and changes. What already exists stays, so clean it up yourself.

## VPC Service Controls

IAM asks "who?". This asks "**from where, and to where?**". Even with a stolen token, nobody can copy data to a project outside the fence.

1. Put the projects with sensitive data into a perimeter.
2. Choose the services: `storage.googleapis.com`, `bigquery.googleapis.com`, `secretmanager.googleapis.com`.
3. **Start in dry run.** It breaks many things that nobody thought of, such as CI.
4. Allow exceptions with ingress and egress rules.
5. Switch it on.

```bash
gcloud access-context-manager perimeters list --policy=POLICY
gcloud logging read 'log_id("cloudaudit.googleapis.com/policy")' --freshness=1d --limit=20 \
  --format='table(timestamp,protoPayload.authenticationInfo.principalEmail,protoPayload.serviceName,protoPayload.metadata.violationReason)'
```

## API keys

An API key (`AIza...`) says only which project pays. It is **not a login**.

- Limit each one to certain APIs **and** to certain websites, apps or addresses.
- A key that was made for Maps may also open other APIs that are enabled in the same project, such as Gemini. Check the old ones.

```bash
gcloud services api-keys list --format='table(displayName,uid,createTime,restrictions.apiTargets[].service.list())'
```

An empty last column means: works for all APIs.

## Runbook: a service account key leaked

Google may switch off a key by itself when it finds it in public. Do not wait for that.

```bash
SA=web@P.iam.gserviceaccount.com
gcloud iam service-accounts keys list --iam-account="$SA" --managed-by=user
gcloud iam service-accounts keys disable KEY_ID --iam-account="$SA"          # 1. key off. Can be undone
gcloud iam service-accounts disable "$SA"                                    # 2. whole account off, stops the real app too
```

3. Tokens made with the key can **live for up to an hour**. Disabling the account is the safe way. Is that not possible? Remove its roles.
4. What did it do?

   ```bash
   gcloud logging read "protoPayload.authenticationInfo.principalEmail=\"$SA\"" --freshness=30d \
     --format='table(timestamp,protoPayload.methodName,protoPayload.requestMetadata.callerIp,protoPayload.resourceName)'
   ```

   `protoPayload.authenticationInfo.serviceAccountKeyName` tells you which key was used.

5. Look for what they left behind, in **every** project where it had rights:

   ```bash
   gcloud asset search-all-iam-policies --scope=organizations/ORG --query="policy:$SA" --format='table(resource,policy.bindings.role)'
   gcloud asset search-all-resources --scope=organizations/ORG --query='createTime>2026-12-28' \
     --format='table(assetType.basename(),name.basename(),location,createTime)'
   ```

   New keys, service accounts, bindings, VMs with GPUs, Cloud Run services, workload identity providers.

6. Rotate the secrets that it could read.
7. Delete the key. Replace it with [a login without keys](iam.md#service-accounts-without-keys).

## Runbook: a person's account was taken over

1. In the Google Admin console: suspend the user, end all sessions, take away app access (OAuth tokens).
2. Reset the password and the second factor.
3. Look at the audit log for this person: IAM changes, keys, new VMs.
4. Look at the Workspace log: new mail rules, new app passwords, shared files.

`gcloud auth revoke` on a laptop does not help when the token was already copied.

## Runbook: a VM is compromised

1. Do not stop or delete it.
2. Take away its rights: remove the roles of its service account. It is often shared, so tell the others.
3. Cut the network, with a tag and two rules that win over all others:

   ```bash
   gcloud compute instances add-tags VM --zone=Z --tags=quarantine
   gcloud compute firewall-rules create quarantine-in  --network=prod --priority=0 --direction=INGRESS --action=DENY --rules=all --target-tags=quarantine
   gcloud compute firewall-rules create quarantine-out --network=prod --priority=0 --direction=EGRESS  --action=DENY --rules=all --target-tags=quarantine
   ```

4. Take it out of the instance group, or auto-healing deletes the evidence: `gcloud compute instance-groups managed abandon-instances`.
5. Snapshot all disks, copy them to the security project.
6. Look at flow logs, audit logs and Security Command Center.
7. Build a new one from a clean image.

More: [incident-response.md](../devsecops/incident-response.md).
