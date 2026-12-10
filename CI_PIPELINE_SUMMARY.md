# CI/CD Pipeline Walkthrough

This document explains the CI/CD pipeline for developers working on this project.

## Prerequisites

Before the pipeline can run successfully, the following must be in place:

### Runtime & Base Image
- **Base Image**: `nginx:1.27.4-alpine` (from Dockerfile)
- **Runtime**: Docker (required for building and running containers)
- **Exposed Port**: 80 (container and host)

### System Packages
- `jq` (used in deployment steps to parse task definitions)
- `curl` (used in test step for health checks)

### Environment Variables
- `IMAGE_TAG`: Set to GitHub SHA (automatically set)
- `AWS_REGION`: `us-east-1`
- `HOST_PORT`: `80`
- `CONTAINER_PORT`: `80`
- `NGINX_PORT`: Set in Dockerfile (default port for nginx)

### Required Secrets
- `AWS_DEPLOY_ROLE_ARN`: IAM role ARN for AWS credentials
- `ECR_REPOSITORY_URL`: ECR repository URL for pushing images
- `ECS_TASK_FAMILY`: ECS task definition family name
- `ECS_SERVICE_NAME`: ECS service name
- `ECS_CLUSTER_NAME`: ECS cluster name
- `CONTAINER_NAME`: Container name in ECS task definition

### GitHub Actions Configuration
- **Runners**: `ubuntu-latest`
- **Permissions**: `contents: read`, `id-token: write` (build job also needs `packages: write`)
- **Environments**: `staging` and `production` must be configured in GitHub repo settings

## Pipeline Stages

### 1. Validate
**Purpose**: Ensure code quality and Dockerfile correctness

- Checks out the repository
- Runs Hadolint on the Dockerfile to catch Dockerfile anti-patterns
- Runs a placeholder type check step

### 2. Test
**Purpose**: Verify application functionality

- Builds a test Docker image
- Runs the container on port 80 and performs a health check with `curl`
- Runs placeholder integration tests and coverage collection
- Uploads test artifacts (reports, dist) for later inspection

### 3. Security
**Purpose**: Identify security vulnerabilities before deployment

- **Trivy**: Filesystem scan for HIGH/CRITICAL vulnerabilities (fails on findings)
- **Gitleaks**: Scans for hardcoded secrets (fails on findings)
- **Semgrep**: Runs automated code scanning with auto configuration

### 4. Build
**Purpose**: Build and publish the Docker image

- **Trigger**: Only on push to `main` or manual dispatch (not on PRs)
- **Dependencies**: Requires validate, test, and security to pass
- Authenticates to AWS and ECR
- Builds Docker image with Buildx
- Pushes image to ECR with two tags: `${{ github.sha }}` and `latest`
- Runs Trivy on the built image (fails on HIGH/CRITICAL)
- Uploads build artifacts

### 5. Deploy to Staging
**Purpose**: Deploy to staging environment for validation

- **Trigger**: Only on push to `main` or manual dispatch
- **Dependencies**: Requires build to succeed
- **Environment**: `staging`
- Downloads current ECS task definition
- Renders task definition with new image
- Deploys to ECS and waits for service stability
- Runs placeholder health check and smoke tests
- Uploads deployment artifacts

### 6. Deploy to Production
**Purpose**: Deploy to production environment

- **Trigger**: Only on push to `main` or manual dispatch
- **Dependencies**: Requires staging deployment to succeed
- **Environment**: `production`
- Same process as staging deployment
- Runs placeholder production health check and smoke tests

### 7. Rollback
**Purpose**: Automatically recover from failed production deployments

- **Trigger**: Runs when `deploy-production` fails
- **Dependencies**: Requires `deploy-production` to have run
- Deploys the `latest` image tag to production
- Forces a new deployment to ensure the service restarts

### 8. Post-Deploy
**Purpose**: Final notification or cleanup step

- **Trigger**: Always runs after `deploy-production` (success or failure)
- Currently a placeholder for notification logic

## How Stages Connect

```
Validate → Test → Security → Build → Deploy-Staging → Deploy-Production → Post-Deploy
                              ↓ (on failure)          ↓ (on failure)
                            Rollback ←────────────────┘
```

- **PRs**: Only run validate, test, and security (no build/deploy)
- **Push to main**: Runs full pipeline including deployments
- **Manual dispatch**: Runs full pipeline
- **Concurrency**: Only one pipeline runs per branch/ref at a time

## Important Notes

- The pipeline uses OIDC for AWS authentication (no static credentials stored)
- Security scans are strict — HIGH/CRITICAL findings will fail the build
- Production deployment has no manual approval step
- Rollback uses the `latest` tag, so ensure that tag always points to a stable image

### Required GitHub Secrets

Auto-provisioned by this pipeline:
- [x] `AWS_DEPLOY_ROLE_ARN`
- [x] `AWS_REGION`
- [x] `CONTAINER_NAME`
- [x] `ECR_REPOSITORY_URL`
- [x] `ECS_CLUSTER_NAME`
- [x] `ECS_SERVICE_NAME`
- [x] `ECS_TASK_FAMILY`
