# CI Pipeline Walkthrough

This document explains the CI pipeline defined in `.github/workflows/ci.yml`. It runs on pushes to `main`, pull requests targeting `main`, and manual triggers via `workflow_dispatch`.

## Prerequisites

Before CI can run successfully, the following must be in place:

- **Runtime**: GitHub Actions runner (`ubuntu-latest`)
- **Docker**: Docker must be available on the runner (pre-installed on GitHub-hosted runners)
- **Base Image**: `nginx:1.27.4-alpine` (pulled from Docker Hub during build)
- **Exposed Port**: `80` (container listens on port 80; host port 80 is used in tests)
- **Environment Variables**:
  - `NGINX_PORT` – set inside the container (defaults to 80 in the Dockerfile)
  - `REGISTRY` – set to `ghcr.io` in the workflow
  - `IMAGE_TAG` – set to the GitHub SHA
  - `HOST_PORT` / `CONTAINER_PORT` – both set to `80`
  - `IMAGE_REPO` – normalized to lowercase repository name
- **Secrets**:
  - `GITHUB_TOKEN` – automatically provided, used for GHCR login (requires `packages: write` permission)
- **System Packages**: None required beyond what's in the base image
- **Build Args**: None defined in the Dockerfile

## Pipeline Overview

The pipeline consists of four jobs that run sequentially where dependencies exist:

```
validate → test → build (push only)
     ↘ security ↗
```

## Job Details

### 1. Validate

**Purpose**: Ensure the Dockerfile is well-formed and passes linting.

- **Steps**:
  - Checkout the repository
  - Run Hadolint on the Dockerfile with `--failure-threshold error` (fails on any error-level lint issue)
  - Run a placeholder `type_check` step (currently just echoes a message)

**Why**: Catches Dockerfile issues early before building the image.

### 2. Test

**Purpose**: Build the image and run unit/integration tests.

**Depends on**: `validate`

- **Steps**:
  - Checkout the repository
  - Build the Docker image (`docker build -t test-app .`)
  - Run the container in detached mode on port 80 and verify it responds via `curl` (acts as a smoke test)
  - Run placeholder `integration_test` and `coverage` steps
  - Upload test artifacts (coverage and test-results directories) as a GitHub Actions artifact

**Why**: Verifies the image builds and the application starts correctly.

### 3. Security

**Purpose**: Scan for vulnerabilities, secrets, and code issues.

**Runs in parallel with**: `test` (no dependency on `validate`)

- **Steps**:
  - Checkout the repository
  - Install security tools: `ruff`, `semgrep`, and `trivy`
  - Run Trivy filesystem scan for HIGH/CRITICAL vulnerabilities (fails if found)
  - Run TruffleHog to detect verified secrets (fails if found)
  - Run Semgrep with auto config for code scanning

**Why**: Ensures the codebase and dependencies are secure before deployment.

### 4. Build (Push Only)

**Purpose**: Build, scan, and publish the Docker image to GHCR.

**Depends on**: `validate`, `test`, `security`
**Runs only on**: `push` events (not on PRs)

- **Steps**:
  - Checkout the repository
  - Set up Docker Buildx
  - Log in to GHCR using the `GITHUB_TOKEN`
  - Normalize the image repository name to lowercase
  - Build the Docker image tagged with the commit SHA
  - Scan the built image with Trivy (fails on HIGH/CRITICAL)
  - Push the image with both SHA and `latest` tags
  - Upload Dockerfile and .dockerignore as artifacts

**Why**: Publishes the final image to the container registry for deployment.

## Key Configuration Notes

- **Concurrency**: Cancels in-progress runs for the same workflow and ref to avoid redundant builds.
- **Permissions**: Read-only by default; the build job adds `packages: write` for GHCR push.
- **Timeouts**: All jobs have a 30-minute timeout.
- **Placeholder Steps**: `type_check`, `integration_test`, and `coverage` are stubs and should be replaced with real implementations.

## Troubleshooting

- **Port 80 conflict**: If the test job fails with a port binding error, ensure port 80 is free on the runner.
- **Trivy failures**: HIGH/CRITICAL vulnerabilities will block the pipeline. Fix them or add exceptions in the Trivy config.
- **TruffleHog failures**: Verified secrets will block the pipeline. Remove or rotate any exposed secrets.
- **GHCR push failures**: Ensure the `GITHUB_TOKEN` has `packages: write` permission and the repository name is lowercase.

### Required GitHub Secrets

Auto-provisioned by this pipeline:
- [x] `AWS_DEPLOY_ROLE_ARN`
