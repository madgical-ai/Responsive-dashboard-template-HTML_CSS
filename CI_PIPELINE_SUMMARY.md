# CI/CD Pipeline Walkthrough

This document explains the CI/CD pipeline defined in `.github/workflows/ci-cd.yml`. It automates the process from code validation to production deployment on AWS ECS.

## Prerequisites

Before this pipeline can run successfully, the following must be in place:

- **Runtime & Tools**: The pipeline runs on `ubuntu-latest` GitHub-hosted runners. It uses Docker, AWS CLI, and `jq` (installed by default on GitHub runners).
- **Docker Base Image**: The application uses `nginx:1.27.4-alpine` as the base image. Ensure this image is accessible (publicly available).
- **Exposed Ports**: The container exposes port `80`. The workflow maps host port `80` to container port `80` during tests and expects the service to respond on `http://localhost:80`.
- **Environment Variables**: The workflow sets `IMAGE_TAG` (Git SHA), `AWS_REGION` (us-east-1), `HOST_PORT` (80), and `CONTAINER_PORT` (80). The Dockerfile expects an `NGINX_PORT` environment variable (likely set to 80).
- **Required Secrets** (must be configured in GitHub repository or environment):
  - `AWS_DEPLOY_ROLE_ARN`: IAM role ARN for AWS credentials (OIDC).
  - `ECR_REPOSITORY_URL`: ECR repository URL for pushing/pulling images.
  - `ECS_TASK_FAMILY`: ECS task definition family name.
  - `ECS_SERVICE_NAME`: ECS service name.
  - `ECS_CLUSTER_NAME`: ECS cluster name.
  - `CONTAINER_NAME`: Name of the container in the task definition.
- **AWS Permissions**: The IAM role assumed must have permissions for ECR (push/pull), ECS (describe, update, deploy), and CloudWatch (for logs).
- **Build Args**: None explicitly defined in the workflow, but the Dockerfile may require build-time arguments; ensure they are provided if needed.

## Pipeline Stages

The pipeline runs on pushes to `main` and pull requests targeting `main`. It uses concurrency to cancel in-progress runs for the same branch/ref.

### 1. Validate
- **Purpose**: Static analysis and type checking.
- **Steps**:
  - Checkout code.
  - Run Hadolint on the Dockerfile to catch Dockerfile best-practice violations.
  - Run a placeholder type check (currently just echoes).
- **Why**: Early feedback on code quality and Dockerfile issues before expensive tests.

### 2. Test
- **Purpose**: Build the image and run basic tests.
- **Steps**:
  - Build the Docker image tagged with the Git SHA.
  - Run the container in detached mode, map port 80, and perform an HTTP health check with `curl`.
  - Placeholder steps for integration tests and coverage (currently just echoes).
  - Upload test artifacts (reports, dist) if present.
- **Why**: Ensures the image builds and the service starts correctly.

### 3. Security
- **Purpose**: Scan for vulnerabilities and secrets.
- **Steps**:
  - Run Trivy to scan the filesystem for HIGH/CRITICAL vulnerabilities in dependencies.
  - Run TruffleHog to scan the Git history for secrets (only verified secrets, fails on any).
  - Run Semgrep for static code analysis.
  - Upload security reports.
- **Why**: Catch security issues before deployment.

### 4. Build
- **Purpose**: Build and push the Docker image to ECR, then scan the image.
- **Steps**:
  - Configure AWS credentials via OIDC.
  - Log in to Amazon ECR.
  - Build and push the image with tags: `:latest` and `:<SHA>`.
  - Run Trivy on the pushed image; fail if HIGH/CRITICAL vulnerabilities are found.
  - Upload build artifacts.
- **Why**: Produces a deployable image and ensures it passes security gates.

### 5. Deploy to Staging
- **Purpose**: Deploy the image to the staging ECS service.
- **Steps**:
  - Configure AWS credentials and log in to ECR.
  - Fetch the current task definition, render it with the new image, and deploy to ECS.
  - Wait for service stability and verify running count matches desired count.
- **Why**: Validate the deployment in a staging environment before production.

### 6. Deploy to Production
- **Purpose**: Deploy the image to the production ECS service.
- **Steps**: Same as staging, but with the production environment (which may have manual approval gates).
- **Why**: Promote the release to production after staging success.

### 7. Rollback (on failure)
- **Purpose**: Automatically rollback production if the deployment fails.
- **Steps**:
  - Get the previous task definition revision and update the service to use it.
  - Wait for service stability.
  - If no previous revision exists, fail with an error.
- **Why**: Minimize downtime by reverting to the last known good state.

### 8. Post-deploy Notification
- **Purpose**: Log workflow status and commit info.
- **Steps**: Echoes workflow details and status.
- **Why**: Provides a final log entry for auditing.

## How Stages Connect

- `validate` → `test` → `security` → `build` → `deploy-staging` → `deploy-production` → `post-deploy`
- `deploy-production` failure triggers `rollback`.
- `build` and deploy jobs only run on pushes (not PRs) to avoid deploying on pull requests.
- The `post-deploy` job runs always, even if previous steps fail.

## Notes
- Several test and coverage steps are placeholders and should be replaced with real implementations.
- The pipeline assumes the application is a simple web service on port 80; adjust if needed.
- Security scans may fail the build if critical issues are found; ensure they are addressed.
- The rollback only goes back one revision; consider enhancing for multi-step rollback if needed.

### Required GitHub Secrets

Auto-provisioned by this pipeline:
- [x] `AWS_DEPLOY_ROLE_ARN`
- [x] `AWS_REGION`
- [x] `CONTAINER_NAME`
- [x] `ECR_REPOSITORY_URL`
- [x] `ECS_CLUSTER_NAME`
- [x] `ECS_SERVICE_NAME`
- [x] `ECS_TASK_FAMILY`
