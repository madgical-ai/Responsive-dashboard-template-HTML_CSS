# CI/CD Pipeline Walkthrough

This document explains the CI/CD pipeline for developers, covering each job's purpose, how stages connect, and what's needed to run it.

## Prerequisites

### Runtime & Base Image
- **Base Image**: `nginx:1.27.4-alpine`
- **Exposed Port**: 80 (container)
- **Entrypoint**: `CMD ["nginx", "-g", "daemon off;"]`
- **Environment Variables**: `NGINX_PORT` (set in Dockerfile)

### Required GitHub Secrets
| Secret | Purpose |
|--------|---------|
| `GHCR_USER` | GitHub Container Registry username |
| `GHCR_TOKEN` | GitHub Container Registry token (needs `packages:write` scope) |
| `AWS_DEPLOY_ROLE_ARN` | IAM role ARN for AWS deployment (needs SSM, EC2, and ECR permissions) |
| `EC2_INSTANCE_ID` | Target EC2 instance ID for deployment |
| `DEPLOYMENT_NAME` | Container name used for the application |

### Environment Variables (set in workflow)
- `REGISTRY`: `ghcr.io`
- `IMAGE_TAG`: Git SHA of the commit
- `AWS_REGION`: `us-east-1`
- `HOST_PORT`: `80` (host port mapping)
- `CONTAINER_PORT`: `80` (container port)
- `HEALTHCHECK_PATH`: `/` (health check endpoint)

### Runner Requirements
- All jobs run on `ubuntu-latest`
- Docker is required for build/test jobs
- AWS CLI and `jq` are used in deployment jobs (pre-installed on GitHub runners)

## Pipeline Stages

### 1. Validate (lint & type-check)
- **Trigger**: Always on push/PR to main
- **Purpose**: Ensure code quality before proceeding
- **Steps**:
  - Checkout code
  - Run Hadolint on Dockerfile (fails on any error-level findings)
  - Placeholder for type checking (currently just echoes)
- **Why**: Catches Dockerfile issues early, preventing wasted build time

### 2. Test (unit, integration, coverage)
- **Depends on**: Validate
- **Purpose**: Verify application functionality
- **Steps**:
  - Build a test image tagged with `:test`
  - Run container on port 80 and verify it responds to HTTP requests
  - Placeholders for integration tests and coverage collection
  - Upload test artifacts (coverage/, test-results/) as GitHub artifacts
- **Why**: Ensures the container starts and serves traffic before security scanning

### 3. Security (SAST, deps, secrets)
- **Trigger**: Always on push/PR
- **Purpose**: Identify security vulnerabilities
- **Steps**:
  - Install security tools (ruff, semgrep)
  - Run Trivy filesystem scan (HIGH/CRITICAL severity)
  - Run TruffleHog for secrets detection (fails on verified secrets)
  - Run Semgrep with auto rules for code scanning
- **Why**: Prevents vulnerable code from reaching production

### 4. Build (build, push & scan image)
- **Depends on**: Validate, Test, Security
- **Trigger**: Only on push to main or manual dispatch (not on PRs)
- **Steps**:
  - Set up Docker Buildx
  - Login to GHCR using secrets
  - Build and push image with SHA tag
  - Also tag and push as `latest`
  - Run Trivy container scan (fails on HIGH/CRITICAL)
  - Upload build artifacts
- **Why**: Creates the deployable artifact; only runs on merged code

### 5. Deploy to Staging
- **Depends on**: Build
- **Trigger**: Push to main or manual dispatch
- **Environment**: `staging`
- **Steps**:
  - Configure AWS credentials via OIDC role assumption
  - Send SSM command to EC2 instance to:
    - Install Docker if missing
    - Pull the new image
    - Run a `-new` container alongside the current one
    - Health check the new container
    - Swap containers (stop old, start new with `--restart unless-stopped`)
  - Verify health check from GitHub runner against instance public IP
- **Why**: Validates deployment in a safe environment before production

### 6. Deploy to Production
- **Depends on**: Deploy to Staging
- **Trigger**: Push to main or manual dispatch
- **Environment**: `production`
- **Steps**: Same deployment process as staging but to production instance
- **Why**: Only deploys to production after staging succeeds

### 7. Rollback (on production failure)
- **Depends on**: Deploy to Production
- **Trigger**: Only if production deployment fails
- **Steps**:
  - Get previous commit SHA (`HEAD~1`)
  - Pull previous image from GHCR
  - Replace current container with previous version
- **Why**: Automatic recovery from bad deployments
- **Note**: Only rolls back one commit; may not be sufficient for multi-commit pushes

### 8. Post-Deploy Notification
- **Depends on**: Deploy to Production
- **Trigger**: Always (runs even on failure)
- **Steps**:
  - Check container status via SSM
  - Verify health check endpoint
  - Output container details and health status
- **Why**: Provides final verification and visibility into deployment state

## Stage Connection Flow

```
Validate → Test → Security → Build → Deploy-Staging → Deploy-Production → Post-Deploy
                                    ↓ (on failure)
                                  Rollback
```

## Key Notes

- **Concurrency**: Only one pipeline runs per branch/ref at a time; new runs cancel in-progress ones
- **PRs**: Only run validate, test, and security jobs (no build/deploy)
- **Manual Dispatch**: Can trigger full pipeline including deployments
- **Deployment Strategy**: Blue-green style with `-new` container; brief downtime during swap
- **Image Tagging**: Images tagged with commit SHA; `latest` tag also updated on each build

### Required GitHub Secrets

Auto-provisioned by this pipeline:
- [x] `AWS_DEPLOY_ROLE_ARN`
- [x] `AWS_REGION`
- [x] `DEPLOYMENT_NAME`
- [x] `EC2_INSTANCE_ID`
- [x] `GHCR_TOKEN`
- [x] `GHCR_USER`
