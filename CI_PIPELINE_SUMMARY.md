# CI/CD Pipeline Walkthrough

This document explains the CI/CD pipeline for developers, covering each job's purpose, how stages connect, and what's needed to run it.

## Prerequisites

### Runtime & Tools
- **GitHub Actions runner**: `ubuntu-latest`
- **Docker**: Required for building and running containers
- **AWS CLI**: Required for ECS operations (installed on runner)
- **jq**: Required for JSON processing of task definitions
- **Python/pip**: Required for installing security tools (Semgrep, Ruff)
- **Trivy**: Container/FS vulnerability scanner

### Docker Image
- **Base image**: `nginxinc/nginx-unprivileged:1.27.4-alpine`
- **Exposed port**: `3001` (container port)
- **Entrypoint**: `CMD ["nginx", "-g", "daemon off;"]`
- **Environment variable**: `NGINX_PORT`

### AWS Resources
- **ECR Repository**: URL stored in `ECR_REPOSITORY_URL` secret
- **ECS Cluster**: Name stored in `ECS_CLUSTER_NAME` secret
- **ECS Service**: Name stored in `ECS_SERVICE_NAME` secret
- **ECS Task Family**: Stored in `ECS_TASK_FAMILY` secret
- **Container Name**: Stored in `CONTAINER_NAME` secret
- **IAM Role**: ARN stored in `AWS_DEPLOY_ROLE_ARN` secret (must have ECR, ECS, and CloudWatch permissions)

### GitHub Secrets Required
- `AWS_DEPLOY_ROLE_ARN`
- `ECR_REPOSITORY_URL`
- `ECS_CLUSTER_NAME`
- `ECS_SERVICE_NAME`
- `ECS_TASK_FAMILY`
- `CONTAINER_NAME`

### Environment Variables (set in workflow)
- `AWS_REGION`: `us-east-1`
- `IMAGE_TAG`: Git commit SHA
- `CONTAINER_PORT`: `3001`
- `HOST_PORT`: `80`

## Pipeline Overview

The pipeline runs on pushes to `main`, pull requests targeting `main`, and manual triggers via `workflow_dispatch`. It uses concurrency control to cancel in-progress runs for the same branch.

## Job Details

### 1. Validate (lint & type-check)
- **Purpose**: Ensure code quality before proceeding
- **Steps**:
  - Checkout repository
  - Run Hadolint on Dockerfile (skipped in local `act` runs)
  - Run type checking (placeholder)
- **Why**: Catches Dockerfile issues and type errors early

### 2. Test (unit, integration, coverage)
- **Depends on**: validate
- **Purpose**: Verify application functionality
- **Steps**:
  - Build Docker image (`test-app`)
  - Run container on port 3001
  - Health check with `curl`
  - Run integration tests (placeholder)
  - Run coverage (placeholder, skipped in `act`)
  - Upload test artifacts
- **Why**: Ensures the container starts and responds correctly

### 3. Security (SAST, deps, secrets)
- **Purpose**: Scan for vulnerabilities and security issues
- **Steps**:
  - Install Semgrep and Ruff
  - Run Trivy filesystem scan (HIGH/CRITICAL)
  - Run Ruff secret scan (skipped in `act`)
  - Run Semgrep SAST scan
- **Why**: Identifies security issues before deployment

### 4. Build (build, push & scan image)
- **Depends on**: validate, test, security
- **Trigger**: Only on push to main or manual dispatch
- **Purpose**: Create and publish Docker image
- **Steps**:
  - Configure AWS credentials via OIDC
  - Login to ECR
  - Build image with SHA tag and `latest` tag
  - Push both tags to ECR
  - Scan image with Trivy (HIGH/CRITICAL)
  - Upload build artifacts
- **Why**: Creates the deployable artifact

### 5. Deploy-Staging
- **Depends on**: build
- **Trigger**: Only on push to main or manual dispatch
- **Environment**: staging
- **Purpose**: Deploy to staging environment
- **Steps**:
  - Configure AWS credentials
  - Login to ECR
  - Download current task definition
  - Render new task definition with new image
  - Deploy to ECS service
  - Run health check against ALB URL
  - Run smoke tests (placeholder)
  - Upload artifacts
- **Why**: Validates deployment in a safe environment

### 6. Deploy-Production
- **Depends on**: deploy-staging
- **Trigger**: Only on push to main or manual dispatch
- **Environment**: production
- **Purpose**: Deploy to production
- **Steps**: Same as staging deployment
- **Why**: Releases to production after staging validation

### 7. Rollback
- **Depends on**: deploy-production
- **Trigger**: Only on failure of production deployment
- **Purpose**: Automatically revert to previous task definition
- **Steps**:
  - Get previous task definition from ECS service
  - Update service to use previous task definition
  - Wait for service stability
- **Why**: Ensures quick recovery from failed deployments

### 8. Post-Deploy
- **Depends on**: deploy-production
- **Trigger**: Always runs after production deployment
- **Purpose**: Send notifications (placeholder)
- **Why**: Provides deployment status feedback

## Stage Connections

```
validate → test → security → build → deploy-staging → deploy-production → post-deploy
                                    ↓ (on failure)          ↓ (on failure)
                                  rollback              rollback
```

## Important Notes

- **Placeholder steps**: Several steps (type_check, integration_test, coverage, smoke tests) are placeholders and need real implementations
- **Hardcoded URL**: Health checks use a hardcoded ALB URL that may need updating
- **Local testing**: Use `act` to test locally; some steps are skipped when `ACT=true`
- **Security scans**: Review Trivy and Semgrep results carefully for false positives
- **Rollback scope**: Only triggers on production failure, not staging

### Required GitHub Secrets

Auto-provisioned by this pipeline:
- [x] `AWS_DEPLOY_ROLE_ARN`
- [x] `AWS_REGION`
- [x] `CONTAINER_NAME`
- [x] `ECR_REPOSITORY_URL`
- [x] `ECS_CLUSTER_NAME`
- [x] `ECS_SERVICE_NAME`
- [x] `ECS_TASK_FAMILY`
