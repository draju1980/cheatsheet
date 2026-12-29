# Jenkins

[Back to CI/CD](README.md)

## Parts

| Part | Is |
|---|---|
| Controller | The web server and scheduler. **Never run builds on it** |
| Agent | The machine that runs the build |
| Executor | One build slot on an agent |
| Jenkinsfile | The pipeline, stored in Git |
| Multibranch pipeline | Finds branches and pull requests by itself |
| Shared library | Groovy code used by many pipelines |

## Jenkinsfile

```groovy
pipeline {
  agent { label 'docker' }

  options {
    timeout(time: 45, unit: 'MINUTES')
    disableConcurrentBuilds()
    buildDiscarder(logRotator(numToKeepStr: '30'))
    timestamps()
  }

  environment {
    IMAGE = 'registry.example.com/shop-api'
    TAG   = "${env.GIT_COMMIT.take(12)}"
  }

  stages {
    stage('Checks') {
      parallel {
        stage('Secrets')      { steps { sh 'gitleaks git --redact .' } }
        stage('IaC')          { steps { sh 'checkov -d . --compact --quiet' } }
        stage('Libraries')    { steps { sh 'trivy fs --severity CRITICAL,HIGH --ignore-unfixed --exit-code 1 .' } }
      }
    }

    stage('Test') {
      steps { sh './mvnw -B -ntp clean verify' }
      post  { always { junit '**/target/surefire-reports/*.xml' } }
    }

    stage('Build and scan image') {
      steps {
        sh 'docker build -t "$IMAGE:$TAG" .'
        sh 'trivy image --severity CRITICAL,HIGH --ignore-unfixed --exit-code 1 "$IMAGE:$TAG"'
      }
    }

    stage('Push') {
      when { branch 'main' }
      steps {
        withCredentials([usernamePassword(credentialsId: 'registry',
                         usernameVariable: 'REG_USER', passwordVariable: 'REG_PASS')]) {
          sh '''
            printf '%s' "$REG_PASS" | docker login registry.example.com -u "$REG_USER" --password-stdin
            docker push "$IMAGE:$TAG"
          '''
        }
      }
    }

    stage('Deploy QA') {
      when { branch 'main' }
      steps { sh './deploy.sh qa "$IMAGE:$TAG"' }
    }

    stage('Deploy production') {
      when { branch 'main'; beforeInput true }
      input { message 'Deploy to production?'; submitter 'release-managers' }
      steps { sh './deploy.sh production "$IMAGE:$TAG"' }
    }
  }

  post {
    failure { echo "Failed: ${env.BUILD_URL}" }
    cleanup { sh 'docker logout registry.example.com || true'; deleteDir() }
  }
}
```

Do not add `abortPrevious: true` here. It would stop a production deploy halfway when a new commit arrives.

An `input` step holds the agent while it waits. For long waits, set `agent none` at the top and give each stage its own agent. The [SonarQube stages](../devsecops/sonarqube.md#jenkins) go after the tests.

## Credentials

```groovy
sh 'curl -H "Authorization: Bearer $TOKEN" https://api.example.com'     // right: the shell reads it
sh "curl -H 'Authorization: Bearer ${TOKEN}' https://api.example.com"   // wrong: Groovy puts it in the command
```

With **double** quotes the secret lands in the process list, and special characters in it can run as commands.

| Rule | Why |
|---|---|
| `withCredentials` around the smallest block | Other steps cannot read it |
| Store them in a folder, not globally | Other teams cannot use them |
| No cloud keys at all: use an IAM role on the agent | Nothing to leak |
| No `set -x` or `env` near secrets | Masking only hides the exact text |

## Agents

```groovy
agent {
  kubernetes {
    yaml '''
      apiVersion: v1
      kind: Pod
      spec:
        containers:
          - name: maven
            image: maven:3.9-eclipse-temurin-21
            command: [sleep]
            args: [infinity]
            resources:
              requests: {cpu: "1", memory: 2Gi}
              limits: {memory: 4Gi}
    '''
    defaultContainer 'maven'
  }
}
```

A new pod for each build gives a clean start and no leftovers. Do not mount the Docker socket into it. Build images with [BuildKit rootless or Buildah](../docker/dockerfile.md#build-inside-ci).

## Shared library

```groovy
// vars/securityScan.groovy in the library repository
def call(Map args) {
  sh "trivy image --severity ${args.get('severity', 'CRITICAL,HIGH')} --ignore-unfixed --exit-code 1 ${args.image}"
}
```

```groovy
@Library('acme-pipeline@v2.3.0') _     // a fixed version, not main
securityScan(image: "registry.example.com/shop-api:${env.TAG}")
```

Change the scan once and every pipeline gets it.

## Secure the server

Jenkins holds the keys to everything, and its plugins often have security holes.

| Do | How |
|---|---|
| No builds on the controller | Set its executors to 0 |
| Update core and plugins | Every month, and at once for a security advisory |
| Few plugins | Remove what you do not use |
| Not on the internet | VPN or single sign-on in front |
| Roles, not "logged-in users can do anything" | Matrix or role-based authorization |
| Configuration in Git | Configuration as Code plugin (JCasC) |
| Forks build only after a trusted person agrees | Setting in the multibranch job |

## Operate

```bash
sudo systemctl status jenkins
sudo journalctl -u jenkins -n 100
df -h /var/lib/jenkins

# Check a Jenkinsfile without running it
curl -sS -X POST -u "$JENKINS_USER:$JENKINS_TOKEN" -F "jenkinsfile=<Jenkinsfile" \
  https://jenkins.example.com/pipeline-model-converter/validate
```

Back up `$JENKINS_HOME`, above all `secrets/`, `credentials.xml`, `jobs/` and `config.xml`. Without `secrets/` nobody can decrypt the credentials. Treat that backup as a secret.

## Problem to fix

| Problem | Fix |
|---|---|
| `Waiting for next available executor` | Agents offline or busy, or no agent has that label |
| `No such DSL method` | The plugin is missing, or a typo |
| `Scripts not permitted to use method` | Put the code in a trusted shared library. Do not approve every request |
| Agent disconnects | Memory, network, or the Java version differs from the controller |
| Disk full | Set `buildDiscarder`, clean workspaces |
| `waitForQualityGate` hangs | [Webhook](../devsecops/sonarqube.md#runbook-quality-gate-never-returns) |
| Everything is slow | Too many plugins, old builds, or heap too small |

## Jenkins or GitHub Actions

| | Jenkins | GitHub Actions |
|---|---|---|
| You run | Server, agents, plugins, backups | Nothing, with hosted runners |
| Strong at | Special setups, private networks, any Git server | Code already on GitHub |
| Cloud login | Role on the agent, or a plugin | OIDC built in |
| Main risk | Old plugins, one powerful server | Third-party actions |
