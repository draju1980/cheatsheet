# Terraform

[Back to all topics](../README.md)

You describe the infrastructure. Terraform compares it with what exists, and makes only the changes that are needed. Everything here also works with OpenTofu: type `tofu` in place of `terraform`.

## Files

| File | Covers |
|---|---|
| [commands.md](commands.md) | Daily commands, reading a plan, versions and the lock file |
| [state.md](state.md) | Backends, locking, drift, recovery |
| [language.md](language.md) | Variables, `for_each`, lifecycle, data sources |
| [modules.md](modules.md) | Modules, and folders for environments |
| [refactoring.md](refactoring.md) | Rename, move, import, remove without rebuilding |
| [security.md](security.md) | Secrets, scanning, access, guard rails |
| [pipeline.md](pipeline.md) | Plan on the pull request, apply after approval |
| [troubleshooting.md](troubleshooting.md) | Runbooks: stuck lock, failed apply, lost state, unwanted replace |

## Terraform or something else

| Tool | For |
|---|---|
| Terraform, OpenTofu | Create cloud resources, many providers |
| Ansible | Configure what runs **inside** servers |
| CloudFormation, Bicep | One cloud only. The cloud keeps the state |
| Pulumi, CDK | The same job, in a programming language |
| Crossplane | Create cloud resources from Kubernetes |

Terraform makes the server, [Ansible](../ansible/README.md) configures it.

Terraform has had a business licence (BUSL) since version 1.6. OpenTofu is the open-source fork. The two are slowly growing apart, so choose one for each project.

## Problem to runbook

| Problem | Go to |
|---|---|
| `Error acquiring the state lock` | [troubleshooting.md](troubleshooting.md#runbook-state-is-locked) |
| Apply failed halfway | [troubleshooting.md](troubleshooting.md#runbook-apply-failed-halfway) |
| The plan wants to create everything again | [troubleshooting.md](troubleshooting.md#runbook-state-is-lost) |
| The plan wants to replace a database | [troubleshooting.md](troubleshooting.md#runbook-plan-wants-to-replace-something) |
| Someone changed it in the console | [state.md](state.md#drift) |
| A secret is in the state | [security.md](security.md#runbook-a-secret-is-in-the-state) |

## Rules

- Read the whole plan. Look for `destroy` and `must be replaced`.
- Apply the **saved** plan that was reviewed.
- Remote state, encrypted, with versions and locking.
- Small states. One for each environment and part.
- Only the pipeline may change production.
- Commit `.terraform.lock.hcl`. Never commit state, plans or `.terraform/`.
