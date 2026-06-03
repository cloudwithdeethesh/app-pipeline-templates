# app-pipeline-templates

Reusable Azure DevOps CI/CD templates for application repositories.

## Layout

```
stages/         # Stage-level wrappers (cross-cutting concerns: SBOM, DAST)
jobs/           # Job templates that compose steps end-to-end
steps/          # Atomic step templates (one tool action each)
  build/        # dotnet, maven
  quality/      # sonarqube
  security/     # trivy, semgrep, syft (sbom), zap (dast)
  docker/       # acr-build (server-side image build)
  deploy/       # function app, aks
  gates/        # manual approval, slack notification
examples/       # End-to-end consumer pipelines
```

## Job templates

| Template | Purpose |
| --- | --- |
| `jobs/dotnet-functionapp-ci.yml` | restore → build → test → publish → zip artifact |
| `jobs/dotnet-functionapp-cd.yml` | download artifact → zip-deploy to Linux Function App |
| `jobs/java-maven-aks-ci.yml` | mvn build → test → package → `az acr build` (image push) |
| `jobs/java-maven-aks-cd.yml` | kubectl apply manifests to AKS namespace |

## Stage wrapper

| Template | Purpose |
| --- | --- |
| `stages/app-global.yml` | Emits consumer stages, then optionally appends SBOM + DAST stages |

## Step templates

### Build

| Template | Purpose |
| --- | --- |
| `steps/build/dotnet-restore.yml` | `dotnet restore` |
| `steps/build/dotnet-build.yml` | `dotnet build` |
| `steps/build/dotnet-test.yml` | `dotnet test` with code coverage |
| `steps/build/dotnet-publish.yml` | `dotnet publish` + zip for Function App deployment |
| `steps/build/maven-build.yml` | install JDK, `mvn compile` |
| `steps/build/maven-test.yml` | `mvn test` + publish JUnit |
| `steps/build/maven-package.yml` | `mvn package` |

### Quality

| Template | Purpose |
| --- | --- |
| `steps/quality/sonarqube-prepare.yml` | `SonarQubePrepare@7` |
| `steps/quality/sonarqube-analyze.yml` | `SonarQubeAnalyze@7` |
| `steps/quality/sonarqube-publish.yml` | `SonarQubePublish@7` (quality gate) |

### Security

| Template | Purpose |
| --- | --- |
| `steps/security/trivy-fs-scan.yml` | Trivy filesystem scan |
| `steps/security/trivy-image-scan.yml` | Trivy container image scan |
| `steps/security/semgrep-sast.yml` | Semgrep SAST |
| `steps/security/generate-sbom.yml` | Syft SPDX SBOM + publish artifact |
| `steps/security/dast-zap.yml` | OWASP ZAP baseline / full scan |

### Docker

| Template | Purpose |
| --- | --- |
| `steps/docker/acr-build.yml` | `az acr build` (server-side build + push to ACR) |

### Deploy

| Template | Purpose |
| --- | --- |
| `steps/deploy/functionapp-zip-deploy.yml` | `AzureFunctionApp@2` zip deploy (Linux) |
| `steps/deploy/functionapp-container-deploy.yml` | `AzureFunctionAppContainer@1` container deploy |
| `steps/deploy/aks-kubectl-apply.yml` | `KubernetesManifest@1` apply (with optional imagePullSecret) |

### Gates

| Template | Purpose |
| --- | --- |
| `steps/gates/manual-approval.yml` | `ManualValidation@1` |
| `steps/gates/slack-notification.yml` | POST a payload to a Slack webhook |

## Conventions

- ADO native `parameters:` only (no Handlebars).
- Service connections, app names, registry names, namespaces — always parameters; no literals in templates.
- `pool` is an `object` parameter, default `{ vmImage: ubuntu-latest }`.
- CI and CD are separate jobs. CI publishes a deployable artifact (zip or image); CD consumes it.
- File names: `kebab-case.yml`. Parameter names: `camelCase`.
- Required parameters have no default; optional ones get sensible defaults.
- Multi-environment promotion = re-run the same CD job per environment with different parameters; **do not rebuild**.

## Consumer usage

See `examples/dotnet-functionapp-consumer-pipeline.yml` and `examples/java-maven-aks-consumer-pipeline.yml`.

```yaml
resources:
  repositories:
    - repository: appTemplates
      type: git
      name: Org/app-pipeline-templates
      ref: refs/tags/v0.1.0

extends:
  template: stages/app-global.yml@appTemplates
  parameters:
    runSbom: true
    stages:
      - stage: CI
        jobs:
          - template: jobs/java-maven-aks-ci.yml@appTemplates
            parameters: { ... }
      - stage: CD_Dev
        dependsOn: CI
        jobs:
          - template: jobs/java-maven-aks-cd.yml@appTemplates
            parameters: { environment: dev-aks, ... }
```
