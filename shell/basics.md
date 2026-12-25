# Basics

[Back to Shell scripting](README.md)

## Run a script

| Command | Runs in | Needs `chmod +x` | Uses the shebang |
| --- | --- | --- | --- |
| `./script.sh` | A new process | Yes | Yes |
| `bash script.sh` | A new process | No | No |
| `source script.sh` | Your current shell | No | No |

Run scripts that do work. Use `source` only for files that set variables or define functions. An `exit` in a sourced file closes your terminal.

## Shebang

The first line picks the interpreter:

```bash
#!/usr/bin/env bash
```

- It must be line 1, with nothing before it.
- On Ubuntu, `sh` is `dash`, not Bash. Do not run Bash scripts with `sh`.
- Windows line endings break it. Fix them with `sed -i 's/\r$//' FILE`.

| Command | Use |
| --- | --- |
| `echo "$SHELL"` | Your login shell |
| `cat /etc/shells` | Installed shells |
| `ls -l /bin/sh` | What `sh` really is |
| `bash --version` | Bash version |

## Variables

```bash
name="web-1"                 # no spaces around =
export DB_HOST=db.internal   # visible to child programs
LOG_LEVEL=debug ./app.sh     # for this one command only
readonly REGION=eu-west-1    # cannot be changed
unset name
```

| Command | Use |
| --- | --- |
| `env` | List exported variables |
| `printenv DB_HOST` | Print one exported variable |

A child process gets a copy. It cannot change the parent's variables.

## Quoting

| Form | Result |
| --- | --- |
| `'$name'` | Literal text; nothing is expanded |
| `"$name"` | Expanded, kept as one argument |
| `$name` | Expanded, then split on spaces; avoid |
| `$(command)` | Output of a command |

```bash
today=$(date +%F)
tar czf "backup-${today}.tar.gz" "$dir"
rm -rf -- "${build_dir:?not set}"/*      # stops if build_dir is empty
```

## Special variables

| Variable | Meaning |
| --- | --- |
| `$0` | Script name |
| `$1`, `$2` | Arguments |
| `$#` | Number of arguments |
| `"$@"` | All arguments, each kept separate; use this one |
| `"$*"` | All arguments joined into one string |
| `$?` | Exit code of the last command |
| `$$` | PID of this script |
| `$!` | PID of the last background job |

## Arguments and defaults

```bash
env="${1:-dev}"                          # default if missing or empty
tag="${2:?usage: deploy.sh ENV TAG}"     # stop with a message if missing

read -r -p "Continue? [y/N] " answer     # ask a person
read -r -s -p "Password: " password      # hide the input
```

Never use `read` in cron or CI: nobody is there to answer. For flags such as `-e prod`, see [getopts](control-flow.md#flags-with-getopts).

## Exit codes

| Code | Meaning |
| --- | --- |
| 0 | Success |
| 1 to 255 | Failure |
| 126 | Found but not executable |
| 127 | Command not found |
| 130 | Stopped with Ctrl+C |
| 137 | Killed with SIGKILL, often out of memory |

```bash
if ! ./run-tests.sh; then
  echo "tests failed" >&2
  exit 1
fi
```

CI tools and cron wrappers look only at the exit code. A script ends with the code of its last command, so a final `echo` can hide a failure.
