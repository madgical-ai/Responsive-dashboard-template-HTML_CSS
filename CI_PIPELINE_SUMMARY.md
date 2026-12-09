# CI Pipeline Walkthrough

This document explains the CI pipeline defined in `.github/workflows/ci.yml`. It runs on pushes to `main`, pull requests targeting `main`, and manual triggers.

## Prerequisites

- **Runtime**: The pipeline runs on `ubuntu-latest` GitHub-hosted runners.
- **Docker**: Docker is required on the runner (pre-installed).
- **Base Image**: The Dockerfile uses `nginx:1.27.4-alpine`.
- **Exposed Ports**: The container exposes port `80`.
- **Environment Variables**:
  - `NGINX_PORT` (set in Dockerfile, default likely 80)
  - `REGISTRY` (set to `ghcr.io`)
  - `IMAGE_TAG` (set to commit SHA)
  - `HOST_PORT` and `CONTAINER_PORT` (both set to `80`)
- **Secrets**: `GITHUB_TOKEN` (automatically provided, needs `packages: write` permission).
- **System Packages**: None explicitly installed; but `pip` is used to install tools (trufflehog, semgrep).
- **Build Args**: None defined in the Dockerfile context.

## Pipeline Stages

### 1. Validate

- **Purpose**: Ensure code quality and Dockerfile correctness.
- **Steps**:
  - Checkout the repository.
  - Run Hadolint on the Dockerfile to catch lint issues (fails on errors).
  - Run a placeholder type check (currently just echoes a message).
- **Why**: Early feedback on syntax and style.

### 2. Test

- **Purpose**: Build and test the application.
- **Steps**:
  - Checkout the repository.
  - Build the Docker image using the Dockerfile.
  - Run the container in detached mode, map host port 80 to container port 80, and perform an HTTP health check with `curl`.
  - Run placeholder integration test and coverage steps.
  - Upload any artifacts (reports, dist) for later inspection.
- **Why**: Verify the image builds and the app responds correctly.

### 3. Security

- **Purpose**: Scan for vulnerabilities and secrets.
- **Steps**:
  - Checkout the repository.
  - Run Trivy filesystem scan for HIGH/CRITICAL vulnerabilities.
  - Install TruffleHog and run a secret scan (only verified secrets, fails on findings).
  - Install Semgrep and run a code scan with auto config.
- **Why**: Identify security issues before deployment.

### 4. Build (push only)

- **Purpose**: Build, push, and scan the final image.
- **Triggers**: Only on push to `main` or manual workflow dispatch.
- **Steps**:
  - Checkout the repository.
  - Set up Docker Buildx.
  - Log in to GHCR using `GITHUB_TOKEN`.
  - Normalize the image repository name to lowercase.
  - Build and push the image with two tags: commit SHA and `latest`.
  - Scan the pushed image with Trivy (fails on HIGH/CRITICAL).
  - Verify the image manifest exists.
  - Upload artifacts.
- **Why**: Deployable image is created and verified.

## How Stages Connect

- The **Build** job depends on **Validate**, **Test**, and **Security** all passing.
- The **Test** job builds the image locally, while **Build** pushes it to GHCR.
- Security scans run in parallel with test and validate, but Build waits for all to finish.

## Notes

- The pipeline uses concurrency control to cancel in-progress runs for the same branch/PR.
- Some steps are placeholders and should be replaced with real implementations.
- The `ACT` environment variable is used to skip certain steps when running locally with act.

For any questions, contact the DevOps team.

### Required GitHub Secrets

Auto-provisioned by this pipeline:
- [x] `AWS_DEPLOY_ROLE_ARN`
