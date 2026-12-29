# Pipeline troubleshooting

[Back to CI/CD](README.md)

## Runbook: pipeline fails

1. **Find the first error.** Later errors are often a result of it.

   ```bash
   gh run view RUN_ID --log-failed | grep -m5 -niE 'error|fatal|denied|not found'
   ```

2. **What changed** since the last green run? Code, workflow file, base image, action version, secret, runner.

   ```bash
   gh run list --workflow release.yml --branch main --limit 20
   git log --oneline LAST_GREEN_SHA..FAILED_SHA
   ```

3. **Run it again once.** Green now? It is not fixed. It is a [flaky test](#runbook-flaky-test) or the environment.
4. **Sort it:**

   | Kind | Signs | Who |
   |---|---|---|
   | Code | The same test fails each time, also on your machine | The author |
   | Environment | Timeout, 401, 429, disk full, "no space left" | Platform team |
   | Dependency | It broke without a commit | [Build broke with no code change](../build-tools/README.md#runbook-build-broke-with-no-code-change) |
   | Security gate | Scan step, exit code 1 | [Triage](../devsecops/vulnerabilities.md#runbook-scan-blocks-an-urgent-release) |

5. **`main` is red?** Revert first, then look for the cause. Everybody is waiting.

## Get more detail

| Tool | How |
|---|---|
| GitHub Actions | `gh run rerun RUN_ID --failed --debug`, or the secret `ACTIONS_STEP_DEBUG=true` |
| Jenkins | Replay the build with extra `sh` lines, `timestamps()` |
| Shell | `set -x`, but **not** in a step that has secrets |
| Maven, Gradle, npm | `-X`, `--info`, `--loglevel verbose` |
| Docker build | `--progress=plain --no-cache` |

Print the environment, without the secrets:

```bash
uname -a; nproc; free -h; df -h .
node -v; java -version; docker version --format '{{.Server.Version}}'
git log -1 --oneline
```

Run the same thing in the same image on your machine:

```bash
docker run --rm -it -v "$PWD:/w" -w /w IMAGE_USED_IN_CI bash
```

## Message to fix

| Message | Usual cause |
|---|---|
| Exit code 1 | The command failed. Read above it |
| Exit code 127 | Tool not installed on the runner |
| Exit code 137 | Out of memory |
| Exit code 143 | Cancelled or timed out |
| `No space left on device` | `docker system prune -af` at the start, or a larger runner |
| `Permission denied` on a script | `git update-index --chmod=+x script.sh` |
| `bad interpreter: ^M` | Windows line endings. See [git/setup.md](../git/setup.md) |
| `429 Too Many Requests` | Registry limit. Log in or use a proxy |
| `x509: certificate signed by unknown authority` | Company CA missing in the image |
| `Could not resolve host` | DNS or proxy on the runner |
| `denied` on a push | Not logged in, no rights, or an immutable tag that exists |
| Hangs, no output | A command waits for input. Add `-B`, `-y`, `--yes`, and a `timeout` |

## Runbook: flaky test

A test that passes on the second try hides real bugs, and people stop trusting red.

1. Prove it. Run it many times:

   ```bash
   for i in $(seq 1 50); do npm test -- -t 'checkout' >/dev/null 2>&1 || echo "failed run $i"; done
   mvn test -Dtest=CheckoutTest -Dsurefire.rerunFailingTestsCount=0
   ```

2. Find the cause:

   | Cause | Fix |
   |---|---|
   | `sleep 2` and hope | Wait for the condition, with a time limit |
   | Order of tests, shared data | Each test makes and removes its own data |
   | Time, time zone, end of month | Set a fixed clock in the test |
   | Real external service | Use a fake, or a container |
   | Fixed port | Ask for a free port |
   | Slower CI machine | Longer limit, fewer parallel tests |

3. Cannot fix it today? Move it to a separate, non-blocking job, with a ticket and an owner. Do not add `retry: 3` for the whole suite.

## Runbook: slow pipeline

Measure first. Usually one or two steps take most of the time.

```bash
gh run view RUN_ID --json jobs \
  --jq '.jobs[] | .name as $j | .steps[] | select(.completedAt != null)
        | [((.completedAt|fromdate) - (.startedAt|fromdate)), $j, .name] | @tsv' | sort -rn | head
```

| Finding | Fix | Typical gain |
|---|---|---|
| Downloads dependencies every time | Cache by the hash of the lock file | large |
| Docker builds from zero | [Order of layers](../docker/dockerfile.md#layer-cache), registry cache | large |
| Jobs wait for each other for no reason | Remove `needs` | large |
| One long test suite | Split it over several machines (`matrix`, sharding) | large |
| Everything builds on every change | `paths` filters, build only what changed | large, in a monorepo |
| Old runs keep going | `concurrency` with `cancel-in-progress` | shorter queue |
| Waiting for a runner | More runners, or start fewer jobs | shorter queue |
| Full scans on each pull request | Baseline scans there, full scans at night | medium |
| Full Git history | `fetch-depth: 1`, except for Gitleaks and SonarQube | small |

By tool:

| Tool | Setting |
|---|---|
| Maven | `-T 1C`, `-pl MODULE -am`, Surefire `forkCount=1C` |
| Gradle | `--build-cache --parallel` |
| npm | `npm ci --prefer-offline --no-audit` |
| pytest | `pytest -n auto` with pytest-xdist |

Do not get faster by removing the tests or the scans. Move the slow ones, or run them side by side.

## After it is fixed

- Would a check on the pull request have caught it? Add it.
- Did it take long to find? Make the log clearer.
- Was a person the only one who knew? Write it down here.
