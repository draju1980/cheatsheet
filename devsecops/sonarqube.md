# SonarQube

[Back to DevSecOps](README.md)

Reads source code. Reports bugs, security problems, coverage and duplication, then says pass or fail through a **quality gate**. It does not test the running app, and it is not an image scanner.

## Words

| Word | Meaning |
|---|---|
| Bug | Code that will probably do the wrong thing |
| Vulnerability | Code that can be attacked |
| Security hotspot | Sensitive code. A **person** must review it and decide |
| Code smell | Works, but is hard to maintain |
| Quality **profile** | Which rules run, for each language |
| Quality **gate** | Which numbers must be met to pass |
| New code | Changed since the last version, or in this branch |

## How an analysis works

```text
scanner (in CI)  ->  uploads a report  ->  Compute Engine  ->  database  ->  webhook to CI
                                          (background task)    + search
```

The scanner finishes **before** the result is ready. The pipeline must wait for the background task, or the gate stops nothing.

## A sensible gate

Put conditions on **new code** only. Old problems do not block today's work, and the code gets better with each change.

| Condition on new code | Value |
|---|---|
| Issues | 0 |
| Security hotspots reviewed | 100% |
| Coverage | at least 80% |
| Duplicated lines | at most 3% |

These are the values in the built-in "Sonar way" gate.

## sonar-project.properties

```properties
sonar.projectKey=shop-api
sonar.sources=src
sonar.tests=tests
sonar.exclusions=**/generated/**,**/vendor/**
sonar.coverage.exclusions=**/config/**,**/*Dto.java
sonar.cpd.exclusions=**/migrations/**
sonar.qualitygate.wait=true
sonar.qualitygate.timeout=300
```

| Setting | Leaves files out of |
|---|---|
| `sonar.exclusions` | Everything |
| `sonar.coverage.exclusions` | Coverage only |
| `sonar.cpd.exclusions` | Duplicate detection only |

`// NOSONAR` hides **all** issues on a line. Prefer to mark the issue "Accepted" or "False positive" in SonarQube, with a comment. That leaves a record.

## Run it

```bash
mvn -B verify sonar:sonar -Dsonar.qualitygate.wait=true      # Maven, after the tests
./gradlew build sonar                                        # Gradle, with the org.sonarqube plugin
sonar-scanner                                                # anything else

# .NET
dotnet sonarscanner begin /k:"shop-api" /d:sonar.token="$SONAR_TOKEN"
dotnet build
dotnet sonarscanner end /d:sonar.token="$SONAR_TOKEN"
```

All of them read `SONAR_HOST_URL` and `SONAR_TOKEN` from the environment. Use a project analysis token, not your own user token.

## GitHub Actions

```yaml
- uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
  with:
    fetch-depth: 0
    persist-credentials: false
- run: npm ci && npm test -- --coverage
- uses: SonarSource/sonarqube-scan-action@df8fcbf68e4d0aa897a60b23717c13dec6bfe079 # v9.0.0
  env:
    SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
    SONAR_HOST_URL: ${{ vars.SONAR_HOST_URL }}
  with:
    args: -Dsonar.qualitygate.wait=true
```

`fetch-depth: 0` gets the full history. Without it SonarQube cannot tell new code from old.

## Jenkins

```groovy
stage('SonarQube') {
  steps {
    withSonarQubeEnv('sonarqube') {
      sh './mvnw -B -ntp verify sonar:sonar'
    }
  }
}
stage('Quality gate') {
  steps {
    timeout(time: 10, unit: 'MINUTES') {
      waitForQualityGate abortPipeline: true
    }
  }
}
```

`waitForQualityGate` needs a webhook. In SonarQube, go to Administration, Configuration, Webhooks, and add `https://JENKINS_URL/sonarqube-webhook/`. The slash at the end is required. Set a webhook secret too.

## Runbook: coverage shows 0%

SonarQube does not run tests. It only reads a report file.

1. Does the report exist when the scan starts? `ls -l target/site/jacoco/jacoco.xml`
2. Do the tests run **before** the scan, in the same job or with the file passed on?
3. Is the path right?

   | Language | Property | Usual file |
   |---|---|---|
   | Java | `sonar.coverage.jacoco.xmlReportPaths` | `target/site/jacoco/jacoco.xml` |
   | JavaScript, TypeScript | `sonar.javascript.lcov.reportPaths` | `coverage/lcov.info` |
   | Python | `sonar.python.coverage.reportPaths` | `coverage.xml` |
   | .NET | `sonar.cs.opencover.reportsPaths` | `**/coverage.opencover.xml` |
   | Go | `sonar.go.coverage.reportPaths` | `coverage.out` |

4. Do the paths **inside** the report match the repository? Tests that run in a container under `/app` write `/app/src/...`, and SonarQube cannot match them. For Python set `relative_files = true` in the coverage config.
5. Read the scanner log. It warns about reports it could not use.

## Runbook: quality gate never returns

1. In the project, open Background Tasks. Is the task pending, failed or done?
2. **Pending:** the server is busy, or another big analysis is running. Check CPU and memory.
3. **Failed:** open the error. Then read `logs/ce.log` on the server.
4. **Done, but Jenkins still waits:** the webhook did not arrive. Administration, Webhooks shows the last delivery and its response.

   | Response | Cause |
   |---|---|
   | None, timeout | SonarQube cannot reach Jenkins: firewall, DNS, wrong URL |
   | 404 | Slash at the end is missing, or the plugin is not installed |
   | 403 | Webhook secret differs, or a proxy blocks it |

5. Always wrap the wait in a `timeout`, so a lost webhook does not hold an agent for hours.

## Runbook: gate fails on an urgent release

1. Read which condition failed. A new vulnerability is not the same as 78% coverage.
2. A security issue: fix it. It is usually a few lines.
3. Not a security issue, and production is down: use the exception process. A named person approves it, a ticket records it with an end date, and the approval is in the pipeline log.
4. Never lower the gate or remove the step "for now". It stays that way.

## Editions

| Need | Community Build (free) | Developer Edition and higher |
|---|---|---|
| Main branch | yes | yes |
| Other branches, pull request comments | **no** | yes |
| Finding tainted input across files | no | yes |

With the free edition, use Semgrep for security checks on pull requests.

## Run the server

```bash
sudo sysctl -w vm.max_map_count=524288       # needed by the search engine
sudo sysctl -w fs.file-max=131072
printf 'vm.max_map_count=524288\nfs.file-max=131072\n' | sudo tee /etc/sysctl.d/99-sonarqube.conf
```

- Use an external PostgreSQL. The built-in H2 database is for trying it out only and cannot be upgraded.
- Back up the **database**. The search index is rebuilt from it.
- Change the `admin` password at once, and keep "Force user authentication" on.
- Do not expose it to the internet. It holds your source code.
- Upgrade often: back up, read the upgrade notes, start the new version, open `/setup`.

| Problem | Fix |
|---|---|
| Container stops, log says `max virtual memory areas vm.max_map_count` | Set the `sysctl` above on the **host** |
| `Not authorized` in the scanner | Token expired, or lacks "Execute Analysis" on the project |
| `Shallow clone detected` | `fetch-depth: 0` |
| Scan is slow | Exclude generated code, `node_modules`, build output |
