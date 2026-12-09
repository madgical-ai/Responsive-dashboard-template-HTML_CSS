# CI/CD Pipeline Walkthrough

This document explains the CI/CD pipeline for developers, covering each job's purpose, how stages connect, and what's needed to run it.

## Prerequisites

### Runtime & Tooling
- **GitHub Actions runner**: `ubuntu-latest` (all jobs)
- **Python**: 3.12 (for security tools installation)
- **Docker**: Required on runner for building and testing
- **Docker Buildx**: Required for multi-platform builds

### Docker Image
- **Base image**: `nginx:1.27.4-alpine`
- **Exposed port**: 80
- **Entrypoint**: `CMD ["nginx", "-g", "daemon off;"]`
- **ENV variables**: `NGINX_PORT`

### Required Secrets (GitHub Actions)
| Secret | Purpose |
|--------|---------|
| `AWS_DEPLOY_ROLE_ARN` | IAM role ARN for AWS credential configuration |
| `EC2_INSTANCE_ID` | Target EC2 instance ID for deployment |
| `DEPLOYMENT_NAME` | Container name used for deployment |
| `GHCR_USER` | GHCR username (falls back to `github.actor`) |
| `GHCR_TOKEN` | GHCR token (falls back to `GITHUB_TOKEN`) |

### Environment Variables (Repository Settings)
| Variable | Default | Purpose |
|----------|---------|---------|
| `AWS_REGION` | `us-east-1` | AWS region for deployments |
| `HOST_PORT` | `80` | Host port for container mapping |
| `CONTAINER_PORT` | `80` | Container port for health checks |
| `HEALTHCHECK_PATH` | `/` | Health check endpoint path |
| `PYTHON_VERSION` | `3.12` | Python version for tooling |

### EC2 Instance Requirements
- SSM Agent installed and running
- Docker installed (pipeline attempts to install if missing)
- Port 80 open in security group
- IAM role with SSM permissions

## Pipeline Flow

```
validate → test → security → build → deploy-staging → deploy-production → post-deploy
                                    ↓ (on failure)
                                  rollback
```

## Job Details

### 1. Validate (lint & type-check)
**Triggers**: Every push/PR

- Runs Hadolint against the Dockerfile with `--failure-threshold error`
- Placeholder for type checking (currently just echoes)
- **Purpose**: Catch Dockerfile issues early before expensive builds

### 2. Test (unit, integration, coverage)
**Depends on**: validate

- Builds a Docker image from the Dockerfile
- Starts the container and waits for health check (up to 30s)
- Runs unit tests, integration tests, and coverage (placeholders)
- Uploads test artifacts (coverage/, test-results/) even on failure
- **Purpose**: Verify application functionality before security scanning

### 3. Security (SAST, deps, secrets)
**Depends on**: validate, test

- Installs: `ruff`, `semgrep`, `trivy`, `trufflehog`
- **Trivy**: Filesystem scan for HIGH/CRITICAL vulnerabilities (fails if found)
- **TruffleHog**: Scans for verified secrets
- **Semgrep**: Runs SAST with auto rules
- **Purpose**: Ensure code and dependencies are secure before building image

### 4. Build (build, push & scan image)
**Depends on**: validate, test, security
**Triggers**: Push to main only (not PRs)

- Logs into GHCR using `GITHUB_TOKEN`
- Builds and pushes image with two tags: `:sha` and `:latest`
- Scans the built image with Trivy (HIGH/CRITICAL severity, fails if found)
- **Purpose**: Create deployable artifact and verify image security

### 5. Deploy-Staging
**Depends on**: build
**Triggers**: Push to main only
**Environment**: staging

- Assumes AWS IAM role via OIDC
- Sends SSM Run Command to EC2 instance:
  - Installs Docker if missing
  - Pulls the new image
  - Runs a smoke test container (without port mapping)
  - Stops/removes old container
  - Starts new container with port mapping and restart policy
- Performs health check against public IP
- **Purpose**: Validate deployment in staging environment

### 6. Deploy-Production
**Depends on**: deploy-staging
**Triggers**: Push to main only
**Environment**: production

- Same deployment process as staging
- **Purpose**: Deploy to production after staging validation

### 7. Rollback
**Depends on**: deploy-production
**Triggers**: Only if deploy-production fails

- Gets previous commit SHA (`HEAD~1`)
- Pulls previous image from GHCR
- Replaces running container with previous version
- **Purpose**: Automatic recovery from failed production deployments

### 8. Post-Deploy
**Depends on**: deploy-production
**Triggers**: Always (success or failure)

- Checks container status on EC2 instance
- Outputs container name, status, and port mapping
- **Purpose**: Provide deployment verification and diagnostics

## Important Notes

- **Concurrency**: Only one pipeline runs per branch/ref; new pushes cancel in-progress runs
- **PRs**: Only run validate, test, and security jobs (no build/deploy)
- **Manual trigger**: Available via `workflow_dispatch`
- **Artifacts**: Test results and build artifacts are uploaded for debugging
- **Deployment strategy**: Blue-green style (starts new container, tests it, then swaps)
- **Rollback limitation**: Only rolls back one commit — multiple failed deployments may need manual intervention

### Required GitHub Secrets

Auto-provisioned by this pipeline:
- [x] `AWS_DEPLOY_ROLE_ARN`
- [x] `AWS_REGION`
- [x] `DEPLOYMENT_NAME`
- [x] `EC2_INSTANCE_ID`
- [x] `GHCR_TOKEN`
- [x] `GHCR_USER`
