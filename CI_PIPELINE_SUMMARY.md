# CI/CD Pipeline Walkthrough

This document explains the CI/CD pipeline for developers. The pipeline runs on every push to `main` and on pull requests targeting `main`. It validates, tests, scans, builds, and deploys the application to AWS ECS.

## Prerequisites

Before the pipeline can run successfully, the following must be in place:

### Runtime & Base Image
- **Base Image**: `nginx:1.27.4-alpine` (from Dockerfile)
- **Exposed Port**: `80` (container port)
- **Entrypoint**: `CMD ["nginx", "-g", "daemon off;"]`
- **Environment Variable**: `NGINX_PORT` (set in Dockerfile)

### GitHub Secrets (Required)
| Secret | Purpose |
|--------|---------|
| `AWS_REGION` | AWS region for ECR and ECS operations |
| `AWS_DEPLOY_ROLE_ARN` | IAM role ARN for AWS credential configuration |
| `ECR_REPOSITORY_URL` | ECR repository URL for pushing/pulling images |
| `ECS_TASK_FAMILY` | ECS task definition family name |
| `ECS_SERVICE_NAME` | ECS service name to deploy |
| `ECS_CLUSTER_NAME` | ECS cluster name |
| `CONTAINER_NAME` | Container name in the ECS task definition |

### AWS Permissions
- The IAM role (`AWS_DEPLOY_ROLE_ARN`) must have permissions for:
  - ECR: `ecr:GetAuthorizationToken`, `ecr:BatchCheckLayerAvailability`, `ecr:GetDownloadUrlForLayer`, `ecr:BatchGetImage`, `ecr:PutImage`, `ecr:InitiateLayerUpload`, `ecr:UploadLayerPart`, `ecr:CompleteLayerUpload`
  - ECS: `ecs:DescribeTaskDefinition`, `ecs:RegisterTaskDefinition`, `ecs:UpdateService`, `ecs:DescribeServices`
  - STS: `sts:AssumeRole`

### System Dependencies (on runner)
- Docker (for building and running containers)
- `curl` (for health checks in test job)
- `jq` (for task definition manipulation in deploy jobs)
- `pip` (for installing Semgrep in security job)

### Repository Structure
- `Dockerfile` at repository root
- `reports/` and `dist/` directories (optional, for artifact upload)

## Pipeline Stages

### 1. Validate (lint & type-check)
**Runs on**: All triggers (push, PR, manual)

This job ensures code quality:
- **Hadolint**: Lints the Dockerfile with `--failure-threshold error` — fails on any error-level issue
- **Type check**: Placeholder step (currently just echoes "Executing type_check")

### 2. Test (unit, integration, coverage)
**Runs on**: All triggers

This job validates application behavior:
- **Build test image**: Builds the Docker image locally (lowercased image name)
- **Unit test**: Runs the container in detached mode, waits 2 seconds, then curls `http://localhost:80` — fails if the container doesn't respond
- **Integration test**: Placeholder step
- **Coverage**: Placeholder step (skipped when running with `ACT`)
- **Upload artifacts**: Uploads `reports/**` and `dist/**` as artifacts (warns if not found)

### 3. Security (SAST, deps, secrets)
**Runs on**: All triggers

This job scans for vulnerabilities:
- **Dependency scan (Trivy)**: Filesystem scan for HIGH/CRITICAL vulnerabilities — fails if any found
- **Secret scan (Gitleaks)**: Detects secrets in the repository
- **Code scan (Semgrep)**: Installs Semgrep via pip and runs `semgrep --config=auto .` for SAST

### 4. Build (push & scan image)
**Runs on**: Push to `main` only (after validate, test, security pass)

This job builds and publishes the Docker image:
- **Configure AWS credentials**: Assumes the deploy role
- **Login to ECR**: Authenticates with Amazon ECR
- **Build & push**: Uses Docker Buildx with GitHub Actions cache; pushes both `:${sha}` and `:latest` tags
- **Image scan**: Runs Trivy on the pushed image — fails on HIGH/CRITICAL
- **Upload artifacts**: Uploads reports and dist

### 5. Deploy to staging
**Runs on**: Push to `main` only (after build succeeds)

Deploys to the staging environment:
- **Download task definition**: Fetches current ECS task definition
- **Render task definition**: Updates the container image to the new tag
- **Deploy**: Updates the ECS service and waits for stability
- **Health check & smoke test**: Placeholder steps

### 6. Deploy to production
**Runs on**: Push to `main` only (after staging deploy succeeds)

Deploys to the production environment (same process as staging):
- Downloads, renders, and deploys the task definition
- Waits for service stability
- Runs health check and smoke test (placeholders)

### 7. Rollback (on failure)
**Runs on**: Only if production deployment fails

Automatically triggers `force-new-deployment` on the ECS service to attempt recovery. Note: This does NOT revert to a previous image — it just forces a new deployment with the current (failed) image.

### 8. Post-deploy notification
**Runs on**: Always (after production deploy or rollback)

Placeholder step for notifications or post-deployment tasks.

## How Stages Connect

```
[Validate] → [Test] → [Security] → [Build] → [Deploy-Staging] → [Deploy-Production] → [Post-Deploy]
                                                              ↓ (on failure)
                                                          [Rollback]
```

- **Validate, Test, Security** run in parallel (no dependencies between them)
- **Build** waits for all three to pass
- **Deploy-Staging** waits for Build
- **Deploy-Production** waits for Deploy-Staging
- **Rollback** triggers only if Deploy-Production fails
- **Post-Deploy** always runs after Deploy-Production or Rollback

## Important Notes

- **Concurrency**: Only one pipeline runs per branch/PR at a time — new runs cancel in-progress ones
- **PRs do not deploy**: Deployment jobs only run on push to `main`
- **Placeholder steps**: Several steps (type check, integration test, coverage, health checks, smoke tests, post-deploy) are stubs that need real implementations
- **Artifacts**: Uploaded from `reports/**` and `dist/**` — these directories may not exist yet, which is fine (warns only)

### Required GitHub Secrets

Auto-provisioned by this pipeline:
- [x] `AWS_DEPLOY_ROLE_ARN`
- [x] `AWS_REGION`
- [x] `CONTAINER_NAME`
- [x] `ECS_CLUSTER_NAME`
- [x] `ECS_SERVICE_NAME`
- [x] `ECS_TASK_FAMILY`

Unresolved / failed to provision (add manually in GitHub before merging):
- [ ] `ECR_REPOSITORY_URL`
