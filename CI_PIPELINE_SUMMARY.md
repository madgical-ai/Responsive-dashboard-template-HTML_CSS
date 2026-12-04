# CI/CD Pipeline Walkthrough

This document explains the CI/CD pipeline for the responsive dashboard application. The pipeline validates, tests, secures, builds, and deploys the application to AWS ECS.

## Prerequisites

### Runtime & Tools
- **GitHub Actions runner**: `ubuntu-latest`
- **Docker**: Required on runner for building and running containers
- **AWS CLI**: Pre-installed on GitHub Actions runners
- **jq**: Required for task definition manipulation

### Docker Image
- **Base Image**: `nginxinc/nginx-unprivileged:1.27.4-alpine`
- **Exposed Port**: `3001`
- **Entrypoint**: `CMD ["nginx", "-g", "daemon off;"]`
- **Environment Variables**: `NGINX_PORT`

### Required Secrets
| Secret | Description |
|--------|-------------|
| `AWS_DEPLOY_ROLE_ARN` | IAM role ARN for AWS deployment permissions |
| `ECS_TASK_FAMILY` | ECS task definition family name |
| `ECS_SERVICE_NAME` | ECS service name |
| `ECS_CLUSTER_NAME` | ECS cluster name |
| `CONTAINER_NAME` | Container name in task definition |

### Environment Variables (configured in workflow)
- `AWS_REGION`: `us-east-1`
- `IMAGE_TAG`: GitHub commit SHA
- `ECR_REGISTRY`: `663505294625.dkr.ecr.us-east-1.amazonaws.com`
- `ECR_REPOSITORY`: `responsive-dashbo-dev-ecr-b68b94`

### AWS Resources
- ECR repository: `responsive-dashbo-dev-ecr-b68b94`
- ECS cluster and service (names via secrets)
- IAM role with permissions for ECR, ECS, and CloudWatch

## Pipeline Stages

### 1. Validate
**Purpose**: Ensure code quality and Dockerfile correctness
- Runs Hadolint to lint the Dockerfile (fails on any error)
- Placeholder for type checking
- Runs on every push and PR

### 2. Test
**Purpose**: Verify application functionality
- Builds Docker image locally
- Runs container on port 3001 and checks health with curl
- Placeholders for integration tests and coverage
- Uploads test artifacts
- **Depends on**: Validate

### 3. Security
**Purpose**: Identify vulnerabilities and security issues
- **Trivy**: Filesystem scan for HIGH/CRITICAL vulnerabilities
- **TruffleHog**: Secret scanning (verified secrets only)
- **Semgrep**: Static code analysis with auto rules
- Uploads security reports
- Runs in parallel with Test

### 4. Build
**Purpose**: Build and publish Docker image
- Configures AWS credentials via OIDC
- Logs into ECR
- Builds image with commit SHA tag
- Tags as `latest` and pushes both to ECR
- Scans image with Trivy (fails on HIGH/CRITICAL)
- **Depends on**: Validate, Test, Security
- **Runs on**: Push to main or manual dispatch

### 5. Deploy to Staging
**Purpose**: Deploy to staging environment
- Downloads current ECS task definition
- Renders new task definition with new image
- Deploys to ECS with stability wait
- Placeholder health check and smoke test
- **Depends on**: Build
- **Environment**: staging

### 6. Deploy to Production
**Purpose**: Deploy to production environment
- Same process as staging deployment
- Placeholder health check and smoke test
- **Depends on**: Deploy to Staging
- **Environment**: production

### 7. Rollback
**Purpose**: Recover from failed production deployment
- Forces new deployment to restart service
- Waits for service stability
- Prints ECS events for debugging
- **Triggers**: On failure of production deployment

### 8. Post-Deploy Notification
**Purpose**: Post-deployment notification (placeholder)
- Runs after production deployment (success or failure)
- Currently just echoes a message

## Pipeline Flow

```
Validate → Test → Security → Build → Deploy-Staging → Deploy-Production → Post-Deploy
                ↓
             Rollback (on failure)
```

## Key Notes
- **Concurrency**: Cancels in-progress runs for the same branch to save resources
- **Permissions**: Read-only contents, write for OIDC token
- **Artifacts**: Each job uploads reports and dist files
- **Placeholders**: Several steps (type_check, integration_test, coverage, health checks, smoke tests) are placeholders and need real implementations
- **Deployment**: Automatic on push to main — no manual approval gate for production
- **Rollback**: Only triggers on deployment failure, not on health check failure

### Required GitHub Secrets

Auto-provisioned by this pipeline:
- [x] `AWS_DEPLOY_ROLE_ARN`
- [x] `AWS_REGION`
- [x] `CONTAINER_NAME`
- [x] `ECR_REPOSITORY_URL`
- [x] `ECS_CLUSTER_NAME`
- [x] `ECS_SERVICE_NAME`
- [x] `ECS_TASK_FAMILY`
