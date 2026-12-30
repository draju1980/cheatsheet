# Azure Pipelines

[Back to Azure](README.md)

| Part | Is |
|---|---|
| Stage | Build, deploy to QA, deploy to production |
| Job | Runs on one agent |
| Step | Script or task |
| Agent | Microsoft-hosted (new each time) or your own |
| Service connection | The login to Azure, a registry or a cluster |
| Environment | A target with approvals and history |
| Variable group | Shared values, can come from Key Vault |
| Template | Reusable YAML |

## azure-pipelines.yml

```yaml
trigger:
  branches:
    include: [main]

variables:
  image: acrshop.azurecr.io/shop-api
  tag: $(Build.SourceVersion)

pool:
  vmImage: ubuntu-24.04

stages:
  - stage: Build
    jobs:
      - job: build
        timeoutInMinutes: 30
        steps:
          - checkout: self
            fetchDepth: 0
            persistCredentials: false
          - script: docker run --rm -v "$PWD:/repo" ghcr.io/gitleaks/gitleaks:v8.30.1 git --redact /repo
            displayName: Secrets
          - script: docker build -t "$(image):$(tag)" .
            displayName: Build
          - script: |
              docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:0.77.0 \
                image --severity CRITICAL,HIGH --ignore-unfixed --exit-code 1 "$(image):$(tag)"
            displayName: Scan before the push
          - task: AzureCLI@2
            displayName: Push
            condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
            inputs:
              azureSubscription: sc-shop-acr
              scriptType: bash
              scriptLocation: inlineScript
              inlineScript: |
                az acr login -n acrshop
                docker push "$(image):$(tag)"

  - stage: Production
    dependsOn: Build
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
    jobs:
      - deployment: deploy
        environment: production
        strategy:
          runOnce:
            deploy:
              steps:
                - task: AzureCLI@2
                  inputs:
                    azureSubscription: sc-shop-prod
                    scriptType: bash
                    scriptLocation: inlineScript
                    inlineScript: |
                      az aks get-credentials -g rg-shop -n aks-shop
                      kubelogin convert-kubeconfig -l azurecli
                      kubectl -n shop set image deploy/shop-api "api=$(image):$(tag)"
                      kubectl -n shop rollout status deploy/shop-api --timeout=5m
```

The Trivy container gets the Docker socket here. That is acceptable on a hosted agent, which is thrown away after the job. Do not do it on your own agents.

## Make it safe

| Do | How |
|---|---|
| No secrets in service connections | Workload identity federation |
| A connection is for one pipeline | Switch off "Grant access to all pipelines" |
| A person approves production | Environment, Approvals and checks |
| Checks on the **service connection** too | Otherwise a changed YAML can go around the environment |
| Only from `main` | Branch control check |
| Pull requests from forks | No secrets, and a person starts the run |
| Settings that need review | `main` protected, `azure-pipelines.yml` has a required reviewer |
| Your own agents | One job, then delete: scale set agents or Managed DevOps Pools |
| `System.AccessToken` | "Limit job authorization scope" on |

## Good to know

| Syntax | Evaluated |
|---|---|
| `$(name)` | Just before a step runs. Text is **put into the script**, so never use it with input from outside |
| `${{ variables.name }}` | When the pipeline is built |
| `$[variables.name]` | At run time, in conditions |

Safe way for text from outside:

```yaml
- script: echo "$TITLE"
  env:
    TITLE: $(System.PullRequest.SourceBranch)
```

Secret variables are not in the environment by themselves. You must pass them with `env:`.

| Command | Use |
|---|---|
| `az pipelines run --name shop --branch main` | Start |
| `az pipelines runs list --top 10 -o table` | Last runs |
| `az pipelines variable-group list -o table` | Groups |

## Problem to fix

| Problem | Fix |
|---|---|
| `There was a resource authorization issue` | Permit the pipeline to use the connection or environment, once |
| `AADSTS70021`, `No matching federated identity record` | Issuer or subject differs. Copy them from the service connection |
| `No hosted parallelism has been purchased` | Ask for the free grant, or buy |
| Variable is empty in the script | Secrets need `env:`. Another stage needs `dependsOn` and outputs |
| Stage is skipped | A `condition` without `succeeded()` replaces the default one |
