# CI/CD Pipeline Walkthrough

This document explains the CI/CD pipeline for developers, covering each job, its purpose, and how the stages connect.

## Prerequisites

Before CI/CD can run successfully, the following must be in place:

### Runtime & Tooling
- **GitHub Actions runner**: `ubuntu-latest` (all jobs)
- **Docker**: Required on the runner (used for linting, testing, scanning, and building)
- **AWS CLI**: Required for SSM commands (pre-installed on GitHub-hosted runners)
- **jq**: Required for JSON construction in deployment scripts

### Docker Image
- **Base image**: `nginxinc/nginx-unprivileged:1.27.4-alpine`
- **Exposed port**: `80`
- **Entrypoint**: `CMD ["nginx", "-g", "daemon off;"]`
- **Environment variable**: `NGINX_PORT`

### Secrets (GitHub Actions Secrets)
| Secret | Required | Description |
|--------|----------|-------------|
| `AWS_DEPLOY_ROLE_ARN` | Yes | IAM role ARN for AWS credential configuration |
| `EC2_INSTANCE_ID` | Yes | EC2 instance ID for SSM deployment |
| `DEPLOYMENT_NAME` | Yes | Container name used for deployment |
| `GHCR_USER` | Optional | GHCR username (defaults to `github.actor`) |
| `GHCR_TOKEN` | Optional | GHCR token (defaults to `GITHUB_TOKEN`) |

### Environment Variables (Workflow-level)
- `REGISTRY`: `ghcr.io`
- `AWS_REGION`: `us-east-1`
- `HOST_PORT`: `80`
- `CONTAINER_PORT`: `80`
- `HEALTHCHECK_PATH`: `/`

### Infrastructure
- **EC2 instance** with SSM agent installed and registered
- **IAM role** with permissions for SSM `SendCommand` and `GetCommandInvocation`
- **Port 80** open on the EC2 instance security group

---

## Pipeline Overview

The pipeline runs on pushes to `main`, pull requests targeting `main`, and manual workflow dispatches. It follows a linear progression: validate → test → security → build → deploy-staging → deploy-production, with rollback and post-deploy verification.

## Job Details

### 1. Validate
**Purpose**: Ensure code quality before proceeding.

- Checks out the repository
- Runs **Hadolint** (Dockerfile linter) via Docker container
- Runs a placeholder type check step

**Why**: Catches Dockerfile issues and type errors early, preventing wasted compute on later stages.

### 2. Test
**Purpose**: Verify application functionality and collect coverage.

- **Depends on**: `validate`
- Builds a test image from the Dockerfile
- Runs the container on port 80 and performs a health check via `curl`
- Runs placeholder unit/integration tests and coverage collection
- Uploads artifacts (reports, dist) for later inspection

**Why**: Ensures the application builds and responds correctly before security scanning and deployment.

### 3. Security
**Purpose**: Identify vulnerabilities and secrets.

- Runs **Trivy** filesystem scan (HIGH/CRITICAL severities)
- Runs **TruffleHog** secret scan (only verified secrets, fails on findings)
- Runs **Semgrep** code scan with auto config
- Uploads scan artifacts

**Why**: Security gates prevent vulnerable or compromised code from reaching production.

### 4. Build
**Purpose**: Create, scan, and publish the production image.

- **Depends on**: `validate`, `test`, `security`
- **Only runs on**: `push` to `main` or `workflow_dispatch` (not PRs)
- Sets up Docker Buildx
- Builds the image with tag `ghcr.io/<repo>:<commit-sha>`
- Scans the built image with Trivy (fails on CRITICAL/HIGH)
- Logs into GHCR and pushes both the SHA-tagged image and `latest` tag

**Why**: Produces a verified, immutable image that can be deployed and rolled back to.

### 5. Deploy-staging
**Purpose**: Deploy to staging environment for validation.

- **Depends on**: `build`
- **Environment**: `staging`
- Configures AWS credentials via OIDC role assumption
- Sends an SSM command to the EC2 instance that:
  1. Installs Docker if missing
  2. Pulls the new image
  3. Runs a new container on port 80
  4. Health-checks the container
  5. Swaps the old container for the new one
- Runs a separate SSM health check command

**Why**: Validates the deployment process in a safe environment before production.

### 6. Deploy-production
**Purpose**: Deploy to production after staging succeeds.

- **Depends on**: `deploy-staging`
- **Environment**: `production`
- Uses the same SSM deployment process as staging
- Runs a production health check

**Why**: Promotes the verified image to production with the same deployment mechanism.

### 7. Rollback
**Purpose**: Recover from failed production deployments.

- **Depends on**: `deploy-production`
- **Runs when**: `deploy-production` fails
- Pulls the previous commit's image (`HEAD~1`)
- Stops and removes the current container
- Starts a container with the previous image

**Why**: Provides automated recovery to minimize production downtime.

### 8. Post-deploy
**Purpose**: Verify container status after deployment.

- **Depends on**: `deploy-production`
- **Runs when**: Always (success or failure)
- Checks container status and running state via SSM
- Outputs container information for logging

**Why**: Confirms the deployment is healthy and provides operational visibility.

---

## Stage Connections

```
validate → test → security → build → deploy-staging → deploy-production
                                                      ↓              ↓
                                                   (failure)    (always)
                                                      ↓              ↓
                                                   rollback    post-deploy
```

## Key Behaviors

- **Concurrency**: Only one run per branch/ref at a time; new runs cancel in-progress ones
- **PRs**: Run validate, test, and security only (no build/deploy)
- **Pushes to main**: Run the full pipeline including deployments
- **Manual dispatch**: Runs the full pipeline
- **Artifacts**: Each job uploads reports and dist files for debugging

## Troubleshooting Tips

- **Deployment failures**: Check SSM command output in the job logs for `StandardErrorContent`
- **Rollback failures**: Verify the previous commit's image exists in GHCR
- **Health check failures**: Ensure port 80 is open on the EC2 security group and the app responds on `/`
- **Secret scan failures**: Remove any hardcoded secrets from the repository history

### Required GitHub Secrets

Auto-provisioned by this pipeline:
- [x] `AWS_DEPLOY_ROLE_ARN`
- [x] `AWS_REGION`
- [x] `DEPLOYMENT_NAME`
- [x] `EC2_INSTANCE_ID`
- [x] `GHCR_TOKEN`
- [x] `GHCR_USER`
