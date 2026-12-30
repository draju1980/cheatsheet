# Cloud Storage and disks

[Back to Google Cloud](README.md)

Use `gcloud storage`. `gsutil` is the older tool, and slower.

## Commands

| Command | Use |
|---|---|
| `gcloud storage ls -l gs://B/path/` | List |
| `gcloud storage du -s -r gs://B` | Size |
| `gcloud storage cp FILE gs://B/path/` | Copy |
| `gcloud storage rsync -r --dry-run --delete-unmatched-destination-objects ./dist gs://B` | What would change? Without `--dry-run` it is **destructive** |
| `gcloud storage buckets describe gs://B` | All settings |
| `gcloud storage sign-url gs://B/F --duration=15m --impersonate-service-account=SA` | A link for 15 minutes, without a key file |

## Safe bucket

```bash
gcloud storage buckets create gs://acme-orders --location=europe-west1 \
  --uniform-bucket-level-access --public-access-prevention \
  --default-encryption-key=projects/P/locations/europe-west1/keyRings/data/cryptoKeys/orders \
  --soft-delete-duration=30d
gcloud storage buckets update gs://acme-orders --versioning --lifecycle-file=lifecycle.json
```

| Setting | Why |
|---|---|
| Uniform access | Only IAM counts. Without it, each file can have its own hidden rights |
| Public access prevention | Nobody can make it public. Force it for all with an [organization policy](security.md#organization-policies) |
| Soft delete | Deleted things can come back, also a whole bucket. On by default for seven days, and it costs storage |
| Versioning | Old versions of a file |
| Retention policy, locked | Nobody can delete before the time is over. **Locking cannot be undone** |

`lifecycle.json`:

```json
{
  "rule": [
    { "action": { "type": "SetStorageClass", "storageClass": "NEARLINE" }, "condition": { "age": 30 } },
    { "action": { "type": "SetStorageClass", "storageClass": "ARCHIVE" }, "condition": { "age": 365 } },
    { "action": { "type": "Delete" }, "condition": { "numNewerVersions": 3, "daysSinceNoncurrentTime": 30 } },
    { "action": { "type": "AbortIncompleteMultipartUpload" }, "condition": { "age": 7 } }
  ]
}
```

| Class | For | At least |
|---|---|---|
| Standard | Used often | |
| Nearline | Once a month | 30 days |
| Coldline | Every three months | 90 days |
| Archive | Once a year | 365 days |

All of them answer at once, also Archive. Reading costs more.

## Rights

| Role | May |
|---|---|
| `roles/storage.objectViewer` | Read and list files |
| `roles/storage.objectCreator` | Write new files, not read or replace. **Good for uploads and logs** |
| `roles/storage.objectUser` | Read, write, delete files |
| `roles/storage.admin` | Also change the bucket and its rights |

## Check all buckets

```bash
gcloud storage buckets list \
  --format='table(name,public_access_prevention,uniform_bucket_level_access,versioning_enabled,location)'

for b in $(gcloud storage buckets list --format='value(storage_url)'); do
  gcloud storage buckets get-iam-policy "$b" --format=json | grep -qE 'allUsers|allAuthenticatedUsers' && echo "PUBLIC $b"
done
```

`public_access_prevention: inherited` means that the organization decides. If there is no such policy, it is **off**.

## Get something back

```bash
gcloud storage ls -a gs://B/FILE                          # versions, with their number after the #
gcloud storage cp gs://B/FILE#1735500000000000 gs://B/FILE
gcloud storage ls --soft-deleted gs://B/**
gcloud storage restore gs://B/FILE
```

## Disks

| Command | Use |
|---|---|
| `gcloud compute disks list --filter='-users:*' --format='table(name,zone.basename(),sizeGb)'` | Used by nobody, but you pay |
| `gcloud compute snapshots create S --source-disk=D --source-disk-zone=Z` | Snapshot |
| `gcloud compute resource-policies create snapshot-schedule daily --region=R --max-retention-days=14 --daily-schedule --start-time=02:00` | Every day. Then attach it to the disk |
| `gcloud compute disks resize D --size=200 --zone=Z` | Grow. Then grow the file system: [linux/disk.md](../linux/disk.md) |

Disks are always encrypted. With your own KMS key (`--kms-key`) you can also take the access away.
