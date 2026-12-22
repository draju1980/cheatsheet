# Large repos, submodules and subtrees

[Back to Git](README.md)

## Find what is big

```bash
git count-objects -vH                # size-pack is the total
# ten largest files in history (bytes, path):
git rev-list --objects --all |
  git cat-file --batch-check='%(objecttype) %(objectsize) %(rest)' |
  awk '$1 == "blob"' | cut -d' ' -f2- | sort -rn | head
```

## Clone less

| Command | Use |
| --- | --- |
| `git clone --depth 1 URL` | Latest commit only; good for CI |
| `git clone --filter=blob:none URL` | Full history, file contents on demand |
| `git clone --filter=blob:none --sparse URL` | Start with top-level files only |
| `git sparse-checkout set DIR` | Then check out the folders you need |
| `git fetch --unshallow` | Turn a shallow clone into a full one |

## Git LFS

```bash
git lfs install
git lfs track "*.mp4"
git add .gitattributes
git commit -m "Track mp4 files with LFS"
```

LFS affects new commits only. Shrinking old history needs a [history rewrite](security.md#runbook-remove-a-file-from-all-history). Keep build output in an artifact registry, not in Git.

## Submodules

A submodule is a pointer to one exact commit of another repo.

| Command | Use |
| --- | --- |
| `git submodule add URL DIR` | Add one |
| `git clone --recurse-submodules URL` | Clone with submodules |
| `git submodule update --init --recursive` | Fix empty submodule folders |
| `git submodule update --remote DIR` | Move to the latest commit |

After an update, commit the new pointer in the parent repo: `git add DIR`, then `git commit`.

## Subtrees

A subtree copies the other repo's files into a folder, so a plain clone just works.

| Command | Use |
| --- | --- |
| `git subtree add --prefix=DIR URL main --squash` | Add |
| `git subtree pull --prefix=DIR URL main --squash` | Update |

A versioned package is often simpler than either.

## Monorepo or many repos

| | Monorepo | One repo per service |
| --- | --- | --- |
| Change across services | One pull request | Several |
| Releases | Shared tooling and versions | Independent |
| Needs | CI that builds only what changed, code owners | Versioned shared libraries |
