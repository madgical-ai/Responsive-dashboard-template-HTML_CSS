# CI/CD Pipeline Walkthrough

This document explains the CI/CD pipeline defined in `.github/workflows/ci.yml`. It runs on pushes to `main`, pull requests targeting `main`, and manual `workflow_dispatch` triggers.

## Prerequisites

Before this pipeline can run successfully, the following must be in place:

- **Runtime**: Docker (for building and running containers) and `docker compose` (if used locally).
- **Base Image**: `nginxinc/nginx-unprivileged:1.27.4-alpine` (pulled from Docker Hub).
- **Exposed Port**: The container listens on port `3001` (used for health checks).
- **Environment Variables**: `NGINX_PORT` (set in the container, default likely 3001).
- **System Packages**: None required beyond the base image; the pipeline installs security tools (semgrep, trufflehog, trivy) on the runner.
- **Secrets** (must be configured in GitHub repository secrets):
  - `AWS_DEPLOY_ROLE_ARN` – IAM role ARN for AWS credentials.
  - `ECR_REPOSITORY_URL` – ECR repository URL (e.g., `123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp`).
  - `ECS_TASK_FAMILY` – ECS task definition family name.
  - `ECS_SERVICE_NAME` – ECS service name.
  - `ECS_CLUSTER_NAME` – ECS cluster name.
  - `CONTAINER_NAME` – Container name in the task definition.
- **AWS Region**: `us-east-1` (set as env var `AWS_REGION`).
- **Build Args**: None defined in the Dockerfile context.

## Pipeline Stages

### 1. Validate (lint & type-check)
- **Runs on**: push, PR, manual.
- **Purpose**: Ensure code quality and Dockerfile best practices.
- **Steps**:
  - Checkout code.
  - Run Hadolint on the Dockerfile (skipped if `ACT` env var is set, e.g., local testing).
  - Placeholder for type checking (currently just echoes).
  - Uploads artifacts (reports, dist) for later inspection.

### 2. Test (unit, integration, coverage)
- **Runs on**: push, PR, manual.
- **Purpose**: Verify the application works as expected.
- **Steps**:
  - Checkout code.
  - Build the Docker image.
  - Run the container and wait for it to respond on port 3001 (up to 60 seconds).
  - Placeholder for integration tests and coverage (echo only).
  - Uploads artifacts.

### 3. Security scan (SAST, deps, secrets)
- **Runs on**: push, PR, manual.
- **Purpose**: Identify vulnerabilities and secrets.
- **Steps**:
  - Install security tools (semgrep, trufflehog, trivy).
  - Run Trivy filesystem scan for HIGH/CRITICAL vulnerabilities (fails if found).
  - Run TruffleHog for verified secrets (skipped if `ACT` is set).
  - Run Semgrep with auto config (fails on errors).

### 4. Build, push & scan image
- **Runs on**: push, manual (not on PRs).
- **Depends on**: validate, test, security.
- **Purpose**: Build and push the Docker image to ECR, then scan it.
- **Steps**:
  - Configure AWS credentials using OIDC.
  - Log in to ECR.
  - Build and push image with tags: commit SHA and `latest`.
  - Run Trivy image scan for HIGH/CRITICAL (fails if found).
  - Uploads artifacts.

### 5. Deploy to staging
- **Runs on**: push, manual.
- **Depends on**: build.
- **Environment**: `staging` (requires approval if configured).
- **Purpose**: Deploy the image to the staging ECS service.
- **Steps**:
  - Configure AWS credentials and log in to ECR.
  - Download the current task definition, render it with the new image, and deploy to ECS.
  - Wait for service stability.
  - Run a smoke test against the staging ALB URL.

### 6. Deploy to production
- **Runs on**: push, manual.
- **Depends on**: deploy-staging.
- **Environment**: `production` (requires approval if configured).
- **Purpose**: Deploy the image to the production ECS service.
- **Steps**: Similar to staging: render task definition, deploy, wait for stability, and run smoke test.

### 7. Rollback on production deploy failure
- **Runs on**: only if `deploy-production` fails.
- **Purpose**: Automatically roll back the production service to the previous task definition.
- **Steps**:
  - Get the previous task definition from the service.
  - Update the service to use that task definition and force a new deployment.
  - Wait for service stability.

### 8. Post-deploy notification
- **Runs on**: always after `deploy-production` (success or failure).
- **Purpose**: Placeholder for sending notifications (e.g., Slack, email).
- **Steps**: Echoes a message.

## How Stages Connect

The pipeline is sequential: validation and testing run in parallel, then security scanning. Only after all three pass does the build job run. The build job pushes the image, and then deployment proceeds to staging, then production. If production deployment fails, the rollback job runs automatically. Finally, the post-deploy job runs regardless of outcome.

## Notes
- **Concurrency**: The workflow cancels in-progress runs for the same branch/ref to avoid overlapping deployments.
- **Permissions**: The workflow requests `id-token: write` for OIDC authentication and `contents: read`.
- **Artifacts**: Each job uploads `reports/**` and `dist/**` if they exist (warns if not).
- **Placeholder Steps**: Several steps are placeholders (type_check, integration_test, coverage, post_deploy) and should be implemented with real commands.
- **Smoke Test URL**: The ALB URL is hardcoded; ensure it matches the environment.

## Local Development

To run parts of the pipeline locally, set the `ACT` environment variable to `true` to skip steps that require external services (e.g., Hadolint, TruffleHog). Use `act` to simulate GitHub Actions locally.

For more details, see the workflow file `.github/workflows/ci.yml`.

### Required GitHub Secrets

Auto-provisioned by this pipeline:
- [x] `AWS_DEPLOY_ROLE_ARN`
- [x] `AWS_REGION`
- [x] `CONTAINER_NAME`
- [x] `ECR_REPOSITORY_URL`
- [x] `ECS_CLUSTER_NAME`
- [x] `ECS_SERVICE_NAME`
- [x] `ECS_TASK_FAMILY`
