# CI/CD Pipeline Walkthrough

This document explains the CI/CD pipeline for developers working on this project. The pipeline runs on every push to `main` and on pull requests targeting `main`.

## Prerequisites

### Runtime & Tooling
- **GitHub Actions runner**: `ubuntu-24.04`
- **Docker**: Required for building and running containers
- **AWS CLI**: Required for ECS deployment commands
- **jq**: Required for JSON processing of task definitions

### Docker Image
- **Base image**: `nginxinc/nginx-unprivileged:1.27.4-alpine`
- **Exposed port**: `3001`
- **Entrypoint**: `CMD ["nginx", "-g", "daemon off;"]`
- **Environment variable**: `NGINX_PORT` (set at runtime)

### Required Secrets
- `ECR_REPOSITORY_URL`: Amazon ECR repository URL
- `AWS_DEPLOY_ROLE_ARN`: IAM role ARN for AWS credentials
- `ECS_TASK_FAMILY`: ECS task definition family name
- `ECS_SERVICE_NAME`: ECS service name
- `ECS_CLUSTER_NAME`: ECS cluster name
- `CONTAINER_NAME`: Container name in the task definition

### Environment Variables
- `AWS_REGION`: Set to `us-east-1`
- `IMAGE_TAG`: Set to the GitHub SHA
- `IMAGE_NAME`: Full ECR image name with tag
- `CONTAINER_PORT`: Set to `3001`
- `HOST_PORT`: Set to `80`

## Pipeline Stages

### 1. Validate (lint & type-check)
**Runs**: On every push/PR
**Depends on**: Nothing

This job ensures code quality before proceeding:
- **Hadolint**: Lints the Dockerfile for best practices
- **Type check**: Validates TypeScript types (placeholder implementation)
- **Artifacts**: Uploads reports and dist files for later inspection

### 2. Test (unit, integration, coverage)
**Runs**: On every push/PR
**Depends on**: `validate`

This job validates application functionality:
- **Build test image**: Builds the Docker image from the Dockerfile
- **Unit test**: Runs unit tests inside the container (starts container on port 3001)
- **Integration test**: Runs integration tests (placeholder)
- **Coverage**: Collects test coverage metrics
- **Cleanup**: Stops the test container

### 3. Security (SAST, deps, secrets)
**Runs**: On every push/PR
**Depends on**: Nothing (runs in parallel with validate/test)

This job performs multiple security scans:
- **Trivy**: Scans filesystem for HIGH/CRITICAL vulnerabilities in dependencies
- **TruffleHog**: Scans git history for verified secrets
- **Semgrep**: Runs static analysis for code vulnerabilities

### 4. Build (build, push & scan image)
**Runs**: Only on push to `main` or manual dispatch
**Depends on**: `validate`, `test`, `security`

This job creates and publishes the production image:
- **AWS auth**: Configures AWS credentials via IAM role
- **ECR login**: Authenticates with Amazon ECR
- **Build**: Builds the Docker image with SHA and `latest` tags
- **Image scan**: Scans the built image for HIGH/CRITICAL vulnerabilities
- **Push**: Pushes both tags to ECR

### 5. Deploy to staging
**Runs**: Only on push to `main` or manual dispatch
**Depends on**: `build`
**Environment**: `staging`

This job deploys to the staging environment:
- **AWS auth**: Configures AWS credentials
- **Task definition**: Downloads current task definition and renders with new image
- **Deploy**: Updates the ECS service with the new task definition
- **Health check**: Verifies the staging deployment is healthy
- **Smoke test**: Runs basic smoke tests against staging

### 6. Deploy to production
**Runs**: Only on push to `main` or manual dispatch
**Depends on**: `deploy-staging`
**Environment**: `production`

This job deploys to production using the same process as staging:
- Downloads and renders task definition
- Deploys to ECS production service
- Runs health checks and smoke tests

### 7. Rollback (on production deploy failure)
**Runs**: Only if `deploy-production` fails
**Depends on**: `deploy-production`

This job attempts to recover from failed production deployments:
- **Force new deployment**: Triggers ECS to restart the service with the current task definition
- **Note**: This doesn't roll back to a previous image version; it only restarts the service

### 8. Post-deploy notification
**Runs**: Always after `deploy-production` (success or failure)
**Depends on**: `deploy-production`

This job handles post-deployment notifications (placeholder implementation).

## Pipeline Flow Diagram

```
[Push/PR] → [Validate] → [Test] → [Build] → [Deploy-Staging] → [Deploy-Production] → [Post-Deploy]
                ↓           ↑
           [Security] ─────┘

On Production Failure: → [Rollback]
```

## Key Notes

- **Concurrency**: Only one pipeline runs per branch/ref at a time; newer runs cancel in-progress ones
- **Permissions**: The pipeline uses OIDC with `id-token: write` for AWS authentication
- **Artifacts**: Each job uploads reports and dist files for debugging
- **Conditional steps**: Some steps (Hadolint, TruffleHog, coverage) are skipped when running locally with `ACT`
- **Deployment trigger**: Deployments only happen on pushes to `main`, not on PRs

### Required GitHub Secrets

Auto-provisioned by this pipeline:
- [x] `AWS_DEPLOY_ROLE_ARN`
- [x] `AWS_REGION`
- [x] `CONTAINER_NAME`
- [x] `ECR_REPOSITORY_URL`
- [x] `ECS_CLUSTER_NAME`
- [x] `ECS_SERVICE_NAME`
- [x] `ECS_TASK_FAMILY`
