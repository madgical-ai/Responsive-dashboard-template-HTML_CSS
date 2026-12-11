# CI/CD Pipeline Walkthrough

This document explains the CI/CD pipeline for developers. The pipeline validates, tests, secures, builds, and deploys the application to staging and production environments.

## Prerequisites

Before the pipeline can run successfully, the following must be in place:

### Runtime & Tooling
- **GitHub Actions runner**: `ubuntu-latest` (all jobs)
- **Docker**: Required for building and running the application container
- **Python/pip**: Required for installing security tools (ruff, semgrep)
- **AWS CLI**: Required for SSM commands and EC2 operations
- **jq**: Required for JSON construction in deployment scripts

### Docker Image
- **Base image**: `nginx:1.27.4-alpine`
- **Exposed port**: `80`
- **Entrypoint**: `CMD ["nginx", "-g", "daemon off;"]`
- **Environment variable**: `NGINX_PORT` (set in Dockerfile)

### GitHub Secrets Required
| Secret | Purpose |
|--------|---------|
| `AWS_REGION` | AWS region for deployments |
| `AWS_DEPLOY_ROLE_ARN` | IAM role ARN for AWS credentials |
| `EC2_INSTANCE_ID` | EC2 instance ID for deployment target |
| `DEPLOYMENT_NAME` | Container name for the application (defaults to 'app') |
| `GHCR_USER` | GHCR username (defaults to GitHub actor) |
| `GHCR_TOKEN` | GHCR token (defaults to GITHUB_TOKEN) |

### Environment Variables (set in workflow)
- `REGISTRY`: `ghcr.io`
- `IMAGE_TAG`: GitHub SHA
- `HOST_PORT`: `80`
- `CONTAINER_PORT`: `80`
- `HEALTHCHECK_PATH`: `/`

### Infrastructure Requirements
- EC2 instance with SSM agent installed and running
- EC2 instance must have Docker installed or installable (script handles dnf/yum/apt)
- EC2 instance must be able to pull from GHCR (network access)
- IAM role must have permissions for SSM send-command and EC2 describe-instances

## Pipeline Stages

### 1. Validate (lint & type-check)
- **Runs on**: Every push/PR
- **Purpose**: Ensure code quality before proceeding
- **Steps**:
  - Checkout repository
  - Run `hadolint` on Dockerfile (fails on errors)
  - Run type check (placeholder)
- **Why**: Catches Dockerfile issues and type errors early

### 2. Test (unit, integration, coverage)
- **Depends on**: validate
- **Purpose**: Verify application functionality
- **Steps**:
  - Build test image from Dockerfile
  - Run unit test by starting container and checking health endpoint
  - Run integration tests (placeholder)
  - Run coverage (placeholder)
  - Upload artifacts (reports, dist)
- **Why**: Ensures the application works before security scanning and deployment

### 3. Security (SAST, deps, secrets)
- **Runs on**: Every push/PR
- **Purpose**: Identify security vulnerabilities
- **Steps**:
  - Install security tools (ruff, semgrep)
  - Run Trivy filesystem scan (HIGH/CRITICAL severity, fails on findings)
  - Run TruffleHog secret scan (fails on verified secrets)
  - Run Semgrep code scan
- **Why**: Prevents vulnerable code and secrets from reaching production

### 4. Build (build, push & scan image)
- **Depends on**: validate, test, security
- **Runs on**: Push to main or manual dispatch only
- **Purpose**: Create and publish Docker image
- **Steps**:
  - Set up Docker Buildx
  - Log in to GHCR
  - Build and push image with two tags: SHA and `latest`
  - Scan image with Trivy (fails on HIGH/CRITICAL)
  - Upload artifacts
- **Why**: Produces the deployable artifact and verifies image security

### 5. Deploy to Staging
- **Depends on**: build
- **Runs on**: Push to main or manual dispatch only
- **Purpose**: Deploy to staging environment
- **Steps**:
  - Configure AWS credentials via OIDC
  - Send SSM command to EC2 instance to:
    - Install Docker if needed
    - Pull the image from GHCR
    - Run container with health check
    - Swap to new container if healthy
  - Verify staging health check from GitHub runner
  - Upload artifacts
- **Why**: Validates deployment in a staging environment before production

### 6. Deploy to Production
- **Depends on**: deploy-staging
- **Runs on**: Push to main or manual dispatch only
- **Purpose**: Deploy to production environment
- **Steps**:
  - Same deployment process as staging
  - Verify production health check
  - Upload artifacts
- **Why**: Deploys the validated application to production

### 7. Rollback (on failure)
- **Depends on**: deploy-production
- **Runs on**: Only if deploy-production fails
- **Purpose**: Revert to previous working version
- **Steps**:
  - Get previous commit SHA
  - Pull previous image from GHCR
  - Stop and remove current container
  - Run previous image
- **Why**: Ensures quick recovery from failed deployments

### 8. Post-deploy Notification
- **Depends on**: deploy-production
- **Runs on**: Always (even on failure)
- **Purpose**: Verify container status after deployment
- **Steps**:
  - Check container status via SSM
  - Display container info and state
- **Why**: Provides final verification and visibility into deployment state

## How Stages Connect

```
[Validate] → [Test] → [Security] → [Build] → [Deploy-Staging] → [Deploy-Production] → [Post-deploy]
                                                              ↓ (on failure)
                                                          [Rollback]
```

- **validate** must pass before **test**
- **validate**, **test**, and **security** must all pass before **build**
- **build** must pass before **deploy-staging**
- **deploy-staging** must pass before **deploy-production**
- **deploy-production** failure triggers **rollback**
- **post-deploy** always runs after **deploy-production**

## Deployment Process Details

The deployment uses AWS SSM Run Command to execute commands on the EC2 instance:
1. Install Docker if not present
2. Start Docker service
3. Log in to GHCR
4. Pull the new image
5. Start a new container with a temporary name
6. Wait for health check to pass
7. Stop and remove the old container
8. Start the new container with the final name and restart policy
9. Clean up unused images

## Important Notes

- **Concurrency**: Only one pipeline run per branch/ref at a time (new runs cancel in-progress ones)
- **Permissions**: The workflow uses least-privilege permissions (read-only by default, write only where needed)
- **Artifacts**: Reports and dist files are uploaded from test, build, and deploy jobs
- **Placeholders**: Some steps (type_check, integration_test, coverage) are placeholders and need to be implemented
- **Local testing**: Steps with `if: ${{ env.ACT != 'true' }}` are skipped when running with Act locally

### Required GitHub Secrets

Auto-provisioned by this pipeline:
- [x] `AWS_DEPLOY_ROLE_ARN`
- [x] `AWS_REGION`
- [x] `DEPLOYMENT_NAME`
- [x] `EC2_INSTANCE_ID`
- [x] `GHCR_TOKEN`
- [x] `GHCR_USER`
