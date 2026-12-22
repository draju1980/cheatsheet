# Setup

[Back to Git](README.md)

## Config

Local (one repo) overrides global (you), which overrides system (the machine).

| Command | Use |
| --- | --- |
| `git --version` | Installed version |
| `git config --global user.name "NAME"` | Your name for all repos |
| `git config --global user.email "EMAIL"` | Your email for all repos |
| `git config user.email "WORK_EMAIL"` | Override for this repo only |
| `git config --list --show-origin` | Every setting and the file it comes from |
| `git config --global pull.rebase true` | Rebase on every pull |
| `git config --global push.autoSetupRemote true` | Set upstream on first push (Git 2.37+) |

## Connect to GitHub

SSH uses a key pair. HTTPS uses a personal access token; account passwords are not accepted.

```bash
ssh-keygen -t ed25519 -C "EMAIL"
cat ~/.ssh/id_ed25519.pub            # add this public key in GitHub settings
ssh -T git@github.com                # test it
```

Never share or commit the private key. Give tokens the fewest permissions and an expiry date.

## Start or join a project

| Command | Use |
| --- | --- |
| `git init` | New, empty repo in this folder |
| `git clone URL` | Full copy, with `origin` already set |
| `git remote add origin URL` | Connect a repo made with `git init` |
| `git push -u origin main` | First push |

## .gitignore

```text
node_modules/
dist/
*.log
.env
```

`.gitignore` only affects untracked files. To stop tracking a file but keep it on disk:

```bash
echo ".env" >> .gitignore
git rm --cached .env                 # add -r for a folder
git add .gitignore
git commit -m "Stop tracking .env"
```

Without `--cached`, `git rm` also deletes the file from disk. Teammates who pull this commit lose their copy of the file, so warn them first.

The file stays in old commits. If it held a secret, [rotate the secret](security.md#runbook-secret-committed-and-pushed).

## Line endings

Symptoms: every line shows as changed, or a script fails on Linux with `\r: command not found`. Fix it in the repo, not on each laptop:

```text
# .gitattributes
* text=auto
*.sh text eol=lf
*.bat text eol=crlf
```

```bash
git ls-files --eol deploy.sh         # check current endings
git add .gitattributes
git add --renormalize .
git commit -m "Normalize line endings"
rm deploy.sh && git restore deploy.sh   # after committing: refresh your local copy
```

## Signed commits

Author name and email are plain text that anyone can set. A signature proves who committed.

```bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
```

Add the same public key to GitHub again as a **signing** key. An authentication key alone does not give the Verified badge.
