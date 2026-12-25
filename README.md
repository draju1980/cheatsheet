# Cheatsheet

Commands for day-to-day work and production incidents, grouped by topic.

## Topics

| Topic | What it covers |
| --- | --- |
| [Linux](linux/README.md) | CPU, memory, disk, network, SSH, permissions, packages, services |
| [Git](git/README.md) | Setup, branches, remotes, history, undo and recovery, releases, workflow, security |
| [Shell scripting](shell/README.md) | Bash basics, text processing, safe scripts, automation, ready-to-use scripts |
| [Networking](networking/README.md) | DNS, HTTP, TLS, load balancing, AWS, Docker, Kubernetes, troubleshooting |

## Conventions

- UPPERCASE words such as `PID`, `FILE`, `BRANCH` and `SHA` are placeholders.
- **Destructive** marks a command that erases or deletes data. Read it twice before running it.
- Try a command on a non-production server first.

## Add a topic

1. Create a folder named after the topic, in lowercase, for example `terraform/` or `ansible/`.
2. Add one `.md` file per area, and a `README.md` that links to them.
3. Add a row to the Topics table above.
