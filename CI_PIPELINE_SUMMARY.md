# CI/CD Pipeline Walkthrough

This document explains the CI/CD pipeline defined in `.github/workflows/ci.yml`. It covers validation, testing, security scanning, building, and deployment to staging and production.

## Prerequisites

Before CI can run successfully, the following must be in place:

- **Runtime**: Docker (on GitHub runners and target EC2 instances).
- **Base image**: `nginx:1.27.4-alpine` (pulled during build).
- **Exposed port**: `80` (container and host).
- **Health check path**: `/health` (must be served by the app).
- **Environment variables** (set in workflow):
  - `REGISTRY=ghcr.io`
  - `IMAGE_TAG` (auto-set to commit SHA)
  - `AWS_REGION=us-east-1`
  - `HOST_PORT=80`
  - `CONTAINER_PORT=80`
  - `HEALTHCHECK_PATH=/health`
- **Secrets** (must be configured in GitHub):
  - `AWS_DEPLOY_ROLE_ARN` – IAM role for AWS credentials.
  - `EC2_INSTANCE_ID` – ID of the EC2 instance for deployment.
  - `GHCR_USER` (optional) – GHCR username; defaults to `github.actor`.
  - `GHCR_TOKEN` (optional) – GHCR token; defaults to `GITHUB_TOKEN`.
- **Permissions**: The workflow requests `packages: write` for GHCR push, `id-token: write` for AWS OIDC, and `contents: read`.
- **System packages on EC2**: Docker (installed automatically if missing) and `curl`/`wget` for health checks.

## Pipeline Stages

### 1. Validate (lint & type-check)
- **Runs on**: push, pull_request, workflow_dispatch.
- **Steps**:
  - Checkout code.
  - Run Hadolint on the Dockerfile with `--failure-threshold error`.
  - Placeholder type-check (currently just echoes).
- **Purpose**: Catch Dockerfile issues early.

### 2. Test (unit, integration, coverage)
- **Runs on**: push, pull_request, workflow_dispatch.
- **Steps**:
  - Build the Docker image (`test-app-image`).
  - Run the container and perform a basic HTTP check on port 80.
  - Placeholder integration test and coverage steps.
  - Upload artifacts (reports, dist) if present.
- **Purpose**: Verify the app starts and responds.

### 3. Security scan (SAST, deps, secrets)
- **Runs on**: push, pull_request, workflow_dispatch.
- **Steps**:
  - Install `ruff`, `semgrep` via pip.
  - Run Trivy filesystem scan for HIGH/CRITICAL vulnerabilities.
  - Run TruffleHog for verified secrets.
  - Run Semgrep with auto config.
- **Purpose**: Identify security issues before deployment.

### 4. Build, push & scan image
- **Runs on**: push, workflow_dispatch (not on PRs).
- **Depends on**: validate, test, security.
- **Steps**:
  - Set up Docker Buildx.
  - Log in to GHCR.
  - Build and push image with tags: `sha-<commit>` and `latest`.
  - Run Trivy image scan for HIGH/CRITICAL.
  - Upload artifacts.
- **Purpose**: Create a deployable image and ensure it's clean.

### 5. Deploy to staging
- **Runs on**: push, workflow_dispatch.
- **Depends on**: build, test, security.
- **Environment**: `staging`.
- **Steps**:
  - Configure AWS credentials via OIDC.
  - Send SSM command to EC2 to pull and run the new image (with health check inside container).
  - Perform external health check on `http://<instance-ip>:80/health`.
  - Upload artifacts.
- **Purpose**: Deploy to staging and verify it's healthy.

### 6. Deploy to production
- **Runs on**: push, workflow_dispatch.
- **Depends on**: deploy-staging.
- **Environment**: `production`.
- **Steps**: Same as staging deploy, but to production instance.
- **Purpose**: Deploy to production after staging passes.

### 7. Rollback on production deploy failure
- **Runs on**: only if `deploy-production` fails.
- **Steps**:
  - Determine previous commit SHA (`HEAD~1`).
  - Pull the previous image and restart the container.
- **Purpose**: Automatically revert to the last known good image.

### 8. Post-deploy notification
- **Runs on**: always after `deploy-production` (success or failure).
- **Steps**:
  - Check container status via SSM.
- **Purpose**: Provide visibility into the deployed container state.

## How Stages Connect

- **PRs**: Only validate, test, and security run (no build/deploy).
- **Push to main**: All stages run sequentially: validate → test → security → build → deploy-staging → deploy-production → post-deploy. If production fails, rollback runs.
- **Manual trigger**: Same as push, but can be run anytime.

## Notes
- The pipeline uses `concurrency` to cancel in-progress runs for the same branch.
- Some test/coverage steps are placeholders; they should be replaced with real commands.
- The rollback assumes the previous commit's image exists in GHCR; ensure images are retained.

### Required GitHub Secrets

Auto-provisioned by this pipeline:
- [x] `AWS_DEPLOY_ROLE_ARN`
- [x] `AWS_REGION`
- [x] `DEPLOYMENT_NAME`
- [x] `EC2_INSTANCE_ID`
- [x] `GHCR_TOKEN`
- [x] `GHCR_USER`
