# CI/CD Pipeline Walkthrough

This document explains the CI/CD pipeline for the **responsive-dashboard** project. The pipeline validates, tests, scans, builds, and deploys the application to AWS ECS.

## Prerequisites

Before this pipeline can run successfully, the following must be in place:

### Runtime & Base Image
- **Base Image**: `nginx:1.27.4-alpine` (from Dockerfile)
- **Exposed Port**: `80`
- **Entrypoint**: `CMD ["nginx", "-g", "daemon off;"]`
- **Environment Variable**: `NGINX_PORT` (set in Dockerfile)

### System Packages & Tools
- **Docker** (for building and running containers)
- **Hadolint** (via Docker image `hadolint/hadolint`)
- **Trivy** (installed during the security job)
- **Semgrep** (installed via pip)
- **TruffleHog** (installed via pip)
- **AWS CLI** (pre-installed on `ubuntu-latest` runner)
- **jq** (for JSON processing in deployment steps)

### Required Secrets (GitHub Actions Secrets)
| Secret | Purpose |
|--------|---------|
| `AWS_DEPLOY_ROLE_ARN` | IAM role to assume for AWS operations |
| `ECR_REPOSITORY_URL` | ECR repository URL for pushing/pulling images |
| `ECS_TASK_FAMILY` | ECS task definition family name |
| `ECS_SERVICE_NAME` | ECS service name to deploy |
| `ECS_CLUSTER_NAME` | ECS cluster name |
| `CONTAINER_NAME` | Container name in the task definition |

### Environment Variables (set in workflow)
- `AWS_REGION`: `us-east-1`
- `IMAGE_TAG`: GitHub commit SHA
- `IMAGE_NAME`: `responsive-dashbo-dev-ecr-c542ee`

### Permissions
- **GitHub Token**: `contents: read`, `id-token: write` (for OIDC authentication to AWS)
- **AWS IAM Role**: Must have permissions for ECR, ECS, and related services

---

## Pipeline Stages

### 1. Validate (lint & type-check)
- **Trigger**: Always (push/PR)
- **Purpose**: Ensure code quality before proceeding
- **Steps**:
  - Checkout the repository
  - Run Hadolint on the Dockerfile (fails on errors)
  - Run type-checking (currently a placeholder)

### 2. Test (unit, integration, coverage)
- **Depends on**: Validate
- **Purpose**: Verify application functionality
- **Steps**:
  - Build the Docker image
  - Run the container and test HTTP endpoint on port 80
  - Run integration tests (placeholder)
  - Collect coverage (placeholder)
  - Upload test artifacts

### 3. Security (SAST, deps, secrets)
- **Depends on**: Test
- **Purpose**: Identify security vulnerabilities
- **Steps**:
  - Install security tools (Semgrep, TruffleHog, Trivy)
  - **Dependency scan**: Trivy filesystem scan (fails on HIGH/CRITICAL)
  - **Secret scan**: TruffleHog (fails on verified secrets)
  - **Code scan**: Semgrep with auto config

### 4. Build (push & scan image)
- **Depends on**: Validate, Test, Security
- **Trigger**: Push to `main` or manual dispatch
- **Purpose**: Build and publish the Docker image
- **Steps**:
  - Authenticate to AWS via OIDC
  - Login to ECR
  - Build the Docker image
  - Tag with commit SHA and `latest`
  - Push both tags to ECR
  - Scan the pushed image with Trivy (fails on HIGH/CRITICAL)
  - Upload build artifacts

### 5. Deploy to Staging
- **Depends on**: Build
- **Trigger**: Push to `main` or manual dispatch
- **Environment**: `staging`
- **Purpose**: Deploy to staging environment
- **Steps**:
  - Authenticate to AWS
  - Fetch current task definition
  - Render new task definition with the new image
  - Deploy to ECS service
  - Wait for service stability
  - Verify rollout state

### 6. Deploy to Production
- **Depends on**: Deploy to Staging
- **Trigger**: Push to `main` or manual dispatch
- **Environment**: `production`
- **Purpose**: Deploy to production environment
- **Steps**: Same as staging deployment

### 7. Rollback (on failure)
- **Depends on**: Deploy to Production
- **Trigger**: Only if production deploy fails
- **Purpose**: Automatically revert to previous working version
- **Steps**:
  - Get previous task definition revision
  - Update ECS service to use previous revision
  - Force new deployment
  - Wait for service stability
  - Print service events if rollback fails

### 8. Post-deploy Notification
- **Depends on**: Deploy to Production
- **Trigger**: Always (success or failure)
- **Purpose**: Log deployment status
- **Steps**:
  - Check production deploy result
  - Log success or failure message

---

## How Stages Connect

```
Validate → Test → Security → Build → Deploy-Staging → Deploy-Production → Post-deploy
                                    ↓ (on failure)
                                  Rollback
```

- **Validate** must pass before **Test**
- **Test** must pass before **Security**
- **Validate**, **Test**, and **Security** must all pass before **Build**
- **Build** must pass before **Deploy-Staging**
- **Deploy-Staging** must pass before **Deploy-Production**
- **Rollback** runs only if **Deploy-Production** fails
- **Post-deploy** always runs after **Deploy-Production**

## Key Behaviors

- **Concurrency**: Cancels in-progress runs for the same branch to avoid conflicts
- **Deployment trigger**: Only on push to `main` or manual workflow dispatch (not on PRs)
- **Image tagging**: Uses commit SHA for immutable, traceable deployments
- **Security gates**: Pipeline stops if HIGH/CRITICAL vulnerabilities are found
- **Auto-rollback**: Production failures trigger automatic rollback to previous revision

### Required GitHub Secrets

Auto-provisioned by this pipeline:
- [x] `AWS_DEPLOY_ROLE_ARN`
- [x] `AWS_REGION`
- [x] `CONTAINER_NAME`
- [x] `ECR_REPOSITORY_URL`
- [x] `ECS_CLUSTER_NAME`
- [x] `ECS_SERVICE_NAME`
- [x] `ECS_TASK_FAMILY`
