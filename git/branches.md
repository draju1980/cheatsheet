# Branches, merge and rebase

[Back to Git](README.md)

## Branches

A branch is a pointer to one commit, not a copy of the code. HEAD is where you are now.

| Command | Use |
| --- | --- |
| `git switch BRANCH` | Move to a branch |
| `git switch -c BRANCH` | Create and move |
| `git switch -` | Back to the previous branch |
| `git branch -vv` | Local branches, upstream, ahead/behind |
| `git branch -a` | Include remote branches |
| `git branch -d BRANCH` | Delete; refuses if not merged |
| `git branch -D BRANCH` | **Destructive.** Delete even if not merged |

`git checkout BRANCH` and `git checkout -b BRANCH` are the older forms and still work.

"Detached HEAD" means you are on a commit, not a branch. To keep work done there: `git switch -c BRANCH`.

## Merge or rebase

| | Merge | Rebase |
| --- | --- | --- |
| History | Kept as it happened | Rewritten as a straight line |
| Commits | Unchanged, plus a merge commit if both sides moved | New commits with new hashes |
| Conflicts | Resolved once | Possibly once per commit |
| Use for | Shared branches | Your own branch |

**Golden rule:** never rebase commits other people already have.

| Command | Use |
| --- | --- |
| `git merge BRANCH` | Merge into the current branch |
| `git merge --no-ff BRANCH` | Always create a merge commit, so one revert undoes the feature |
| `git merge --ff-only BRANCH` | Refuse unless it is a fast-forward |
| `git rebase main` | Replay your commits on top of `main` |

## Resolve conflicts

```bash
git status                           # lists conflicted files
# edit each file: keep the right code, delete the <<<<<<< ======= >>>>>>> lines
git diff --check                     # reports leftover markers
git add FILE
git commit                           # for a merge
git rebase --continue                # for a rebase
```

| Command | Use |
| --- | --- |
| `git merge --abort` | Back to before the merge |
| `git rebase --abort` | Back to before the rebase |
| `git rebase --skip` | Drops that commit; read it first |
| `git checkout --ours FILE` | Take one whole side of a conflicted file |
| `git checkout --theirs FILE` | Take the other side |

In a merge, `--ours` is your branch. In a rebase it is reversed: `--ours` is the branch you are rebasing onto.

## Squash commits

```bash
git rebase -i HEAD~3                 # keep "pick" on the first, "squash" on the rest
git push --force-with-lease          # only if your branch was already pushed
```

Or use **Squash and merge** on the pull request. Then delete the branch and start a new one for further work.

## Cherry-pick

| Command | Use |
| --- | --- |
| `git cherry-pick SHA` | Copy one commit onto this branch |
| `git cherry-pick -x SHA` | Same, and record the original hash |
| `git cherry-pick A^..B` | Copy a range, including A |
| `git cherry-pick --abort` | Cancel on conflict |

## Runbook: branch far behind main

```bash
git fetch origin
git rev-list --count HEAD..origin/main      # how far behind
git merge origin/main                       # many commits or shared branch: conflicts once
# or, if the branch is small and only yours:
git rebase origin/main
```

Run the full tests before pushing.

## Runbook: conflict in a lock file

Never edit a lock file by hand. Fix the manifest, then regenerate:

```bash
# 1. resolve package.json by hand, then:
git checkout --theirs package-lock.json
npm install
git add package.json package-lock.json
git commit
```
