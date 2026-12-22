# Undo and recover

[Back to Git](README.md)

## Which undo do I need

| Situation | Command |
| --- | --- |
| Throw away edits in a file | `git restore FILE` |
| Unstage a file, keep the edits | `git restore --staged FILE` |
| Fix the last commit, not pushed | `git commit --amend` |
| Undo the last commit, not pushed | `git reset --soft HEAD~1` |
| Undo a commit that is pushed | `git revert SHA` |

## Undo file changes

| Command | Use |
| --- | --- |
| `git restore --staged FILE` | Unstage; the change stays in the file |
| `git restore FILE` | **Destructive.** Discard unstaged edits |
| `git restore --staged --worktree FILE` | **Destructive.** Discard staged and unstaged edits |
| `git restore .` | **Destructive.** Discard unstaged edits under this folder |

There is no undo for these. If unsure, use `git stash` instead. Older forms: `git checkout -- FILE` and `git reset HEAD FILE`.

## Undo commits

| Command | Use |
| --- | --- |
| `git commit --amend -m "MESSAGE"` | Fix the last message |
| `git commit --amend --no-edit` | Add staged files to the last commit |
| `git reset --soft HEAD~1` | Undo the commit, keep changes staged |
| `git reset HEAD~1` | Undo the commit, keep changes unstaged (`--mixed`, the default) |
| `git reset --hard HEAD~1` | **Destructive.** Undo the commit and discard all uncommitted changes |
| `git revert SHA` | New commit that undoes an old one; safe on shared branches |
| `git revert --no-edit OLDEST^..NEWEST` | Revert a range |
| `git revert -m 1 MERGE_SHA` | Revert a merge, keeping the `main` side |

`reset` and `amend` rewrite history, so use them only on commits nobody else has.

After reverting a merge, Git still treats that branch as merged. To bring the feature back, revert the revert first.

## Delete untracked files

| Command | Use |
| --- | --- |
| `git clean -nd` | Dry run; always do this first |
| `git clean -fd` | **Destructive.** Delete untracked files and folders |
| `git clean -fdx` | **Destructive.** Also ignored files, such as `.env` |

## Runbook: recover lost commits

After a bad `reset --hard` or rebase:

```bash
git reflog                           # find the line before the mistake
git branch rescue SHA                # safest: a new branch at that commit
git log --oneline rescue
```

The reflog is local to your machine. By default, commits no longer on any branch can expire after about 30 days, so act soon. It cannot bring back work that was never committed.

## Runbook: recover a deleted branch

```bash
git reflog                           # or use the hash printed when you deleted it
git branch BRANCH SHA
```

If it was on GitHub, try **Restore branch** on the closed pull request, or ask a teammate to push their copy.

## Runbook: committed to the wrong branch

Not pushed yet, and the commits belong on a new branch:

```bash
git status                           # must be clean
git branch feature/NAME              # 1. save the commits first
git reset --hard origin/main         # 2. then move main back
git switch feature/NAME
```

The target branch already exists:

```bash
git switch EXISTING_BRANCH
git cherry-pick SHA
git switch main
git reset --hard origin/main
```

Already pushed to `main`: use `git revert`, not `reset`.
