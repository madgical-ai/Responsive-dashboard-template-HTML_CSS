# CI/CD Pipeline Walkthrough

This document explains the GitHub Actions workflow that runs on every push to `main` and on pull requests targeting `main`. The pipeline validates, tests, secures, builds, and deploys the application to AWS ECS.

## Prerequisites

Before this pipeline can run successfully, the following must be in place:

### Runtime & Base Image
- **Base Image**: `nginx:1.27.4-alpine` (from the Dockerfile)
- **Exposed Port**: `80`
- **Entrypoint**: `CMD ["nginx", "-g", "daemon off;"]`
- **Environment Variable**: `NGINX_PORT` (set in the container)

### Required Secrets (GitHub Secrets)
- `AWS_DEPLOY_ROLE_ARN` – IAM role ARN for AWS deployment (must have ECS permissions)
- `ECS_TASK_FAMILY` – Name of the ECS task definition family
- `ECS_SERVICE_NAME` – Name of the ECS service to update
- `ECS_CLUSTER_NAME` – Name of the ECS cluster
- `CONTAINER_NAME` – Name of the container in the task definition

### Environment Variables (set in workflow)
- `IMAGE_TAG` – Set to the GitHub SHA (commit hash)
- `AWS_REGION` – Set to `us-east-1`
- `HOST_PORT` – Set to `80`
- `CONTAINER_PORT` – Set to `80`
- `IMAGE_REPO` – Set to the GitHub repository name

### Permissions
- **Repository**: `contents: read`, `id-token: write`, `packages: write`
- **GHCR**: The workflow logs in with `GITHUB_TOKEN` and pushes images to `ghcr.io`

### System Tools (installed during the security job)
- `pip` (for installing Python tools)
- `curl` (for downloading Trivy and TruffleHog)
- `jq` (for JSON processing in deployment steps)

### AWS Resources
- ECS cluster and service must already exist
- Task definition must exist (the workflow downloads and updates it)
- IAM role must allow ECS service updates and task definition registration

---

## Pipeline Stages

### 1. Validate (lint & type-check)

**Purpose**: Ensure code quality and Dockerfile correctness before proceeding.

- **Checkout**: Clones the repository.
- **Hadolint**: Runs `hadolint/hadolint` against the Dockerfile to catch common Dockerfile issues.
- **Type check**: Placeholder step that echoes "Executing type_check" – replace with your actual type checker (e.g., `tsc`, `mypy`).

### 2. Test (unit, integration, coverage)

**Purpose**: Verify the application works correctly.

- **Build test image**: Builds the Docker image with the current SHA as tag.
- **Unit test**: Starts the container on port 80 and checks that it responds to HTTP requests with `curl -f`.
- **Integration test**: Placeholder step – replace with your integration test suite.
- **Coverage**: Placeholder step – replace with your coverage tool (e.g., `pytest --cov`, `jest --coverage`).
- **Upload artifacts**: Saves `coverage/` and `test-results/` directories as artifacts (ignored if not found).

### 3. Security (SAST, deps, secrets)

**Purpose**: Identify vulnerabilities and secrets before deployment.

- **Install tools**: Installs `ruff`, `semgrep`, `trivy`, and `trufflehog`.
- **Dependency scan**: Runs `trivy fs` to scan the filesystem for HIGH/CRITICAL vulnerabilities in dependencies.
- **Secret scan**: Runs `trufflehog` to detect verified secrets in the git history (only on the latest commit).
- **Code scan**: Runs `semgrep --config=auto` for static analysis.

### 4. Build (build, push & scan image)

**Purpose**: Create and publish the production image.

- **Runs only on**: `push` to `main` or `workflow_dispatch` (not on PRs).
- **Buildx**: Sets up Docker Buildx for multi-platform builds.
- **Login to GHCR**: Authenticates with `GITHUB_TOKEN`.
- **Build & push**: Builds the image and pushes it to `ghcr.io/<repo>:<sha>` and `ghcr.io/<repo>:latest`.
- **Image scan**: Runs Trivy against the built image with `exit-code: 1`, failing the job if HIGH/CRITICAL vulnerabilities are found.
- **Upload artifacts**: Saves `reports/` and `dist/` (if present).

### 5. Deploy to Staging

**Purpose**: Deploy the image to the staging environment for validation.

- **Runs only on**: `push` to `main` or `workflow_dispatch`.
- **AWS credentials**: Assumes the IAM role from `AWS_DEPLOY_ROLE_ARN`.
- **ECR login**: Authenticates with Amazon ECR (though the image is from GHCR, this may be for pulling base images).
- **Download task definition**: Fetches the current ECS task definition and strips metadata.
- **Render task definition**: Updates the container image to the new GHCR image.
- **Deploy to ECS**: Updates the ECS service and waits for stability.
- **Health check & smoke test**: Placeholder steps – replace with real health checks.

### 6. Deploy to Production

**Purpose**: Deploy the same image to production after staging succeeds.

- **Runs only on**: `push` to `main` or `workflow_dispatch`.
- **Same process as staging**: Downloads task definition, renders with new image, deploys to ECS.
- **Health check & smoke test**: Placeholder steps – replace with real checks.

### 7. Rollback (on production deploy failure)

**Purpose**: Recover from a failed production deployment.

- **Runs only if**: `deploy-production` fails.
- **Action**: Forces a new deployment on the ECS service. Note: This does not roll back to a previous image – it just restarts the current one. A proper rollback would require specifying a previous image tag.

### 8. Post-deploy (notification)

**Purpose**: Run after deployment completes (success or failure).

- **Runs always**: Uses `if: always()` so it runs even if deployment fails.
- **Placeholder**: Echoes "Executing post_deploy" – replace with notification logic (e.g., Slack, email).

---

## How Stages Connect

```
validate → test → security → build → deploy-staging → deploy-production → post-deploy
                                          ↓ (on failure)          ↓ (on failure)
                                          rollback               rollback
```

- **validate**, **test**, and **security** run in parallel after checkout.
- **build** waits for all three to succeed.
- **deploy-staging** runs after build succeeds.
- **deploy-production** runs after staging succeeds.
- **rollback** triggers if production deployment fails.
- **post-deploy** always runs after production deployment.

## Important Notes

- **PRs only run validate, test, and security** – builds and deployments are skipped on PRs.
- **Concurrency**: Only one run per branch/ref at a time; new runs cancel in-progress ones.
- **Placeholder steps**: Several steps (type_check, integration_test, coverage, health checks, smoke tests) are placeholders and must be replaced with real implementations.
- **Rollback is limited**: It forces a new deployment but does not revert to a previous image version.

### Required GitHub Secrets

Auto-provisioned by this pipeline:
- [x] `AWS_DEPLOY_ROLE_ARN`
- [x] `AWS_REGION`
- [x] `CONTAINER_NAME`
- [x] `ECR_REPOSITORY_URL`
- [x] `ECS_CLUSTER_NAME`
- [x] `ECS_SERVICE_NAME`
- [x] `ECS_TASK_FAMILY`
