# Secret Manager and Cloud KMS

[Back to Google Cloud](README.md)

## Secret Manager

| Command | Use |
|---|---|
| `gcloud secrets create db-password --replication-policy=user-managed --locations=europe-west1` | New, data stays in the region |
| `printf '%s' "$PW" \| gcloud secrets versions add db-password --data-file=-` | New value, not in the shell history. `echo` would add a line break |
| `gcloud secrets versions access 3 --secret=db-password` | Read one version |
| `gcloud secrets versions list db-password` | Versions |
| `gcloud secrets versions disable 2 --secret=db-password` | Switch off. Can be undone. **Do this before you destroy** |
| `gcloud secrets versions destroy 2 --secret=db-password` | **Destructive.** Gone for ever |
| `gcloud secrets add-iam-policy-binding db-password --member=serviceAccount:SA --role=roles/secretmanager.secretAccessor` | Rights for **one** secret |

- Give `secretAccessor` on the secret, never on the project. On the project it opens all secrets.
- `roles/editor` cannot read values. `roles/owner` can.
- Use a fixed version in production. With `latest`, a wrong value reaches all services at once, and you cannot go back by a deploy.

| Used from | How |
|---|---|
| Cloud Run | `--set-secrets` |
| GKE | The Secret Manager add-on (CSI), or [External Secrets](../devsecops/secrets.md#secrets-in-kubernetes) |
| Cloud Build | `availableSecrets` in the build file |
| Code | The client library. Keep the value for some minutes |

**Rotation:** Secret Manager only **reminds** you, with a Pub/Sub message. Changing the password is your job, for example with a function:

1. Make the new password in the database.
2. Add it as a new version.
3. Switch the services to it.
4. Disable the old version, wait some days, then destroy it.

Reads are not logged by default. Switch on [Data Access logs](monitoring.md#audit-logs) for Secret Manager.

## Cloud KMS

| Word | Is |
|---|---|
| Key ring | A group of keys in one location. **Can never be deleted** |
| Key | Has versions. New data uses the primary one |
| CMEK | Your key encrypts data in a Google service |
| HSM, EKM | The key lives in special hardware, or outside Google |

```bash
gcloud kms keyrings create data --location=europe-west1
gcloud kms keys create orders --keyring=data --location=europe-west1 --purpose=encryption \
  --rotation-period=90d --next-rotation-time=2027-03-01T00:00:00Z --destroy-scheduled-duration=30d

# The service agent of Cloud Storage must be allowed to use the key
gcloud kms keys add-iam-policy-binding orders --keyring=data --location=europe-west1 \
  --member="serviceAccount:$(gcloud storage service-agent --project=P)" \
  --role=roles/cloudkms.cryptoKeyEncrypterDecrypter
```

| Command | Use |
|---|---|
| `gcloud kms keys list --keyring=data --location=L` | Keys |
| `gcloud kms keys versions disable 1 --key=orders --keyring=data --location=L` | Stop using it. Can be undone |
| `gcloud kms keys versions destroy 1 --key=orders --keyring=data --location=L` | **Destructive** after the waiting time. All data with this version is lost |
| `gcloud kms keys versions restore 1 --key=orders --keyring=data --location=L` | Change your mind in time |

- Rotation does not encrypt old data again. Keep old versions for as long as the data lives.
- Key and data must be in the same location.
- Keep the keys in their **own project**, with other admins.
- An error with `cloudkms.cryptoKeyVersions.useToEncrypt` means that the **service agent** needs the role, not you.
