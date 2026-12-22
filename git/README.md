# Git

`git switch` and `git restore` need Git 2.23 or newer. Examples assume the shared branch is `main` and the remote is `origin`.

## Files

| File | What it covers |
| --- | --- |
| [setup.md](setup.md) | Config, SSH and tokens, init and clone, .gitignore, line endings, signed commits |
| [daily.md](daily.md) | Status, staging, committing, diff, stash |
| [branches.md](branches.md) | Branches, merge, rebase, conflicts, squash, cherry-pick |
| [remotes.md](remotes.md) | Fetch, pull, push, force push, tracking, forks |
| [history.md](history.md) | Log, show, blame, bisect, finding deleted files |
| [undo.md](undo.md) | Restore, reset, revert, amend, clean, reflog recovery |
| [releases.md](releases.md) | Tags, versioning, hotfix, backport, rollback |
| [workflow.md](workflow.md) | Branching strategies, pull requests, branch protection, CI/CD, GitOps |
| [security.md](security.md) | Leaked secrets, hooks, Gitleaks setup, removing files from history |
| [large-repos.md](large-repos.md) | Slow clones, LFS, submodules, subtrees |

## Problem to first command

| Problem | Run first | More |
| --- | --- | --- |
| Secret pushed | Revoke and rotate the secret, before any Git command | [security](security.md#runbook-secret-committed-and-pushed) |
| Bad commit in production | Redeploy the last good version, then `git revert` | [releases](releases.md#runbook-bad-commit-in-production) |
| Force push wiped `main` | `git reflog show origin/main` on a teammate's clone; do not fetch | [remotes](remotes.md#runbook-force-push-wiped-main) |
| Lost commits after `reset --hard` | `git reflog` | [undo](undo.md#runbook-recover-lost-commits) |
| Deleted a branch | `git reflog` | [undo](undo.md#runbook-recover-a-deleted-branch) |
| Committed to the wrong branch | `git branch NEW_BRANCH` before any reset | [undo](undo.md#runbook-committed-to-the-wrong-branch) |
| Undo a pushed commit | `git revert SHA` | [undo](undo.md#undo-commits) |
| Undo the last local commit, keep changes | `git reset --soft HEAD~1` | [undo](undo.md#undo-commits) |
| Push rejected, non-fast-forward | `git pull --rebase` | [remotes](remotes.md#runbook-push-rejected) |
| Merge or rebase went wrong halfway | `git merge --abort` or `git rebase --abort` | [branches](branches.md#resolve-conflicts) |
| Detached HEAD with work to keep | `git switch -c NEW_BRANCH` | [branches](branches.md#branches) |
| File in `.gitignore` still tracked | `git rm --cached FILE` | [setup](setup.md#gitignore) |
| File deleted weeks ago | `git log --diff-filter=D --oneline -- PATH` | [history](history.md#runbook-restore-a-file-deleted-weeks-ago) |
| Bug appeared, nobody knows when | `git bisect start` | [history](history.md#find-the-commit-that-broke-it) |
| Every line shows as changed | `git ls-files --eol FILE` | [setup](setup.md#line-endings) |
| Repo slow to clone | `git count-objects -vH` | [large-repos](large-repos.md) |

## Three rules

1. Never rebase or force push a branch other people use.
2. On shared branches use `git revert`, not `git reset`.
3. Commit or stash before a merge, rebase or reset. Uncommitted work cannot be recovered from the reflog.
