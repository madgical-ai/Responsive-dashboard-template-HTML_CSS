# CI/CD Pipeline Walkthrough

This document explains the complete CI/CD pipeline for developers working on this project.

## Prerequisites

### Runtime & Tooling
- **Docker** with Buildx support (for multi-platform builds)
- **Node.js** (for type-checking, if applicable)
- **Python 3** with pip (for security tools)
- **jq** (for JSON processing in deployment steps)

### Docker Image
- **Base Image**: `nginx:1.27.4-alpine`
- **Exposed Port**: `80`
- **Entrypoint**: `CMD ["nginx", "-g", "daemon off;"]`
- **Environment Variables**: `NGINX_PORT`

### Required Secrets (GitHub Actions)
- `GITHUB_TOKEN` (automatically provided)
- `AWS_DEPLOY_ROLE_ARN` — IAM role ARN for AWS deployment
- `ECS_TASK_FAMILY` — ECS task definition family name
- `ECS_SERVICE_NAME` — ECS service name
- `ECS_CLUSTER_NAME` — ECS cluster name
- `CONTAINER_NAME` — Container name in task definition
- `ECR_REPOSITORY_URL` — ECR repository URL for the image

### Environment Variables (configured in workflow)
- `REGISTRY` — `ghcr.io` (GitHub Container Registry)
- `IMAGE_TAG` — Git commit SHA
- `AWS_REGION` — `us-east-1`
- `HOST_PORT` — `80` (host port for testing)
- `CONTAINER_PORT` — `80` (container port)

### AWS Requirements
- ECS cluster with services configured
- IAM role with permissions for ECS deployment
- ECR repository for container images

## Pipeline Stages

### 1. Validate (lint & type-check)
**Trigger**: All pushes and PRs to `main`

Runs Hadolint to lint the Dockerfile and performs type-checking. This is the first gate — if validation fails, no further stages run.

### 2. Test (unit, integration, coverage)
**Depends on**: validate

Builds the Docker image and runs it locally, then:
- **Unit tests**: Verifies the container starts and responds on port 80
- **Integration tests**: Placeholder for integration test suite
- **Coverage**: Placeholder for coverage reporting
- Uploads test artifacts (coverage/, test-results/) for debugging

### 3. Security (SAST, deps, secrets)
**Runs in parallel** with validate/test (no dependency)

Installs and runs three security tools:
- **Trivy**: Filesystem scan for HIGH/CRITICAL vulnerabilities (fails if found)
- **TruffleHog**: Scans git history for verified secrets
- **Semgrep**: Static analysis with auto-detected rules

### 4. Build (build, push & scan image)
**Depends on**: validate, test, security
**Trigger**: Push to `main` only (not PRs)

- Builds Docker image with Buildx
- Pushes to GHCR with tags: `{SHA}` and `latest`
- Scans the built image with Trivy (fails on HIGH/CRITICAL)
- Uploads build artifacts

### 5. Deploy to Staging
**Depends on**: build
**Trigger**: Push to `main` only
**Environment**: staging

- Authenticates to AWS via OIDC
- Downloads current ECS task definition
- Updates the image to the newly built version
- Deploys to staging ECS service and waits for stability

### 6. Deploy to Production
**Depends on**: deploy-staging
**Trigger**: Push to `main` only
**Environment**: production

Same process as staging but deploys to the production ECS service. This is automatic — no manual approval required.

### 7. Rollback (on failure)
**Depends on**: deploy-production
**Trigger**: Only if production deployment fails

Forces a new deployment of the ECS service to roll back to the previous task definition.

### 8. Post-deploy Notification
**Depends on**: deploy-production
**Trigger**: Always (success or failure)

Placeholder for post-deployment notifications (e.g., Slack, email).

## How Stages Connect

```
validate → test → build → deploy-staging → deploy-production → post-deploy
    ↘         ↗                    ↘                    ↘
  security  (parallel)            (on failure)          (always)
                                    rollback
```

## Key Behaviors

- **Concurrency**: Only one run per branch/PR at a time; newer runs cancel older ones
- **Permissions**: Uses OIDC for AWS (no static credentials), minimal GitHub token permissions
- **Failure handling**: Security scans and image scans fail the pipeline on HIGH/CRITICAL issues
- **Artifacts**: Test results and build artifacts are preserved for debugging

## Local Development

To test locally before pushing:
1. Run Hadolint: `docker run --rm -i hadolint/hadolint < Dockerfile`
2. Build and test: `docker build -t test-app . && docker run -p 80:80 test-app`
3. Run security scans locally with Trivy, Semgrep, and TruffleHog

### Required GitHub Secrets

Auto-provisioned by this pipeline:
- [x] `AWS_DEPLOY_ROLE_ARN`
- [x] `AWS_REGION`
- [x] `CONTAINER_NAME`
- [x] `ECR_REPOSITORY_URL`
- [x] `ECS_CLUSTER_NAME`
- [x] `ECS_SERVICE_NAME`
- [x] `ECS_TASK_FAMILY`
