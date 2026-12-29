# Gradle

[Back to Build tools](README.md)

Always run `./gradlew`, not `gradle`. The wrapper downloads the version the project was tested with.

## Daily commands

| Command | Use |
|---|---|
| `./gradlew build` | Compile, test and package |
| `./gradlew assemble` | Package without tests |
| `./gradlew test` | Run tests |
| `./gradlew test --tests 'com.acme.OrderTest'` | Run one test class |
| `./gradlew check` | All tests and checks |
| `./gradlew clean` | Delete `build/` |
| `./gradlew tasks` | List tasks |
| `./gradlew build -x test` | Leave one task out |
| `./gradlew :service-a:build` | Build one module |
| `./gradlew dependencies --configuration runtimeClasspath` | Show what goes to production |
| `./gradlew dependencyInsight --dependency log4j-core --configuration runtimeClasspath` | Show why this version was chosen |
| `./gradlew build --scan` | Timing report. **Uploads build details to a Gradle server** |
| `./gradlew build --profile` | Timing report in `build/reports/`, stays local |
| `./gradlew --stop` | Stop background daemons |

Output goes to `build/libs/`. Test reports go to `build/reports/tests/`.

## In CI

```bash
./gradlew --no-daemon --build-cache build
```

| Setting in `gradle.properties` | Effect |
|---|---|
| `org.gradle.caching=true` | Reuse task output when inputs have not changed |
| `org.gradle.parallel=true` | Build independent modules at the same time |
| `org.gradle.configuration-cache=true` | Skip the configuration phase. Check your plugins support it |
| `org.gradle.jvmargs=-Xmx2g` | More memory for the build |

Cache `~/.gradle/caches` and `~/.gradle/wrapper` between CI runs.

## Dependency configurations

| Configuration | Maven scope | Use for |
|---|---|---|
| `implementation` | `compile` | Normal dependency, hidden from users of your library |
| `api` | `compile` | Library types that appear in your public methods |
| `compileOnly` | `provided` | The server supplies it |
| `runtimeOnly` | `runtime` | JDBC driver |
| `testImplementation` | `test` | JUnit |

## Conflicts

Gradle picks the **highest** version. Maven picks the nearest. The same dependencies can give different results in each tool.

```groovy
dependencies {
    constraints {
        implementation('org.apache.logging.log4j:log4j-core:FIXED_VERSION') {
            because 'security fix'
        }
    }
}
```

A constraint covers transitive uses too.

## Lock versions

```groovy
dependencyLocking { lockAllConfigurations() }
```

```bash
./gradlew dependencies --write-locks                          # create or refresh gradle.lockfile
./gradlew build --update-locks org.apache.logging.log4j:*     # refresh one group only
```

## Protect the supply chain

```bash
./gradlew --write-verification-metadata sha256 help     # record a checksum for every dependency
./gradlew wrapper --gradle-version X.Y.Z --gradle-distribution-sha256-sum SHA256
```

- Commit `gradle/verification-metadata.xml`. The build then fails if a downloaded file changes.
- `gradle-wrapper.jar` is a program that runs on every machine. Review any pull request that changes it. The `gradle/actions/wrapper-validation` action checks it is genuine.

## Problem to fix

| Message | Fix |
|---|---|
| `Unsupported class file major version` | Gradle is too old for this JDK. Upgrade the wrapper or change `JAVA_HOME` |
| `Could not resolve all files for configuration` | Registry URL or credentials |
| `Gradle build daemon disappeared unexpectedly` | Out of memory. Raise `org.gradle.jvmargs` or the container limit |
| `./gradlew: Permission denied` | `git update-index --chmod=+x gradlew` |
| Stale results | `./gradlew build --rerun-tasks` once, then find the task with undeclared inputs |
