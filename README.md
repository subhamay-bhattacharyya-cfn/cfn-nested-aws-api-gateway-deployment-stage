# CloudFormation Nested Stack Template : API Gateway Rest API Stage

<!-- Row 1: Status - Most Important -->
[![Release](https://img.shields.io/github/v/release/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-deployment-stage?label=Release)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-deployment-stage/releases)&nbsp;[![Release Workflow](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-deployment-stage/actions/workflows/ci.yaml/badge.svg)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-deployment-stage/actions/workflows/ci.yaml)&nbsp;[![Issues](https://img.shields.io/github/issues/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-deployment-stage)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-deployment-stage/issues)&nbsp;[![Last Commit](https://img.shields.io/github/last-commit/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-deployment-stage)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-deployment-stage/commits)

<!-- Row 2: Code Quality -->
[![Top Language](https://img.shields.io/badge/Languages-YAML-blue)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-deployment-stage)&nbsp;[![Commits](https://img.shields.io/github/commit-activity/t/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-deployment-stage)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-deployment-stage/commits)

<!-- Row 3: Tech Stack -->
[![CloudFormation](https://img.shields.io/badge/CloudFormation-IaC-orange?logo=amazonaws&logoColor=white)](https://aws.amazon.com/cloudformation/)&nbsp;[![Built with Claude Code](https://img.shields.io/badge/Built_with-Claude_Code-D97757?logo=anthropic&logoColor=white)](https://claude.ai/)

<!-- Row 4: Repository Info -->
[![Files](https://img.shields.io/github/directory-file-count/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-deployment-stage)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-deployment-stage)&nbsp;[![Repo Size](https://img.shields.io/github/repo-size/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-deployment-stage)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-deployment-stage)&nbsp;[![Release Date](https://img.shields.io/github/release-date/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-deployment-stage)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-deployment-stage/releases)

<!-- Row 5: Custom Metrics -->
[![Custom Endpoint](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/bsubhamay/6e4823e289fc49b1d933821f0ebad621/raw/cfn-nested-aws-api-gateway-deployment-stage.json)](https://gist.github.com/subhamay-bhattacharyya/6e4823e289fc49b1d933821f0ebad621)

---

This repository contains a CloudFormation template that creates an API Gateway **deployment** and **stage**. It runs in one of two modes, chosen by the `CiSuffix` parameter:

- **Normal mode** (`CiSuffix` empty): deploys and stages an **existing** REST API, identified by `RestApiId`.
- **CI mode** (`CiSuffix` set): creates its own REST API, a MOCK GET method, a deployment, and a stage, so a pipeline can test the template end to end.

## Overview

The template is a standalone stack, not a nested template. Deploy it with `aws cloudformation deploy` (or your pipeline), and it outputs the stage's invoke URL.

## Template File

- **`cloudformation/template.yaml`**: the deployment and stage template.

### Parameter Files

- **`cloudformation/parameters.json`**: parameter values used by the pipeline (see [Parameters](#parameters)).
- **`cloudformation/stack-config.json`**: stack name, template file, and parameter file used by the CI workflow.

## Resources

| Resource | Created when | Purpose |
| ---------- | -------------- | --------- |
| `CiRestApi` (`AWS::ApiGateway::RestApi`) | CI mode | REST API for CI tests |
| `CiRestApiMethod` (`AWS::ApiGateway::Method`) | CI mode | GET method on the root resource with a MOCK integration that returns 200 |
| `CiRestApiDeployment` (`AWS::ApiGateway::Deployment`) | CI mode | Deployment of the CI API; depends on `CiRestApiMethod` |
| `CiRestApiStage` (`AWS::ApiGateway::Stage`) | CI mode | Stage on the CI API, with X-Ray tracing and tags |
| `RestApiDeployment` (`AWS::ApiGateway::Deployment`) | Normal mode | Deployment of the existing API `RestApiId` |
| `RestApiStage` (`AWS::ApiGateway::Stage`) | Normal mode | Stage on the existing API, with X-Ray tracing and tags |

Both stages enable X-Ray tracing and are tagged with `ProjectName` and `Environment`. Deployments cannot be tagged (`AWS::ApiGateway::Deployment` has no `Tags` property).

## Parameters

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `ProjectName` | String | `cfn-nested` | Project name, used in stage tags. Lowercase letters, numbers, and hyphens; up to 20 characters. |
| `Environment` | String | `devl` | Deployment environment, used in stage tags |
| `CiSuffix` | String | `""` | When set, runs in CI mode and creates the REST API. Leave empty for normal mode. |
| `RestApiId` | String | `""` | ID of the existing REST API. **Required in normal mode**; ignored in CI mode. |
| `StageName` | String | `prod` | Stage name. Letters, numbers, hyphens, and underscores; up to 128 characters. |
| `StageDescription` | String | `""` | Optional stage description; up to 256 characters. |
| `MethodsDependencyVersion` | String | `v1` | Change this value when API methods change, so a new deployment is created |

CloudFormation cannot make `RestApiId` required only in normal mode, so a normal-mode deploy without it fails at the API call rather than at validation.

## Outputs

- `RestApiId` — ID of the REST API deployed to (the CI-created API in CI mode)
- `DeploymentId` — ID of the deployment
- `StageName` — Name of the stage
- `InvokeUrl` — Invoke URL of the stage, `https://<api-id>.execute-api.<region>.amazonaws.com/<stage>`

## Usage

### Normal Mode: Deploy to an Existing REST API

The existing API must already have at least one method, or API Gateway rejects the deployment.

```bash
aws cloudformation deploy \
  --template-file cloudformation/template.yaml \
  --stack-name cfn-nested-api-stage-devl \
  --parameter-overrides \
    RestApiId=abc123xyz \
    ProjectName=cfn-nested \
    Environment=devl \
    StageName=prod \
    StageDescription="Production stage" \
  --region us-east-1
```

### CI Mode: Create and Stage a Test REST API

Set `CiSuffix` to a non-empty value. `RestApiId` is ignored.

```bash
aws cloudformation deploy \
  --template-file cloudformation/template.yaml \
  --stack-name cfn-nested-api-stage-ci \
  --parameter-overrides \
    CiSuffix=$CI_PIPELINE_ID \
    ProjectName=cfn-nested \
    Environment=devl \
    StageName=ci \
  --region us-east-1
```

### Reading the Invoke URL

```bash
aws cloudformation describe-stacks \
  --stack-name cfn-nested-api-stage-ci \
  --query 'Stacks[0].Outputs[?OutputKey==`InvokeUrl`].OutputValue' \
  --output text
```

## CI Pipeline

`.github/workflows/ci.yaml` calls a reusable workflow that deploys the file named in `cloudformation/stack-config.json`, using the parameters in `cloudformation/parameters.json`. Keep those files in sync with the template:

- `parameters.json` currently sets `ProjectName`, `Environment`, and `CiSuffix`. It does not set `RestApiId`, so a normal-mode deploy through it fails. Set `CiSuffix` to a non-empty value in CI, or add a `RestApiId` value for normal mode.
- Parameters not listed in `parameters.json` use their defaults.

## Best Practices Implemented

- ✅ Stages enable X-Ray tracing
- ✅ Stages are tagged with project name and environment
- ✅ Deployment and stage in both modes, chosen with a single `CiSuffix` condition
- ✅ CI mode creates its own API, so tests don't depend on a shared API
- ✅ Deployment waits for the method in CI mode (`DependsOn`), so API Gateway doesn't reject an API with no methods
- ✅ Resources document their purpose and constraints in `Metadata`

## License

MIT
