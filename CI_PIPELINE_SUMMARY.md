# CI/CD Pipeline Walkthrough

This document explains the CI/CD pipeline for developers working on this project.

## Prerequisites

### Runtime & Tools
- **GitHub Actions**: Ubuntu-latest runners
- **Docker**: Required for building and testing
- **AWS CLI**: Required for ECS deployments
- **jq**: Required for task definition manipulation

### Docker Base Image
- **Base Image**: `nginx:1.27.4-alpine`
- **Exposed Port**: 80
- **Entrypoint**: `CMD ["nginx", "-g", "daemon off;"]`
- **Environment Variables**: `NGINX_PORT`

### Required Secrets
- `GITHUB_TOKEN`: Automatically provided by GitHub
- `AWS_DEPLOY_ROLE_ARN`: IAM role ARN for AWS deployment permissions
- `ECS_TASK_FAMILY`: ECS task definition family name
- `ECS_SERVICE_NAME`: ECS service name
- `ECS_CLUSTER_NAME`: ECS cluster name
- `CONTAINER_NAME`: Container name in the task definition

### Environment Variables
- `AWS_REGION`: us-east-1
- `HOST_PORT`: 80
- `CONTAINER_PORT`: 80
- `REGISTRY`: ghcr.io

## Pipeline Stages

### 1. Validate
**Purpose**: Ensure code quality and Dockerfile correctness
- Runs Hadolint on Dockerfile for best practices
- Executes type checking (placeholder)
- **Why**: Catches issues early before expensive tests

### 2. Test
**Purpose**: Verify application functionality
- Builds Docker image with current commit SHA
- Runs unit tests by starting container and checking HTTP response
- Executes integration tests and coverage (placeholders)
- Uploads test artifacts for debugging
- **Why**: Ensures the application works correctly before deployment

### 3. Security
**Purpose**: Identify security vulnerabilities
- **Trivy**: Scans filesystem for HIGH/CRITICAL dependency vulnerabilities
- **TruffleHog**: Checks for secrets in git history
- **Semgrep**: Runs SAST analysis with auto rules
- **Why**: Prevents vulnerable code from reaching production

### 4. Build
**Purpose**: Create and publish Docker image
- **Runs after**: validate, test, security all pass
- **Only on**: push to main or manual dispatch
- Sets up Docker Buildx for multi-platform builds
- Logs into GHCR using GitHub token
- Builds and pushes image with SHA and latest tags
- Scans image with Trivy (fails on HIGH/CRITICAL)
- **Why**: Creates deployable artifact with security verification

### 5. Deploy to Staging
**Purpose**: Test deployment in staging environment
- **Runs after**: build succeeds
- Configures AWS credentials via IAM role
- Downloads current ECS task definition
- Renders new task definition with updated image
- Deploys to ECS and waits for stability
- Runs health check and smoke tests
- **Why**: Validates deployment process in safe environment

### 6. Deploy to Production
**Purpose**: Deploy to production environment
- **Runs after**: staging deployment succeeds
- Same process as staging deployment
- Runs production health checks and smoke tests
- **Why**: Delivers verified code to end users

### 7. Rollback
**Purpose**: Recover from production failures
- **Runs when**: production deployment fails
- Forces new deployment with current task definition
- **Note**: Doesn't restore previous version, just restarts service
- **Why**: Provides basic recovery mechanism

### 8. Post-deploy
**Purpose**: Post-deployment notifications
- **Runs after**: production deployment (always, even on failure)
- Placeholder for notification logic
- **Why**: Ensures team is informed of deployment status

## Pipeline Flow

```
Validate → Test → Security → Build → Deploy-Staging → Deploy-Production → Post-deploy
                                    ↓                        ↓
                              (on failure)            (on failure)
                                    ↓                        ↓
                                 Stop                    Rollback
```

## Key Notes
- Pipeline runs on push to main and pull requests
- Concurrency control prevents overlapping runs
- Security scans can block deployment if vulnerabilities found
- Production deployment is automatic after staging passes
- All artifacts are uploaded for debugging purposes

### Required GitHub Secrets

Auto-provisioned by this pipeline:
- [x] `AWS_DEPLOY_ROLE_ARN`
- [x] `AWS_REGION`
- [x] `CONTAINER_NAME`
- [x] `ECR_REPOSITORY_URL`
- [x] `ECS_CLUSTER_NAME`
- [x] `ECS_SERVICE_NAME`
- [x] `ECS_TASK_FAMILY`
