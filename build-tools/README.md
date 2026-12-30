# Build tools

[Back to all topics](../README.md)

A build tool resolves dependencies, compiles, tests and packages. The result is an **artifact**: one file that is built once and deployed everywhere.

## Files

| File | Covers |
|---|---|
| [maven.md](maven.md) | Java: lifecycle, scopes, dependency conflicts, `settings.xml`, wrapper |
| [gradle.md](gradle.md) | Java and Kotlin: tasks, configurations, caches, locking |
| [go.md](go.md) | Go: modules, static builds, private modules, `govulncheck` |
| [rust.md](rust.md) | Rust: Cargo, toolchain, `cargo audit`, `cargo deny` |
| [dotnet.md](dotnet.md) | .NET: restore, build, test, publish, NuGet |
| [python.md](python.md) | Python: venv, pinned and hashed requirements, Poetry, uv, wheels |

JavaScript and TypeScript:

| File | Is | Covers |
|---|---|---|
| [npm.md](npm.md) | Package manager | `npm ci`, lock files, scoped packages, install scripts |
| [yarn.md](yarn.md) | Package manager | Yarn 1 and 4, safe settings, workspaces |
| [pnpm.md](pnpm.md) | Package manager | Strict and fast, blocked scripts, release age, workspaces |
| [bun.md](bun.md) | Runtime, package manager, bundler | Install, build, single file programs |
| [typescript.md](typescript.md) | Compiler | `tsc`, `tsconfig.json`, type checks in CI |
| [vite.md](vite.md) | Bundler | Front ends, environment variables, what becomes public |

## Same job, different tool

| Job | Maven | Gradle | npm | Python | .NET |
|---|---|---|---|---|---|
| Manifest | `pom.xml` | `build.gradle` | `package.json` | `pyproject.toml`, `requirements.in` | `*.csproj` |
| Lock file | none, pin versions | `gradle.lockfile` (opt in) | `package-lock.json` | `requirements.txt`, `poetry.lock`, `uv.lock` | `packages.lock.json` (opt in) |
| Install exactly | `mvn -B verify` | `./gradlew build` | `npm ci` | `pip install --require-hashes -r requirements.txt` | `dotnet restore --locked-mode` |
| Test | `mvn test` | `./gradlew test` | `npm test` | `pytest` | `dotnet test` |
| Package | `mvn package` | `./gradlew assemble` | `npm run build` | `python -m build` | `dotnet publish -c Release` |
| Dependency tree | `mvn dependency:tree` | `./gradlew dependencies` | `npm ls --all` | `pipdeptree` | `dotnet list package --include-transitive` |
| Why is X here | `mvn dependency:tree -Dincludes=GROUP` | `./gradlew dependencyInsight --dependency X` | `npm explain X` | `pipdeptree -r -p X` | `dotnet nuget why PROJECT X` |
| Output | `target/` | `build/libs/` | `dist/` or `build/` | `dist/` | `bin/Release/`, publish folder |

| Job | Go | Rust | Yarn 4 | pnpm | Bun |
|---|---|---|---|---|---|
| Manifest | `go.mod` | `Cargo.toml` | `package.json` | `package.json` | `package.json` |
| Lock file | `go.sum` | `Cargo.lock` | `yarn.lock` | `pnpm-lock.yaml` | `bun.lock` |
| Install exactly | `go mod download` | `cargo build --locked` | `yarn install --immutable` | `pnpm install --frozen-lockfile` | `bun ci` |
| Test | `go test ./...` | `cargo test --locked` | `yarn test` | `pnpm test` | `bun test` |
| Package | `go build` | `cargo build --locked --release` | `yarn run build` | `pnpm run build` | `bun run build` |
| Dependency tree | `go mod graph` | `cargo tree` | `yarn why NAME -R` | `pnpm list --depth 9` | `bun pm ls --all` |
| Why is X here | `go mod why -m X` | `cargo tree -i X` | `yarn why X -R` | `pnpm why X` | `bun why X` |
| Known holes | `govulncheck ./...` | `cargo audit` | `yarn npm audit -AR` | `pnpm audit` | `bun audit` |
| Output | one binary | `target/release/` | `dist/` | `dist/` | `dist/` |

## Words to know

| Word | Meaning |
|---|---|
| Direct dependency | You listed it |
| Transitive dependency | One of your dependencies needs it. Most vulnerable packages arrive this way |
| Manifest | What you asked for, often a range |
| Lock file | What was really installed: exact versions and hashes for the whole tree |
| Runtime dependency | Needed in production |
| Dev dependency | Needed only to build or test. Must not reach the production image |

Version numbers are `MAJOR.MINOR.PATCH`:

| Written as | Accepts |
|---|---|
| `1.4.2` | only 1.4.2 (npm). In Maven it is a preference that another dependency can override |
| `~1.4.2` | patches: `>=1.4.2 <1.5.0` |
| `^1.4.2` | minor and patch: `>=1.4.2 <2.0.0` |
| `^0.4.2` | below 1.0 the caret is stricter: `>=0.4.2 <0.5.0` |

## Problem to first check

| Problem | First check |
|---|---|
| Works on my machine, fails in CI | [Runbook](#runbook-works-locally-fails-in-ci) |
| Built yesterday, fails today, no code change | [Runbook](#runbook-build-broke-with-no-code-change) |
| Two versions of the same library | [Maven](maven.md#runbook-dependency-conflict), [npm](npm.md#runbook-dependency-conflict) |
| Critical CVE in a transitive dependency | [devsecops/vulnerabilities.md](../devsecops/vulnerabilities.md#runbook-critical-cve-lands) |
| Build is slow | [cicd/troubleshooting.md](../cicd/troubleshooting.md#runbook-slow-pipeline) |
| 401 or 403 from the package registry | [cicd/nexus.md](../cicd/nexus.md#what-the-error-code-means) |

## Runbook: works locally, fails in CI

CI starts clean. Your laptop does not. The difference is the bug.

1. Read the **first** error in the CI log, not the last one.
2. Compare tool versions: `java -version`, `node -v`, `python --version`, `dotnet --version`.
3. Reproduce CI on your machine: fresh clone, no cache, same image.

```bash
workdir=$(mktemp -d)
git clone --depth 1 REPO_URL "$workdir/app"
docker run --rm -it -v "$workdir/app:/app" -w /app node:24 bash   # use the same image as CI
```

| Cause | Sign | Fix |
|---|---|---|
| File never committed | "not found" only in CI | `git status --ignored` |
| Different tool version | syntax or API errors | Pin it: `.nvmrc`, `mvnw`, `global.json`, `requires-python` |
| Lock file not committed or not used | versions differ | Commit it, use the exact install command |
| Letter case in file names | import fails on Linux only | macOS and Windows ignore case, Linux does not |
| Missing variable or credential | 401, null, empty string | Compare the CI secrets with your shell |
| Test order, clock, time zone | fails some of the time | Fix the test. Do not hide it with a retry |

## Runbook: build broke with no code change

Something you do not pin has moved.

| What moved | Check | Fix |
|---|---|---|
| A dependency range | Compare the dependency tree of both builds | Commit the lock file, use exact installs |
| The base image tag | Compare the digest in both logs | Pin the image by digest |
| The CI runner image | Runner image version, in the "Set up job" log | Use `ubuntu-24.04`, not `ubuntu-latest` |
| A CI action or plugin | It was used by tag | Pin it by commit SHA |
| A package was removed | 404 from the registry | Proxy packages through your own registry, which keeps a copy |
| A certificate or token expired | 401 or TLS error | Renew it, add an expiry alert |

## Rules

- Build once. Promote the same artifact, never rebuild for production.
- Commit the lock file. Never commit `node_modules/`, `target/`, `.venv/` or `bin/`.
- Use the wrapper or a version file so everyone runs the same tool version.
- Pull packages through your own registry, not straight from the internet.
- A dependency update is a code change: pull request, tests, review.
