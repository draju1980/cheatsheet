# Remotes

[Back to Git](README.md)

## Fetch, pull and push

`origin/main` is your local copy of where the remote was at the last fetch.

| Command | Use |
| --- | --- |
| `git remote -v` | Show remotes |
| `git fetch` | Download; does not touch your branch or files |
| `git log main..origin/main --oneline` | Review what is new after a fetch |
| `git pull` | Fetch, then merge |
| `git pull --rebase` | Fetch, then put your local commits on top |
| `git push` | Send your commits |
| `git fetch --prune` | Also remove stale `origin/BRANCH` entries |
| `git push origin --delete BRANCH` | **Destructive.** Delete a branch on the remote |

## Tracking branches

| Command | Use |
| --- | --- |
| `git push -u origin BRANCH` | Push and set the upstream, once per branch |
| `git branch --set-upstream-to=origin/BRANCH` | Set it on an existing branch |
| `git branch -vv` | Show each branch's upstream |

This fixes "The current branch has no upstream branch".

## Force push

| Command | Use |
| --- | --- |
| `git push --force-with-lease` | Overwrites only if the remote has not moved since your last fetch |
| `git push --force` | **Destructive.** Overwrites whatever is there, including teammates' commits |

- Force push only your own branch, after a rebase, squash or amend.
- Do not run `git fetch` just before `--force-with-lease` without reading what came in. It removes the protection.

## Forks

`origin` is your fork, `upstream` is the original.

```bash
git remote add upstream URL
git fetch upstream
git switch main
git merge upstream/main
git push origin main
```

Work on a branch, push it to `origin`, and open the pull request against `upstream`.

## Runbook: push rejected

"Non-fast-forward" means someone pushed first. Do not force push.

```bash
git pull --rebase
# resolve conflicts if any, run the tests, then:
git push
```

## Runbook: force push wiped main

The commits usually still exist in a teammate's clone. Tell everyone **not to fetch or pull** until this is done.

```bash
# on a clone that had the good commits:
git reflog show origin/main                # find the hash before the force push
git log --oneline GOOD_SHA                 # confirm the commits are there
git branch rescue GOOD_SHA                 # keep them safe
git fetch origin
git log --oneline GOOD_SHA..origin/main    # anything new on main to keep?
git push --force-with-lease origin GOOD_SHA:main
```

This needs force pushes to be allowed on `main` for a moment. GitHub's repository activity view also lists the old hash. Afterwards, block force pushes in [branch protection](workflow.md#protect-main).
