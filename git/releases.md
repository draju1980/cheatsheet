# Releases, hotfixes and rollback

[Back to Git](README.md)

## Tags

| Command | Use |
| --- | --- |
| `git tag -a v1.4.0 -m "Release 1.4.0"` | Annotated tag; use this for releases |
| `git tag v0.9` | Lightweight tag: a name only |
| `git tag -l "v1.*"` | List tags |
| `git show v1.4.0` | Tag details and commit |
| `git push origin v1.4.0` | Push one tag; `git push` alone does not send tags |
| `git push --tags` | Push all tags |

Never move a tag once it is shared.

## Version numbers

`MAJOR.MINOR.PATCH`, for example `2.4.1`:

| Part | Goes up for |
| --- | --- |
| MAJOR | Breaking changes |
| MINOR | New features that break nothing |
| PATCH | Bug fixes |

## Release branch

Only fixes go in. Bring every fix back to `main`.

```bash
git switch -c release/2.4 main
git tag -a v2.4.0 -m "Release 2.4.0"
git push -u origin release/2.4
git push origin v2.4.0
```

## Runbook: production hotfix

Branch from the tag running in production, not from `main`.

```bash
git switch -c hotfix/payment v1.4.0
# smallest possible fix, then:
git commit -am "fix: payment timeout"
git push -u origin hotfix/payment
# pull request, review and CI, then on the approved commit:
git tag -a v1.4.1 -m "Hotfix 1.4.1"
git push origin v1.4.1
```

Then take the fix back to `main`, or the bug returns in the next release:

```bash
git switch -c hotfix/payment-main origin/main
git cherry-pick -x FIX_SHA
git push -u origin hotfix/payment-main     # open a pull request into main
```

## Runbook: backport a fix to an older release

```bash
git fetch origin
git log --oneline origin/main              # find the fix
git switch -c backport/login-fix origin/release/1.x
git cherry-pick -x FIX_SHA
git push -u origin backport/login-fix      # open a pull request into release/1.x
```

Test it, merge, then tag a patch release. Never merge `main` into the release branch: it brings every unreleased feature.

## Runbook: bad commit in production

1. Restore service first: redeploy the previous image or release.
2. Check whether a database change also needs handling.
3. Revert on `main` through a pull request, so the bug does not ship again:

```bash
git switch -c revert/bad-change origin/main
git revert SHA                             # merge commit: git revert -m 1 SHA
git push -u origin revert/bad-change
```

Find the root cause after service is stable. Do not reset and force push `main`.

## Runbook: two releases conflict before go-live

Get both teams and the release owner together. Agree the order, or ship only one. Then integrate in one place:

```bash
git switch -c release-candidate origin/main
git merge origin/team-a/payments
git merge origin/team-b/checkout           # resolve conflicts with both teams
```

Run the full tests on staging, put risky parts behind a feature flag, and have a rollback plan ready.
