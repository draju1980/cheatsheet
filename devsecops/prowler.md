# Prowler

[Back to DevSecOps](README.md)

Checks your **real** cloud account: AWS, Azure, Google Cloud, Kubernetes, Microsoft 365, GitHub. Checkov reads the code. Prowler finds what somebody clicked in the console.

It only reads. It changes nothing.

## Install and run

```bash
pipx install prowler
prowler aws                                               # everything. Takes a while
prowler aws --severity critical high --status FAIL
prowler aws --compliance cis_7.0_aws                      # against a standard
prowler aws --services iam s3 ec2 --region eu-west-1 eu-central-1
prowler aws --checks iam_root_mfa_enabled s3_account_level_public_access_blocks
prowler azure --az-cli-auth
prowler kubernetes --context prod
```

| Command | Use |
|---|---|
| `prowler aws --list-checks` | All checks |
| `prowler aws --list-compliance` | All standards: CIS, PCI, ISO 27001, SOC 2, GDPR |
| `prowler aws -M csv html json-ocsf` | Output formats. Go to `output/` |
| `prowler aws --profile NAME` | Another profile |
| `prowler aws -R arn:aws:iam::123456789012:role/prowler` | Take on a role, for other accounts |
| `prowler aws --mutelist-file mute.yaml` | Your exceptions |

**The report shows every weak point of your company.** Keep it like a password.

Exit code 3 means that there were failed checks. `-z` (`--ignore-exit-code-3`) turns this off, for a report-only job.

## Rights

A role with the AWS policies `SecurityAudit` and `ViewOnlyAccess`. Not an administrator. For an organization, make the role in each account with a StackSet.

## Exceptions

```yaml
Mutelist:
  Accounts:
    "123456789012":
      Checks:
        "s3_bucket_public_access":
          Regions: ["*"]
          Resources: ["acme-website"]
          Description: "Public website. SEC-151, owner: web team, review 2027-03-31"
```

## Fix these first

| Finding | See |
|---|---|
| Root without MFA, or with access keys | [aws/security.md](../aws/security.md#baseline-for-every-account) |
| Access keys older than 90 days | [aws/iam.md](../aws/iam.md#find-what-is-too-much) |
| Public buckets, snapshots, databases | [aws/storage.md](../aws/storage.md) |
| Security groups open on 22, 3389, database ports | [networking/aws.md](../networking/aws.md) |
| CloudTrail or GuardDuty off in some region | [aws/monitoring.md](../aws/monitoring.md) |
| IMDSv1 allowed | [aws/compute.md](../aws/compute.md#ec2) |

## Every week, by itself

1. A scheduled CI job signs in with [OIDC](secrets.md#no-stored-cloud-keys-oidc) to the read-only role.
2. `prowler aws --severity critical high --status FAIL -M json-ocsf csv`
3. Send the result to [DefectDojo](defectdojo.md) or Security Hub (`--security-hub`).
4. Compare with last week. **New** findings get a ticket.

## Other tools

| Tool | For |
|---|---|
| ScoutSuite | A similar report, several clouds |
| Steampipe | Ask your cloud with SQL |
| Cloud Custodian | Finds **and repairs**, with rules |
| Security Hub, Defender for Cloud | From the cloud itself, all the time |
| Cartography | Shows who can reach what, as a graph |
