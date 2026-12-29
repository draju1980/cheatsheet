# Maven

[Back to Build tools](README.md)

## Lifecycle

Running a phase also runs every phase before it.

| Command | Does |
|---|---|
| `mvn validate` | Checks the project is correct |
| `mvn compile` | Compiles the main code |
| `mvn test` | Runs unit tests |
| `mvn package` | Builds the jar or war into `target/` |
| `mvn verify` | Runs integration tests and checks |
| `mvn install` | Copies the artifact to `~/.m2`, for other projects on this machine |
| `mvn deploy` | Uploads the artifact to the remote registry (Nexus) |
| `mvn clean` | Deletes `target/` |

```bash
./mvnw -B -ntp clean verify       # the normal CI build. -B: no prompts, -ntp: no download noise
./mvnw -B -ntp deploy -DskipTests # publish, when tests already passed in an earlier stage
```

CI builds need `verify`, not `install`. Nothing on a clean runner reads `~/.m2` afterwards.

## Daily commands

| Command | Use |
|---|---|
| `mvn dependency:tree` | Show the full dependency tree |
| `mvn dependency:tree -Dincludes=GROUP:ARTIFACT` | Show who brings in one library |
| `mvn dependency:analyze` | Find unused and undeclared dependencies |
| `mvn versions:display-dependency-updates` | List newer versions |
| `mvn versions:set -DnewVersion=1.5.0 -DgenerateBackupPoms=false` | Set the project version |
| `mvn help:effective-pom` | Show the final POM after parents and profiles |
| `mvn help:effective-settings` | Show the final settings, with passwords hidden |
| `mvn test -Dtest=OrderServiceTest` | Run one test class |
| `mvn -pl service-a -am verify` | Build one module and the modules it needs |
| `mvn -T 1C verify` | Build modules in parallel, one thread per CPU core |
| `mvn -o verify` | Work offline, from `~/.m2` only |
| `mvn -X verify` | Debug output |

| Flag | Compiles tests | Runs tests |
|---|---|---|
| `-DskipTests` | yes | no |
| `-Dmaven.test.skip=true` | no | no |

## Scopes

| Scope | Compile | Test | In the package | Example |
|---|---|---|---|---|
| `compile` (default) | yes | yes | yes | Spring |
| `provided` | yes | yes | no, the server has it | Servlet API |
| `runtime` | no | yes | yes | JDBC driver |
| `test` | no | yes | no | JUnit |

`ClassNotFoundException` in production for something that compiled well usually means it was `provided`.

## Package types

| Type | Is |
|---|---|
| `jar` | A library, or a runnable application |
| `war` | A web application for an external server such as Tomcat |
| `ear` | Several modules for a full Java EE server |
| Thin jar | Your classes only. Needs its libraries on the classpath |
| Fat jar | Everything in one file: `java -jar app.jar`. Usual for Spring Boot |

A fat jar changes completely on every commit, so its Docker layer never caches. Spring Boot can split it into layers:

```bash
java -Djarmode=tools -jar app.jar extract --layers --destination extracted
```

## Use Nexus: settings.xml

Goes in `~/.m2/settings.xml`, or is passed with `mvn -s ci-settings.xml`. Passwords come from the environment, never from the file.

```xml
<settings>
  <mirrors>
    <mirror>
      <id>nexus</id>
      <mirrorOf>*</mirrorOf>
      <url>https://nexus.example.com/repository/maven-public/</url>
    </mirror>
  </mirrors>
  <servers>
    <server>
      <id>nexus</id>
      <username>${env.NEXUS_USER}</username>
      <password>${env.NEXUS_PASSWORD}</password>
    </server>
    <server>
      <id>nexus-releases</id>
      <username>${env.NEXUS_USER}</username>
      <password>${env.NEXUS_PASSWORD}</password>
    </server>
    <server>
      <id>nexus-snapshots</id>
      <username>${env.NEXUS_USER}</username>
      <password>${env.NEXUS_PASSWORD}</password>
    </server>
  </servers>
</settings>
```

In `pom.xml`, for `mvn deploy`:

```xml
<distributionManagement>
  <repository>
    <id>nexus-releases</id>
    <url>https://nexus.example.com/repository/maven-releases/</url>
  </repository>
  <snapshotRepository>
    <id>nexus-snapshots</id>
    <url>https://nexus.example.com/repository/maven-snapshots/</url>
  </snapshotRepository>
</distributionManagement>
```

The `<id>` in both files must match exactly. If it does not, Maven sends no credentials and you get a **401**.

## Runbook: dependency conflict

Signs: `NoSuchMethodError`, `NoClassDefFoundError` or `ClassNotFoundException` at runtime.

Maven keeps one version of each library: the one **nearest** to your project in the tree. On a tie, the first one declared wins. The newest does not win.

1. See which version won, and which were dropped:

   ```bash
   mvn dependency:tree -Dverbose -Dincludes=com.fasterxml.jackson.core
   ```

2. Pin the right version once, in `dependencyManagement`. This also covers transitive uses:

   ```xml
   <dependencyManagement>
     <dependencies>
       <dependency>
         <groupId>org.apache.logging.log4j</groupId>
         <artifactId>log4j-core</artifactId>
         <version>FIXED_VERSION</version>
       </dependency>
     </dependencies>
   </dependencyManagement>
   ```

3. Or remove the unwanted copy with an exclusion:

   ```xml
   <exclusions>
     <exclusion>
       <groupId>commons-logging</groupId>
       <artifactId>commons-logging</artifactId>
     </exclusion>
   </exclusions>
   ```

4. Stop it from coming back: `maven-enforcer-plugin` with the `dependencyConvergence` rule fails the build on a conflict.

If the project inherits from Spring Boot, set the version property instead, for example `<log4j2.version>`. The parent already manages it.

## Wrapper

```bash
mvn wrapper:wrapper -Dmaven=3.9.11          # create it once, then commit mvnw and .mvn/
git update-index --chmod=+x mvnw            # fixes "Permission denied" in CI
./mvnw -v
```

## Problem to fix

| Message | Cause | Fix |
|---|---|---|
| `Could not resolve dependencies` | Registry down, wrong mirror, wrong version | Open the URL from the log yourself |
| `status code: 401` | No credentials sent, or wrong ones | Server `<id>` must match, check the variables are set |
| `status code: 403` | The account lacks permission | Grant the role in Nexus |
| `status code: 400` on deploy | That release version already exists | Raise the version. Releases never change |
| `invalid LOC header`, `error in opening zip file` | Half-downloaded jar | Delete that one library folder in `~/.m2/repository`, build again |
| `was not found ... cached in the local repository` | An old failure is remembered | Add `-U` |
| `release version 21 not supported` | JDK is older than the target | Fix `JAVA_HOME` |
| `./mvnw: Permission denied` | Not executable in Git | `git update-index --chmod=+x mvnw` |
| `java.lang.OutOfMemoryError` | Heap too small | `export MAVEN_OPTS="-Xmx2g"`. For tests, set `argLine` in Surefire |
