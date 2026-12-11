# CI/CD Pipeline Walkthrough

This document explains the CI/CD pipeline for developers. The pipeline runs on pushes to `main`, pull requests targeting `main`, and manual triggers via `workflow_dispatch`.

## Prerequisites

Before the pipeline can run successfully, the following must be in place:

### Runtime & Tooling
- **GitHub Actions runner**: `ubuntu-latest` (all jobs)
- **Docker**: Required on the runner for building and testing images
- **Python/pip**: Required for installing security scanners (Ruff, Semgrep)
- **AWS CLI**: Required for SSM commands and EC2 operations
- **jq**: Required for JSON construction in deployment scripts

### Docker Image
- **Base image**: `nginxinc/nginx-unprivileged:1.29-alpine`
- **Exposed port**: `8080` (container port)
- **Entrypoint**: `CMD ["nginx", "-g", "daemon off;"]`
- **Environment variable**: `NGINX_PORT` (set in Dockerfile)

### Secrets & Environment Variables

| Secret | Purpose |
|--------|---------|
| `AWS_REGION` | AWS region for deployments |
| `AWS_DEPLOY_ROLE_ARN` | IAM role ARN for AWS credentials |
| `EC2_INSTANCE_ID` | Target EC2 instance ID for deployments |
| `GHCR_USER` | GHCR username (falls back to `github.actor`) |
| `GHCR_TOKEN` | GHCR token (falls back to `GITHUB_TOKEN`) |
| `DEPLOYMENT_NAME` | Container name for the app (falls back to `my-app`) |

### Environment Variables (configured in workflow)
- `REGISTRY`: `ghcr.io`
- `IMAGE_TAG`: Git commit SHA
- `HOST_PORT`: `80` (host port for deployment)
- `CONTAINER_PORT`: `8080` (container port)
- `HEALTHCHECK_PATH`: `/`
- `DEPLOYMENT_NAME`: `my-app`

### AWS Requirements
- EC2 instance with SSM agent installed and running
- IAM role with permissions for SSM `SendCommand` and `GetCommandInvocation`
- IAM role with permissions for EC2 `DescribeInstances`
- Security group allowing inbound traffic on `HOST_PORT` (80)

---

## Pipeline Stages

### 1. Validate
**Purpose**: Ensure code quality and Dockerfile best practices.

- **Hadolint**: Lints the Dockerfile with `--failure-threshold error` — fails on any error-level findings
- **Type check**: Placeholder step (currently just echoes a message)

### 2. Test
**Purpose**: Verify the application works correctly.

- **Build test image**: Builds the Docker image locally
- **Unit test**: Runs the container and checks it responds on port 8080
- **Integration test**: Placeholder step
- **Coverage**: Placeholder step (skipped when running locally with `act`)
- **Upload artifacts**: Saves `reports/**` and `dist/**` as build artifacts

### 3. Security
**Purpose**: Scan for vulnerabilities and security issues.

- **Dependency scan**: Uses Trivy to scan the filesystem for HIGH/CRITICAL vulnerabilities
- **Secret scan**: Uses Ruff to check for secrets (skipped when running locally with `act`)
- **Code scan**: Uses Semgrep with auto-config to detect code vulnerabilities

### 4. Build
**Purpose**: Build, push, and scan the production Docker image.

**Runs after**: Validate, Test, Security
**Trigger**: Only on push to `main` or manual dispatch

- **Buildx setup**: Configures Docker Buildx for multi-platform builds
- **GHCR login**: Authenticates to GitHub Container Registry
- **Build & push**: Builds the image and pushes both `:sha` and `:latest` tags
- **Image scan**: Runs Trivy on the pushed image — fails if HIGH/CRITICAL vulnerabilities found
- **Upload artifacts**: Saves build reports

### 5. Deploy-Staging
**Purpose**: Deploy the built image to the staging environment.

**Runs after**: Build
**Trigger**: Only on push to `main` or manual dispatch
**Environment**: `staging`

- **AWS credentials**: Assumes the deployment IAM role
- **SSM deployment**: Sends a shell script to the EC2 instance that:
  1. Installs Docker if not present
  2. Pulls the image from GHCR
  3. Runs a smoke test container
  4. Stops the old container and starts the new one with `--restart unless-stopped`
  5. Maps host port 80 to container port 8080
- **Health check**: Polls `http://<EC2_IP>:80/` until it returns a 2xx status (up to 5 minutes)

### 6. Deploy-Production
**Purpose**: Deploy the built image to the production environment.

**Runs after**: Deploy-Staging
**Trigger**: Only on push to `main` or manual dispatch
**Environment**: `production`

- Same deployment logic as staging, but targets the production EC2 instance
- Includes health check and smoke test after deployment

### 7. Rollback
**Purpose**: Automatically roll back to the previous version if production deployment fails.

**Runs after**: Deploy-Production
**Trigger**: Only when Deploy-Production fails

- Uses `git rev-parse HEAD~1` to get the previous commit SHA
- Pulls the previous image from GHCR and deploys it using the same SSM process
- Note: If the previous commit's image doesn't exist in GHCR, the rollback will fail

### 8. Post-Deploy
**Purpose**: Verify the deployment status after production deployment.

**Runs after**: Deploy-Production
**Trigger**: Always (regardless of success/failure)

- Checks container status via `docker ps`
- Runs a health check against the deployed container
- Outputs the results to the pipeline logs

---

## How Stages Connect

```
Validate → Test → Security → Build → Deploy-Staging → Deploy-Production → Post-Deploy
                                    ↓                        ↓
                              (on failure)            (on failure)
                                    ↓                        ↓
                                 Rollback                Rollback
```

- **Validate, Test, Security** run in parallel and must all pass before Build
- **Build** only runs on push/manual triggers (not on PRs)
- **Deploy-Staging** must succeed before Deploy-Production
- **Rollback** runs automatically if Deploy-Production fails
- **Post-Deploy** always runs after Deploy-Production to report status

## Important Notes

- **Concurrency**: Only one pipeline run per branch/PR at a time — new runs cancel in-progress ones
- **PR behavior**: On PRs, only Validate, Test, and Security run (no build/deploy)
- **Local testing**: Some steps are skipped when running with `act` (local GitHub Actions emulator)
- **Artifacts**: Test and build jobs upload `reports/**` and `dist/**` for debugging

### Required GitHub Secrets

Auto-provisioned by this pipeline:
- [x] `AWS_DEPLOY_ROLE_ARN`
- [x] `AWS_REGION`
- [x] `DEPLOYMENT_NAME`
- [x] `EC2_INSTANCE_ID`
- [x] `GHCR_TOKEN`
- [x] `GHCR_USER`
