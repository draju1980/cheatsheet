# Terraform troubleshooting

[Back to Terraform](README.md)

## Runbook: state is locked

```text
Error: Error acquiring the state lock
Lock Info:
  ID:        9f3a1c7e-...
  Operation: OperationTypeApply
  Who:       runner@build-42
  Created:   2026-12-29 10:14:03
```

1. **Is it still running?** Look at `Who` and `Created`, then at that pipeline or person.
2. Still running: wait. `-lock-timeout=10m` waits for you.
3. Really dead: save the state, then remove the lock:

   ```bash
   terraform state pull > backup.tfstate
   terraform force-unlock 9f3a1c7e-...
   ```

4. `terraform plan`. A run that was cut off may have left half its work: see below.

Never unlock while another apply runs. Two writers can destroy the state.

## Runbook: apply failed halfway

Terraform does **not** roll back. What was created stays, and is in the state.

1. Read the **first** error.
2. Fix the cause: a missing right, a limit, a name that is taken.
3. `terraform plan`. It shows only what is still missing.
4. Apply again.
5. `already exists`? It was created but not written to the state. [Import it](refactoring.md#take-over-something-that-exists).
6. A resource is `tainted`? It was created but is not complete. The plan will replace it. If the object is fine: `terraform untaint ADDRESS`.

`errored.tfstate` in the folder means the state could not be saved. Push it back **before** you do anything else: `terraform state push errored.tfstate`.

Do not delete things in the console to start again. That makes it harder.

## Runbook: state is lost

Sign: the plan wants to create everything again. The real infrastructure is still there.

1. **Do not apply.** Stop all pipelines for this state.
2. Are you in the right place? Check the folder, the workspace, the backend `key` and the account. This is the most common reason.
3. Get the last good version back:

   ```bash
   aws s3api list-object-versions --bucket acme-tfstate --prefix prod/network/ \
     --query 'Versions[].[LastModified,VersionId,IsLatest,Size]' --output table
   aws s3api get-object --bucket acme-tfstate --key prod/network/terraform.tfstate \
     --version-id VERSION_ID restored.tfstate
   terraform state push restored.tfstate
   ```

4. If it says that the serial is too old, check that this really is the right file, then add `-force`.
5. `terraform plan` should show no changes, or only recent ones.
6. No old version? Import everything, one part at a time, until the plan is empty.

## Runbook: plan wants to replace something

```bash
terraform plan -no-color | grep -B2 -A2 'forces replacement'
```

| Why | Do |
|---|---|
| You renamed or moved the block | [`moved` block](refactoring.md) |
| You changed a field that cannot change, such as a zone or an identifier | Undo it, or plan a real migration with a backup |
| A new provider version sees it differently | Read its upgrade guide |
| `count` and a list that got shorter | [`for_each`](language.md#count-or-for_each) |
| A newer machine image was found | Fix the image ID |
| It was changed by hand | [Drift](state.md#drift) |

If data is in it, do not go on until you have a backup that you tested.

## Message to fix

| Message | Fix |
|---|---|
| `Backend configuration changed` | `init -migrate-state` to move the state, `-reconfigure` to only switch. Read the question before you say yes |
| `Provider produced inconsistent final plan` | A bug in the provider. Run it again, then update the provider |
| `Invalid for_each argument` | The keys are not known yet. Use fixed keys |
| `Cycle:` | Two resources need each other. Split one of them |
| `Saved plan is stale` | The state changed since the plan. Make a new one |
| `No valid credential sources found` | Not logged in, or the wrong profile |
| `AccessDenied`, `UnauthorizedOperation` | The role lacks a right: [aws/troubleshooting.md](../aws/troubleshooting.md#runbook-access-denied) |
| `Throttling`, `Rate exceeded` | `-parallelism=5` |
| `Instance cannot be destroyed` | `prevent_destroy` does its job. Ask why the plan wants to |

## Look deeper

```bash
TF_LOG=DEBUG TF_LOG_PATH=./tf.log terraform plan      # can hold secrets: delete it afterwards
```
