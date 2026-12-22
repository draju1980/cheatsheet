# Daily work

[Back to Git](README.md)

## The flow

| Area | How a change gets there |
| --- | --- |
| Working directory | You edit a file |
| Staging area | `git add` |
| Local repository | `git commit` |
| Remote | `git push` |

## Stage and commit

| Command | Use |
| --- | --- |
| `git status` | What is modified, staged and untracked |
| `git add FILE` | Stage one file |
| `git add -p` | Stage part of a file, piece by piece |
| `git commit -m "MESSAGE"` | Commit what is staged |
| `git commit -am "MESSAGE"` | Stage and commit tracked files; skips new files |
| `git restore --staged FILE` | Unstage, keep the change |

Avoid `git add .` without checking `git status`: it also picks up secrets and junk.

## See what changed

| Command | Use |
| --- | --- |
| `git diff` | Changes not staged yet |
| `git diff --staged` | Exactly what the next commit will contain |
| `git diff main...BRANCH` | What a branch adds since it left `main` |

`git diff` shows nothing after `git add`. The change is staged, not lost.

## Stash

| Command | Use |
| --- | --- |
| `git stash push -m "MESSAGE"` | Put tracked changes aside, with a name |
| `git stash push -u -m "MESSAGE"` | Include new, untracked files |
| `git stash list` | Show stashes |
| `git stash show -p stash@{0}` | See what is in one |
| `git stash pop` | Restore and remove it; kept if there is a conflict |
| `git stash apply` | Restore and keep it |
| `git stash drop stash@{0}` | **Destructive.** Delete one |
| `git stash clear` | **Destructive.** Delete all |

## A normal day

```bash
git switch main
git pull
git switch -c feature/TICKET-short-name
# edit, then:
git add -p
git diff --staged
git commit -m "fix: handle login timeout"
git push -u origin feature/TICKET-short-name
# open a pull request
```
