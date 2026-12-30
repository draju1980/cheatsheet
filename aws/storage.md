# S3 and EBS

[Back to AWS](README.md)

## S3 commands

| Command | Use |
|---|---|
| `aws s3 ls s3://B/path/ --summarize --human-readable --recursive` | List and size |
| `aws s3 cp FILE s3://B/path/` | Copy |
| `aws s3 sync ./dist s3://B/ --delete --dryrun` | What would change? Without `--dryrun` it does it. `--delete` is **destructive** |
| `aws s3 presign s3://B/KEY --expires-in 900` | A link for 15 minutes |
| `aws s3api head-object --bucket B --key KEY` | Size, encryption, version |

## Safe bucket

New buckets already block public access, encrypt objects and ignore ACLs. Leave it like that. Add this:

```hcl
resource "aws_s3_bucket" "orders" {
  bucket = "acme-orders"
}

resource "aws_s3_bucket_public_access_block" "orders" {
  bucket                  = aws_s3_bucket.orders.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_versioning" "orders" {
  bucket = aws_s3_bucket.orders.id
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_lifecycle_configuration" "orders" {
  bucket = aws_s3_bucket.orders.id
  rule {
    id     = "clean-up"
    status = "Enabled"
    filter {}
    noncurrent_version_expiration {
      noncurrent_days = 90
    }
    abort_incomplete_multipart_upload {
      days_after_initiation = 7
    }
  }
}

resource "aws_s3_bucket_policy" "orders" {
  bucket = aws_s3_bucket.orders.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Sid       = "TLSOnly"
      Effect    = "Deny"
      Principal = "*"
      Action    = "s3:*"
      Resource  = [aws_s3_bucket.orders.arn, "${aws_s3_bucket.orders.arn}/*"]
      Condition = { Bool = { "aws:SecureTransport" = "false" } }
    }]
  })
}
```

| Also | Why |
|---|---|
| Block public access for the **whole account** | One setting covers every bucket: `aws s3control put-public-access-block` |
| Own KMS key for sensitive data | Two doors: S3 and KMS |
| Object Lock for backups and logs | Nobody can delete them, not even an admin in `COMPLIANCE` mode |
| CloudTrail data events for sensitive buckets | Without them you never learn who read a file |
| Public website? | CloudFront with Origin Access Control. The bucket stays private |

## Check all buckets

```bash
aws s3control get-public-access-block --account-id "$(aws sts get-caller-identity --query Account --output text)"

for b in $(aws s3api list-buckets --query 'Buckets[].Name' --output text); do
  pub=$(aws s3api get-bucket-policy-status --bucket "$b" --query PolicyStatus.IsPublic --output text 2>/dev/null || echo "no policy")
  ver=$(aws s3api get-bucket-versioning --bucket "$b" --query Status --output text)
  echo "$b public=$pub versioning=$ver"
done
```

## Storage classes

| Class | For | Read back |
|---|---|---|
| Standard | Used often | at once |
| Intelligent-Tiering | You do not know | at once |
| Standard-IA | Less than once a month | at once, with a fee |
| Glacier Instant | A few times a year | at once, with a fee |
| Glacier Flexible | Archive | minutes to hours |
| Glacier Deep Archive | Must keep, never read | 12 hours or more |

A lifecycle rule moves things by age. The cheap classes charge for a minimum time and for each object, so do not use them for many small files.

## Delete by mistake

With versioning, a delete only adds a marker. Remove the marker, and the file is back:

```bash
aws s3api list-object-versions --bucket B --prefix KEY --query 'DeleteMarkers[?IsLatest].[Key,VersionId]' --output text
aws s3api delete-object --bucket B --key KEY --version-id MARKER_VERSION_ID
```

## EBS

| Command | Use |
|---|---|
| `aws ec2 describe-volumes --filters Name=status,Values=available --query 'Volumes[].[VolumeId,Size]' --output table` | Unused, but you pay |
| `aws ec2 create-snapshot --volume-id V --description TEXT` | Snapshot |
| `aws ec2 modify-volume --volume-id V --size 200` | Grow. Then grow the file system: [linux/disk.md](../linux/disk.md) |
| `aws ec2 enable-ebs-encryption-by-default` | All new volumes in this region are encrypted |
| `aws ec2 enable-snapshot-block-public-access --state block-all-sharing` | No snapshot can be made public |

```bash
# Snapshots open to the whole world. Must be empty
aws ec2 describe-snapshots --owner-ids self --restorable-by-user-ids all --query 'Snapshots[].SnapshotId' --output text
```
