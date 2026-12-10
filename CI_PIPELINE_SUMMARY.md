# CI/CD Pipeline Walkthrough

This document explains the CI/CD pipeline for developers, covering each job, its purpose, and how stages connect.

## Prerequisites

Before the pipeline can run successfully, the following must be in place:

### Runtime & Tooling
- **GitHub Actions runner**: `ubuntu-latest`
- **Docker**: Required for building and running containers
- **Python 3**: Required for type checking and security tools (mypy, semgrep, ruff)
- **AWS CLI**: Required for ECS deployment commands
- **jq**: Required for task definition manipulation

### Docker Image
- **Base image**: `nginx:1.27.4-alpine`
- **Exposed port**: 80
- **Entrypoint**: `CMD ["nginx", "-g", "daemon off;"]`
- **Environment variable**: `NGINX_PORT`

### Required Secrets (GitHub Secrets)
| Secret | Purpose |
|--------|---------|
| `ECR_REPOSITORY_URL` | Amazon ECR repository URL for pushing/pulling images |
| `AWS_DEPLOY_ROLE_ARN` | IAM role ARN for AWS credential configuration |
| `ECS_TASK_FAMILY` | ECS task definition family name |
| `ECS_SERVICE_NAME` | ECS service name to deploy |
| `ECS_CLUSTER_NAME` | ECS cluster name |
| `CONTAINER_NAME` | Container name in the task definition |

### Environment Variables (defined in workflow)
- `AWS_REGION`: `us-east-1`
- `IMAGE_TAG`: GitHub commit SHA
- `HOST_PORT`: `80`
- `CONTAINER_PORT`: `80`

### AWS Permissions
- IAM role must have permissions for:
  - ECR: `ecr:GetAuthorizationToken`, `ecr:BatchCheckLayerAvailability`, `ecr:GetDownloadUrlForLayer`, `ecr:BatchGetImage`, `ecr:PutImage`
  - ECS: `ecs:DescribeServices`, `ecs:DescribeTaskDefinition`, `ecs:UpdateService`, `ecs:Wait`

## Pipeline Overview

The pipeline runs on push to `main` or manual dispatch (`workflow_dispatch`). Pull requests trigger validation, testing, and security scanning but skip build/deploy stages.

```
┌──────────┐     ┌──────┐     ┌──────────┐
│ validate │────▶│ test │────▶│ security │
└──────────┘     └──────┘     └──────────┘
                    │
                    ▼
                 ┌───────┐
                 │ build │
                 └───────┘
                    │
                    ▼
              ┌────────────┐
              │ deploy-    │
              │ staging    │
              └────────────┘
                    │
                    ▼
             ┌─────────────┐
             │ deploy-     │
             │ production  │
             └─────────────┘
                    │
                    ▼
             ┌─────────────┐
             │ post-deploy │
             └─────────────┘
```

## Job Details

### 1. Validate (lint & type-check)

**Purpose**: Ensure code quality before proceeding.

- **Hadolint**: Lints the Dockerfile with `--failure-threshold error` — any error-level issue fails the job
- **mypy**: Runs type checking if `pyproject.toml` or `requirements.txt` exists. Note: uses `|| true` so type errors won't fail the pipeline
- **Skipped when**: Running locally with `act` (env `ACT=true`)

### 2. Test (unit, integration, coverage)

**Purpose**: Verify the application works correctly.

- **Build test image**: Builds the Docker image and loads it locally
- **Unit test**: Runs the container on port 80 and performs health checks with curl (10 retries, 2s apart)
- **Integration test**: Executes a placeholder command inside the container — **needs real test command**
- **Coverage**: Generates a placeholder coverage report and uploads it as an artifact

### 3. Security (SAST, deps, secrets)

**Purpose**: Identify security vulnerabilities before deployment.

- **Trivy**: Filesystem scan for HIGH/CRITICAL vulnerabilities (fails if found)
- **TruffleHog**: Scans for verified secrets in the repository
- **Semgrep**: Runs SAST with auto configuration
- **Ruff**: Installed but not executed (potential gap)

### 4. Build (push & scan image)

**Purpose**: Build production image and push to ECR.

- **Triggers**: Only on push to `main` or manual dispatch
- **AWS auth**: Assumes IAM role and logs into ECR
- **Build & push**: Pushes image with SHA tag and `latest` tag
- **Image scan**: Trivy scans the built image for HIGH/CRITICAL vulnerabilities
- **Artifacts**: Uploads reports and dist files (if present)

### 5. Deploy to Staging

**Purpose**: Deploy to staging environment for validation.

- **Triggers**: After successful build
- **Process**: Downloads current task definition, renders with new image, deploys to ECS
- **Verification**: Waits for service stability
- **Capacity**: Ensures desired count is 1

### 6. Deploy to Production

**Purpose**: Deploy to production environment.

- **Triggers**: After successful staging deployment
- **Process**: Same as staging deployment
- **Environment**: Uses `production` environment (may have approval gates configured in GitHub)

### 7. Rollback (on production failure)

**Purpose**: Automatically rollback if production deployment fails.

- **Triggers**: Only when `deploy-production` fails
- **Process**: Calculates previous task definition revision, rolls back ECS service
- **Verification**: Waits for service stability

### 8. Post-deploy Notification

**Purpose**: Report deployment status.

- **Triggers**: Always runs after deploy-production and rollback
- **Output**: Prints deployment status and workflow URL

## Key Considerations

1. **Concurrency**: Pipeline cancels in-progress runs for the same branch/ref
2. **Permissions**: Uses OIDC (`id-token: write`) for AWS authentication
3. **Caching**: Docker layer caching across jobs using Buildx cache
4. **Placeholder commands**: Integration test and coverage are placeholders — replace with real implementations
5. **Type check non-blocking**: mypy failures won't block the pipeline
6. **Rollback scope**: Only triggers on production failure, not staging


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
