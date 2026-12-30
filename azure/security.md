# Azure security

[Back to Azure](README.md)

## Baseline

- [ ] MFA for everyone, passkeys or hardware keys for admins
- [ ] Fewer than five Global Administrators, through PIM
- [ ] Two emergency accounts, tested, with an alert
- [ ] Conditional Access: no old sign-in methods
- [ ] Users cannot register apps or approve them
- [ ] A subscription for each environment, under management groups
- [ ] Defender for Cloud on: at least the free posture part, paid plans for production
- [ ] Azure Policy: regions, no public access, diagnostic settings
- [ ] Activity log and Entra logs go to Log Analytics
- [ ] Private endpoints for data, public access off
- [ ] Locks on production
- [ ] Managed identities. No client secrets

[Prowler](../devsecops/prowler.md) checks most of this: `prowler azure --az-cli-auth`.

## Services

| Service | Does |
|---|---|
| Defender for Cloud | Score, wrong settings, attack paths, alerts for servers, storage, containers, databases |
| Microsoft Sentinel | SIEM: collects logs, finds patterns, automates answers |
| Defender XDR | Identities, mail, devices |
| Azure Firewall, DDoS Protection, WAF | Network |
| Entra ID Protection | Risky sign-ins and users |

```bash
az security pricing list --query "value[].{plan:name, tier:pricingTier}" -o table
az security alert list --query "[?status=='Active'].{time:timeGeneratedUtc, sev:severity, what:alertDisplayName}" -o table
az security assessment list --query "[?status.code=='Unhealthy'].displayName" -o tsv | sort | uniq -c | sort -rn | head -20
```

`Free` in the first list means: no alerts for this kind of resource.

## Common mistakes

| Mistake | Result |
|---|---|
| Client secret in the code or pipeline | The most common way in |
| `Contributor` on the subscription for a pipeline | One stolen token changes everything |
| Storage account keys in use | All data with one text, and you never learn who |
| Service principal that is also `Application Administrator` | Can take over other apps, and through them the tenant |
| `Allow Azure services` on a database firewall | Lets in **all** Azure customers, not only you |
| NSG with `Any` on 3389 | Attacked within minutes |
| Old guest accounts | Nobody watches them |

## Runbook: an identity was stolen

**A person:**

```bash
az ad user update --id USER@example.com --account-enabled false
az rest --method POST --url "https://graph.microsoft.com/v1.0/users/USER@example.com/revokeSignInSessions"
```

Then reset the password and the MFA methods. Tokens that are already out can work for up to an hour.

**An app or service principal:**

```bash
az ad sp update --id APP_ID --set accountEnabled=false
az ad app credential list --id APP_ID -o table            # is one there that you did not add?
az ad app credential delete --id APP_ID --key-id KEY_ID
az role assignment list --assignee APP_ID --all -o table  # what could it do?
```

Next:

1. What did it do? `AzureActivity | where Caller == "..."`, and `AuditLogs` for the directory.
2. Look for what was left behind:

   | Look for | Where |
   |---|---|
   | New credentials or federated credentials on apps | Entra audit log: "Add service principal credentials" |
   | New role assignments, new users and guests | Activity log, audit log |
   | New consent for apps | Enterprise applications |
   | Mail forwarding rules | Exchange |
   | VMs in strange regions, automation runbooks, Functions | Resource Graph |

3. Rotate the secrets it could read: Key Vault, storage keys, app settings.
4. Only then switch it on again, with federation in place of the secret.

## Runbook: a VM is compromised

1. Do not delete it, do not switch it off.
2. NSG on its network card that denies everything, in and out. Existing connections can go on for a while.
3. Remove its managed identity: `az vm identity remove -g RG -n VM`. Tokens already out still work until they expire, so also remove its role assignments.
4. Snapshot the disks to a subscription that others cannot reach.
5. Look at Defender alerts, sign-in logs and flow logs.
6. Build a new one from a clean image.

More: [incident-response.md](../devsecops/incident-response.md).
