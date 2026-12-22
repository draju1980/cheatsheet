# History and debugging

[Back to Git](README.md)

## Read history

| Command | Use |
| --- | --- |
| `git log --oneline` | One line per commit |
| `git log --oneline --graph --all` | All branches and merges |
| `git show SHA` | Full message and diff of one commit |
| `git log --oneline -- FILE` | History of one file |
| `git log --follow -- FILE` | Same, through renames |
| `git log -p -- FILE` | With the changes |
| `git log --since="2 days ago"` | By time |
| `git log -S "TEXT" --oneline` | Commits that added or removed a piece of text |

## Who changed this line

| Command | Use |
| --- | --- |
| `git blame FILE` | Last commit, author and date per line |
| `git blame -L 40,45 FILE` | Only these lines |
| `git show SHA` | Then read why |

Blame shows only the **last** change to each line.

## Find the commit that broke it

Bisect halves the range each time, so 200 commits take about 8 tests.

```bash
git bisect start
git bisect bad                       # the current commit is broken
git bisect good v1.0                 # this one worked
# test, then answer "git bisect good" or "git bisect bad" until it names the commit
git bisect reset                     # always finish with this
```

Automate it with a script that exits 0 for good and 1 for bad:

```bash
git bisect start HEAD v1.0
git bisect run ./test.sh
git bisect reset
```

## Look inside a commit

| Command | Use |
| --- | --- |
| `git cat-file -p HEAD` | Tree, parent, author, message |
| `git cat-file -p HEAD^{tree}` | Files in that snapshot |
| `cat .git/HEAD` | Which branch you are on |

Each commit is a full snapshot, named by a hash of its content and its parent. Amend and rebase therefore create new commits; they never edit old ones.

## Runbook: restore a file deleted weeks ago

```bash
git log --diff-filter=D --oneline -- PATH        # the commit that deleted it
git restore --source=SHA^ -- PATH                # ^ = its parent, where the file still exists
git add PATH
git commit -m "Restore PATH"
```
