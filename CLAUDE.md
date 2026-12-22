# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a **CloudFormation template repository** with one stack template that creates an API Gateway **deployment** and **stage**. It runs in one of two modes, chosen by the `CiSuffix` parameter:

- **Normal mode** (`CiSuffix` empty): deploys and stages an **existing** REST API, identified by `RestApiId`.
- **CI mode** (`CiSuffix` set): creates its own REST API, a GET MOCK method, a deployment, and a stage, so a pipeline can test the template end to end.

**Key characteristics:**

- A standalone stack template (not nested; no `TemplateURL`)
- Stages enable X-Ray tracing and are tagged with `ProjectName` and `Environment`
- Deployments cannot be tagged (`AWS::ApiGateway::Deployment` has no `Tags` property)
- Architecture-relevant resources document their purpose in `Metadata.com.aws.cloudformation.Context`
- Conventional commit messages; releases are driven from `main` by the CI workflow
- AWS OIDC authentication for CI/CD deployments

## Project Structure

```text
cloudformation/
├── template.yaml                 # The stack template: API Gateway deployment and stage
├── parameters.json               # Parameter values used by the CI pipeline
└── stack-config.json             # Stack name, template file, and parameter file for CI

.github/workflows/
├── ci.yaml                       # Loads stack config and calls the reusable CI build workflow
├── setup-environments.yaml       # Sets up AWS environments (manual)
├── notify.yaml                   # Slack notification on new PRs and issues
├── claude.yaml                   # Claude Code triggered from issue and PR comments
├── claude-code-review.yaml       # Claude Code review on pull requests
└── create-branch.yaml            # Auto-create feature branches from issues

.claude/                          # Claude Code workspace settings and skills
.devcontainer/devcontainer.json   # Dev container setup
.env/environments.yaml            # Maps environments (ci, devl) to the AWS-CFN-TEMPLATES target and lists regions (us-east-1)
CHANGELOG.md                      # Generated changelog
README.md                         # Template documentation and usage examples
```

## Development Commands

### Lint the template

```bash
cfn-lint cloudformation/template.yaml
```

### Validate the template with AWS

```bash
aws cloudformation validate-template \
  --template-body file://cloudformation/template.yaml \
  --region us-east-1
```

### Deploy manually

```bash
# Normal mode: stage an existing REST API
aws cloudformation deploy \
  --template-file cloudformation/template.yaml \
  --stack-name cfn-nested-api-stage-devl \
  --parameter-overrides RestApiId=<api-id> ProjectName=cfn-nested Environment=devl StageName=prod \
  --region us-east-1

# CI mode: create and stage a test REST API
aws cloudformation deploy \
  --template-file cloudformation/template.yaml \
  --stack-name cfn-nested-api-stage-ci \
  --parameter-overrides CiSuffix=<suffix> ProjectName=cfn-nested Environment=devl StageName=ci \
  --region us-east-1
```

## Template Reference

### Parameters

| Parameter | Default | Purpose |
| ----------- | --------- | --------- |
| `ProjectName` | `cfn-nested` | Used in stage tags. Lowercase letters, numbers, hyphens; max 20 characters. |
| `Environment` | `devl` | Used in stage tags |
| `CiSuffix` | `""` | When non-empty, runs CI mode. Drives the `IsCiBuild` condition. |
| `RestApiId` | `""` | Existing REST API ID. Required in normal mode; ignored in CI mode. |
| `StageName` | `prod` | Stage name. Letters, numbers, hyphens, underscores; max 128 characters. |
| `StageDescription` | `""` | Optional stage description; max 256 characters. |
| `MethodsDependencyVersion` | `v1` | Change when API methods change to force a new deployment |

CloudFormation cannot make `RestApiId` required only in normal mode. A normal-mode deploy without it fails at the API call, not at validation.

### Conditions

- `IsCiBuild`: `CiSuffix` is not empty
- `IsNotCiBuild`: the negation of `IsCiBuild`

### Resources

**CI path (`IsCiBuild`):**

- `CiRestApi` (`AWS::ApiGateway::RestApi`): regional REST API
- `CiRestApiMethod` (`AWS::ApiGateway::Method`): GET on the root resource, MOCK integration returning 200
- `CiRestApiDeployment` (`AWS::ApiGateway::Deployment`): `DependsOn: CiRestApiMethod`
- `CiRestApiStage` (`AWS::ApiGateway::Stage`): X-Ray tracing and tags

**Normal path (`IsNotCiBuild`):**

- `RestApiDeployment` (`AWS::ApiGateway::Deployment`): deployment of `RestApiId`
- `RestApiStage` (`AWS::ApiGateway::Stage`): X-Ray tracing and tags

### Outputs

- `RestApiId`: the API deployed to (the CI-created API in CI mode)
- `DeploymentId`: the deployment
- `StageName`: the stage name
- `InvokeUrl`: `https://<api-id>.execute-api.<region>.amazonaws.com/<stage>`

Each output uses `!If [IsCiBuild, ...]` to pick the CI or normal resource.

## Key Constraints

- **API Gateway rejects deployments of APIs with no methods.** In CI mode, `CiRestApiDeployment` must `DependsOn` `CiRestApiMethod`. Do not remove it.
- **Normal mode requires an existing API with at least one method.** Otherwise the deployment fails.
- **`DependsOn` cannot point at a conditional resource that isn't created.** cfn-lint reports this as E3005. Each path therefore has its own deployment and stage, under the same condition as their dependencies.
- **`MethodsDependencyVersion` only changes the deployment description.** It forces a new deployment when methods change; it does not order resources.

## Metadata Requirements

Resources of architecture relevance need `Metadata.com.aws.cloudformation.Context`. Each entry has:

- `why`: the resource's purpose or design rationale
- `must` (optional list): constraints whose violation breaks the system

Every RestApi, Method, Deployment, and Stage resource has this block. `cfn-lint` reports resources that are missing it.

## Parameter Interface

The `AWS::CloudFormation::Interface` section groups parameters for the console:

- **Common Configuration:** `ProjectName`, `Environment`
- **CI Configuration:** `CiSuffix`
- **REST API Configuration:** `RestApiId`
- **Stage Configuration:** `StageName`, `StageDescription`, `MethodsDependencyVersion`

Every parameter needs an entry in `ParameterGroups` and `ParameterLabels`.

## CI Pipeline

### `.github/workflows/ci.yaml`

**Triggered on:** `workflow_dispatch`. The push and pull request triggers are commented out.

**Process:**

1. `load-config` reads `cloudformation/stack-config.json` and writes the stack name, template file, and parameter file to the job summary.
2. `ci-build` calls the reusable workflow `subhamay-bhattacharyya-gha/cfn-ci-build-reusable-wf` with environment `ci`, the stack name, the template file, and the parameter file.
3. On `main` only: `generate-changelog` runs git-cliff and commits `CHANGELOG.md`, and `create-release` creates a release.

**Known gaps:**

- The workflow references `cliff.toml`, which is not in the repository. The changelog job will fail until it is added.
- `stack-config.json` has a placeholder stack name (`github-repo-template-stack`).
- `parameters.json` has `ProjectName`, `Environment`, and `CiSuffix`, but not `RestApiId`. A normal-mode deploy through it fails.

### Environment Setup

- GitHub environment `ci` provides the AWS settings. It needs OIDC trust configured.
- Uses AWS OIDC for keyless authentication via the reusable workflow.

## Editing the Template

1. Edit `cloudformation/template.yaml`.
2. Keep both paths in sync when a resource or parameter changes. Check each `Condition:` and each `!If`.
3. Add or update `Metadata.com.aws.cloudformation.Context` on any RestApi, Method, Deployment, or Stage.
4. Add new parameters to `ParameterGroups` and `ParameterLabels`.
5. Run `cfn-lint cloudformation/template.yaml`, then `aws cloudformation validate-template`.
6. Update `cloudformation/parameters.json` if a parameter is added or renamed.
7. Update `README.md` to match.
8. Commit with a conventional commit message, for example `feat: add StageDescription parameter`.

## Commit Conventions

Use conventional commit messages:

- `feat: ...`: new behavior, minor version bump on release
- `fix: ...`: bug fix, patch version bump on release
- `chore: ...`: maintenance, no release
- `docs: ...`: documentation only, no release

Releases happen on merge to `main`.

## Current Branch

Main branch is the release branch. Feature work branches from `main` and merges back via PR. Branch naming follows `{type}/CFN-{issue-number}-{slug}` (for example, `feature/CFN-42-add-encryption`).
