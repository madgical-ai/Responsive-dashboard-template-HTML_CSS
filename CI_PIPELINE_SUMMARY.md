# CI Pipeline Walkthrough

This document explains the CI pipeline defined in `.github/workflows/ci.yml`. It runs on pushes to `main`, pull requests targeting `main`, and manual dispatch.

## Prerequisites

Before CI can run successfully, the following must be in place:

- **Runtime**: The pipeline uses `ubuntu-latest` GitHub-hosted runners. No specific runtime is required on the runner.
- **Docker**: Docker is available on the runner (pre-installed).
- **Dockerfile**: A `Dockerfile` must exist at the repository root. It uses `nginx:1.27.4-alpine` as the base image.
- **Ports**: The container exposes port 80. The test job maps host port 80 to container port 80.
- **Environment Variables**: The Dockerfile expects `NGINX_PORT` (defaults to 80). The pipeline sets `HOST_PORT` and `CONTAINER_PORT` to 80.
- **Secrets**: `GITHUB_TOKEN` is used for GHCR login. Ensure the repository has `packages: write` permission (the job sets it).
- **Tools**: The security job installs `ruff`, `semgrep`, `trivy`, and `trufflehog` at runtime. No pre-installation needed.
- **Network**: The runner must have internet access to pull base images, install tools, and push to GHCR.

## Pipeline Stages

### 1. Validate (lint & type-check)
- **Purpose**: Catch Dockerfile issues and placeholder type-check.
- **Steps**:
  - Checkout code.
  - Run Hadolint on the Dockerfile with `--failure-threshold error`. This fails the build if any lint error is found.
  - Run a placeholder `type_check` step (currently just echoes).
- **Why**: Ensures the Dockerfile is clean before building.

### 2. Test (unit, integration, coverage)
- **Depends on**: `validate`
- **Purpose**: Verify the image builds and runs correctly.
- **Steps**:
  - Checkout code.
  - Set up Docker Buildx.
  - Build the image with `docker build -t test-app:test .`.
  - Run the container in detached mode, map port 80, wait 2 seconds, then curl `http://localhost:80` to verify it responds. If curl fails, the job fails.
  - Run placeholder `integration_test` and `coverage` steps.
  - Upload test artifacts (coverage/ and test-results/) even if the job fails.
- **Why**: Confirms the container starts and serves traffic before pushing.

### 3. Security (SAST, deps, secrets)
- **Purpose**: Scan for vulnerabilities and secrets.
- **Steps**:
  - Checkout code.
  - Install tools: `ruff`, `semgrep`, `trivy`, `trufflehog`.
  - Run Trivy filesystem scan for HIGH/CRITICAL vulnerabilities.
  - Run TruffleHog to detect verified secrets (fails if any found).
  - Run Semgrep with auto config for code scanning.
- **Why**: Ensures code and dependencies are secure before building.

### 4. Build, push & scan image
- **Depends on**: `validate`, `test`, `security`
- **Runs only on**: push to `main` or manual dispatch (not on PRs).
- **Purpose**: Build the production image, push to GHCR, and scan it.
- **Steps**:
  - Checkout code.
  - Set up Docker Buildx.
  - Log in to GHCR using `GITHUB_TOKEN`.
  - Normalize the image repository name (lowercase).
  - Build and push the image with tags: `ghcr.io/<owner>/<repo>:<sha>` and `:latest`.
  - Run Trivy image scan on the pushed image.
  - Run placeholder `push_image` step.
  - Upload build logs (from /tmp/*.log) even if the job fails.
- **Why**: Publishes the image for deployment and ensures the final artifact is clean.

## How Stages Connect

The pipeline is sequential: `validate` → `test` → `security` → `build`. Each stage must pass before the next runs. The build stage only runs on pushes to `main` or manual dispatch, not on pull requests, to avoid publishing untested code.

## Notes
- Several steps are placeholders and need to be replaced with real commands (e.g., type-check, integration tests, coverage, push_image).
- The test job uses host port 80; ensure no conflicts on the runner.
- Artifacts are uploaded for debugging but may be empty if placeholder steps don't generate files.

### Required GitHub Secrets

Auto-provisioned by this pipeline:
- [x] `AWS_DEPLOY_ROLE_ARN`
