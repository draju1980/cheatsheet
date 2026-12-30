# Threat modeling

[Back to DevSecOps](README.md)

Think about attacks **before** you build. One hour with three people finds design mistakes that no scanner sees.

Four questions:

1. What are we building?
2. What can go wrong?
3. What do we do about it?
4. Did we do a good job?

## When

New service, new data, new way in from outside, a change to login or rights, or a new outside partner. Not for every ticket.

## 1. Draw it

Boxes, arrows, and a line wherever trust changes. Ten minutes on a whiteboard is enough.

```text
 browser  ==internet==>  gateway --> api --> database
                            |         |
                            |         +--> payment partner  ==other company==
                            +--> login (OIDC)
```

At every `==` line, someone you do not trust is on the other side.

## 2. STRIDE

Go through each arrow and box:

| Letter | Question | Usual answer |
|---|---|---|
| **S**poofing | Can someone pretend to be another? | Login, mTLS, signed tokens |
| **T**ampering | Can someone change data? | TLS, signatures, checks on input |
| **R**epudiation | Can someone deny it? | Audit log that nobody can change |
| **I**nformation disclosure | Can someone see too much? | Rights on each object, encryption, no details in errors |
| **D**enial of service | Can someone stop it? | Limits, timeouts, queues |
| **E**levation of privilege | Can someone get more rights? | Least privilege, checks on the server |

Questions that find something nearly every time:

- Change the ID in the URL: do I see another customer's order?
- What if this message comes twice, or a million times?
- What can someone do who has **this one** token?
- Who can change the pipeline, the config, the feature flag?
- What does a former employee still have?
- What happens if the partner is hacked?

## 3. Decide

| Threat | Chance | Harm | Decision | Ticket |
|---|---|---|---|---|
| Customer reads other people's orders | high | high | Check the owner on every read. Test for it | SHOP-311 |
| Partner sends false webhooks | medium | high | Check the signature and the time | SHOP-312 |
| Mass download of the catalogue | high | low | Accept | owner: product |

Fix, avoid, hand over, or accept. Each accepted one has a name next to it. **No ticket means it will not happen.**

## 4. Keep it

A file in the repository, `docs/threat-model.md`, with the drawing, the table and the date. Look at it again when the drawing changes.

## Tools

| Tool | Is |
|---|---|
| OWASP Threat Dragon | Drawing and lists, free |
| Microsoft Threat Modeling Tool | Suggests threats, Windows only |
| pytm, Threagile | The model as code |
| "Elevation of Privilege" cards | A game for the team. Good for the first time |
| MITRE ATT&CK, and its matrix for containers | What attackers really do |

## Lists to compare with

**OWASP Top 10, 2025:**

| | Risk | Look at |
|---|---|---|
| A01 | Broken access control | Rights on each object. Also covers SSRF |
| A02 | Security misconfiguration | [Checkov](checkov.md), [Prowler](prowler.md) |
| A03 | Software supply chain failures | [supply-chain.md](supply-chain.md), [dependencies.md](dependencies.md) |
| A04 | Cryptographic failures | TLS, password hashes, KMS |
| A05 | Injection | [Semgrep](semgrep.md), [CodeQL](codeql.md) |
| A06 | Insecure design | This page |
| A07 | Authentication failures | MFA, sessions |
| A08 | Software or data integrity failures | [Signatures](cosign.md) |
| A09 | Security logging and alerting failures | [incident-response.md](incident-response.md) |
| A10 | Mishandling of exceptional conditions | What does it do on an error? Refuse, never let through |

OWASP also has lists for APIs, Kubernetes, CI/CD and apps with language models.
