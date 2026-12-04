# CI/CD Pipeline Walkthrough

This document explains the CI/CD pipeline for developers, covering each job, its purpose, and how stages connect.

## Prerequisites

Before this pipeline can run successfully, the following must be in place:

### Runtime & Base Image
- **Base Image**: `nginxinc/nginx-unprivileged:1.27.4-alpine` (from Dockerfile)
- **Exposed Port**: `3001` (container port)
- **Entrypoint**: `CMD ["nginx", "-g", "daemon off;"]`
- **Environment Variable**: `NGINX_PORT` (set in Dockerfile)

### System Dependencies
- **Docker** (required on runner for building and running containers)
- **curl** (used in test job to verify container health)
- **jq** (used in deployment jobs for task definition manipulation)
- **AWS CLI** (used in deployment and rollback jobs)

### GitHub Secrets Required
- `AWS_DEPLOY_ROLE_ARN` — IAM role ARN for AWS credential configuration
- `ECR_REPOSITORY_URL` — ECR repository URL for image push/pull
- `ECS_TASK_FAMILY` — ECS task definition family name
- `ECS_SERVICE_NAME` — ECS service name
- `ECS_CLUSTER_NAME` — ECS cluster name
- `CONTAINER_NAME` — Container name in ECS task definition

### Environment Variables (set in workflow)
- `AWS_REGION` — AWS region (default: `us-east-1`)
- `IMAGE_TAG` — Image tag (Git commit SHA)
- `CONTAINER_PORT` — Container port (default: `3001`)
- `HOST_PORT` — Host port (default: `80`)

### AWS Resources
- ECR repository (must exist)
- ECS cluster, service, and task definition (must exist)
- IAM role with permissions for ECR, ECS, and CloudWatch

## Pipeline Stages

### 1. Validate (lint & type-check)
- **Trigger**: All pushes and PRs to `main`
- **Purpose**: Ensure code quality and Dockerfile correctness
- **Steps**:
  - Checkout code
  - Run Hadolint on Dockerfile (fails on any error)
  - Run type check (placeholder)
- **Dependencies**: None (first stage)

### 2. Test (unit, integration, coverage)
- **Trigger**: After `validate` succeeds
- **Purpose**: Verify application functionality
- **Steps**:
  - Build Docker image
  - Run container on port 3001
  - Execute unit test (curl health check)
  - Run integration test (placeholder)
  - Collect coverage (placeholder)
  - Upload artifacts
- **Dependencies**: `validate`

### 3. Security (SAST, deps, secrets)
- **Trigger**: Runs in parallel with `test` (after `validate`)
- **Purpose**: Identify security vulnerabilities
- **Steps**:
  - Run Trivy for dependency vulnerabilities (HIGH/CRITICAL)
  - Run TruffleHog for secret detection
  - Run Semgrep for static code analysis
  - Upload artifacts
- **Dependencies**: `validate`

### 4. Build (build, push & scan image)
- **Trigger**: Only on push to `main` or manual dispatch (not PRs)
- **Purpose**: Create and publish Docker image to ECR
- **Steps**:
  - Configure AWS credentials (OIDC)
  - Login to ECR
  - Build image with commit SHA tag
  - Tag as `latest`
  - Push both tags to ECR
  - Scan image with Trivy
  - Upload artifacts
- **Dependencies**: `validate`, `test`, `security`

### 5. Deploy to Staging
- **Trigger**: After `build` succeeds (push/manual only)
- **Purpose**: Deploy to staging environment
- **Steps**:
  - Configure AWS credentials
  - Login to ECR
  - Download current task definition
  - Render new task definition with new image
  - Deploy to ECS staging service
  - Wait for service stability
- **Dependencies**: `build`

### 6. Deploy to Production
- **Trigger**: After staging deployment succeeds
- **Purpose**: Deploy to production environment
- **Steps**:
  - Same as staging deployment
  - Deploy to ECS production service
  - Wait for service stability
- **Dependencies**: `deploy-staging`

### 7. Rollback (on production failure)
- **Trigger**: Only if `deploy-production` fails
- **Purpose**: Restore previous working version
- **Steps**:
  - Force new deployment (rollback)
  - Wait for service stability
  - Print deployment failure details
- **Dependencies**: `deploy-production` (on failure)

### 8. Post-deploy Notification
- **Trigger**: Always runs after `deploy-production` (success or failure)
- **Purpose**: Report deployment status
- **Steps**:
  - Check production deployment result
  - Print success or failure message
- **Dependencies**: `deploy-production`

## Stage Flow Diagram

```
validate → test → build → deploy-staging → deploy-production → post-deploy
    └────→ security ↗          └──→ rollback (on failure)
```

## Key Notes

- **PRs** only run `validate`, `test`, and `security` — no deployment
- **Push to main** runs the full pipeline including deployments
- **Concurrency**: Only one run per branch at a time (new runs cancel in-progress)
- **Permissions**: Uses OIDC with `id-token: write` for AWS authentication
- **Artifacts**: Reports and dist files are uploaded from test, security, and build jobs

### Required GitHub Secrets

Auto-provisioned by this pipeline:
- [x] `AWS_DEPLOY_ROLE_ARN`
- [x] `AWS_REGION`
- [x] `CONTAINER_NAME`
- [x] `ECR_REPOSITORY_URL`
- [x] `ECS_CLUSTER_NAME`
- [x] `ECS_SERVICE_NAME`
- [x] `ECS_TASK_FAMILY`
