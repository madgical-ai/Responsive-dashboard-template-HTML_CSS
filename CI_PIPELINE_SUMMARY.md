# CI/CD Pipeline Walkthrough

This document explains the CI/CD pipeline for developers working on this project. The pipeline validates, tests, secures, builds, and deploys the application to AWS ECS.

## Prerequisites

Before CI can run successfully, the following must be in place:

### Runtime & Base Image
- **Docker** with BuildKit support (for Buildx)
- **Base image**: `nginx:1.27.4-alpine` (pulled from Docker Hub)
- **Node.js** (if type-check requires it — currently a placeholder)

### System Packages
- `jq` (used in deploy steps to parse task definitions)
- `curl` (used in test health check)
- `docker` CLI
- `aws` CLI v2 (for ECS operations)

### Exposed Ports
- **Port 80** — container listens on this port (nginx default)

### Environment Variables (defined in workflow)
| Variable | Value | Purpose |
|----------|-------|---------|
| `AWS_REGION` | `us-east-1` | AWS region for all operations |
| `IMAGE_TAG` | `${{ github.sha }}` | Unique image tag per commit |
| `HOST_PORT` | `80` | Host port mapping |
| `CONTAINER_PORT` | `80` | Container port mapping |

### Required Secrets (GitHub Secrets)
| Secret | Purpose |
|--------|---------|
| `AWS_DEPLOY_ROLE_ARN` | IAM role ARN for AWS credentials (OIDC) |
| `ECR_REPOSITORY_URL` | ECR repository URL (e.g., `123456789.dkr.ecr.us-east-1.amazonaws.com/app`) |
| `ECS_TASK_FAMILY` | ECS task definition family name |
| `ECS_SERVICE_NAME` | ECS service name |
| `ECS_CLUSTER_NAME` | ECS cluster name |
| `CONTAINER_NAME` | Container name in task definition |

### Dockerfile ENV
- `NGINX_PORT` — used by nginx config (defaults to 80)

### GitHub Configuration
- **OIDC** must be enabled (uses `id-token: write` permission)
- **Environments** `staging` and `production` must be created in repo settings

---

## Pipeline Stages

### 1. Validate (`validate`)
**Purpose**: Static analysis and linting

- **Hadolint**: Lints the Dockerfile with error threshold. Fails on any error-level findings.
- **Type check**: Placeholder — replace with actual type-checking (e.g., `tsc --noEmit` for TypeScript).

**Why**: Catches Dockerfile issues and type errors early before expensive tests run.

### 2. Test (`test`)
**Purpose**: Build and test the application

- **Build test image**: `docker build -t test-app-image .`
- **Unit test**: Runs container on port 80, waits 2s, then curls `http://localhost:80` to verify it responds.
- **Integration test**: Placeholder — add real integration tests here.
- **Coverage**: Placeholder — add coverage tooling (e.g., `nyc`, `jest --coverage`).
- **Upload artifacts**: Saves `coverage/` and `test-results/` (ignored if not found).

**Why**: Verifies the app builds and runs correctly before security scanning.

### 3. Security (`security`)
**Purpose**: Scan for vulnerabilities and secrets

- **Trivy (dependency scan)**: Filesystem scan for HIGH/CRITICAL vulnerabilities. Fails on findings.
- **TruffleHog (secret scan)**: Scans for verified secrets. Fails on findings.
- **Semgrep (code scan)**: Runs `--config=auto` for SAST analysis.
- **Upload artifacts**: Saves `reports/` and `dist/` (warns if not found).

**Why**: Ensures no known vulnerabilities or secrets before deployment.

### 4. Build (`build`)
**Purpose**: Build, push, and scan the production image

**Triggers**: Only on `push` to `main` or `workflow_dispatch` (not on PRs).

- **AWS credentials**: Assumes `AWS_DEPLOY_ROLE_ARN` via OIDC.
- **ECR login**: Authenticates to ECR.
- **Buildx**: Sets up multi-platform build support.
- **Build & push**: Builds image with `IMAGE_TAG` (commit SHA), tags as `latest`, pushes both.
- **Image scan**: Trivy scans the built image for HIGH/CRITICAL. Fails on findings.
- **Upload artifacts**: Saves `reports/` and `dist/`.

**Why**: Produces the deployable artifact and verifies it's clean.

### 5. Deploy to Staging (`deploy-staging`)
**Purpose**: Deploy to staging ECS cluster

**Triggers**: Same as build (push/dispatch).

- **AWS credentials**: Assumes deploy role.
- **ECR login**: Authenticates.
- **Download task definition**: Fetches current task definition, strips metadata.
- **Render task definition**: Updates image to new `IMAGE_TAG`.
- **Deploy**: Updates ECS service, waits for stability.
- **Restore capacity**: Ensures desired count is 1.
- **Health check**: Waits for services to be stable.
- **Smoke test**: Checks rollout state.

**Why**: Validates deployment in a safe environment before production.

### 6. Deploy to Production (`deploy-production`)
**Purpose**: Deploy to production ECS cluster

**Triggers**: Same as staging (push/dispatch).

**Steps**: Identical to staging deployment.

**Why**: Releases the application to end users.

### 7. Rollback (`rollback`)
**Purpose**: Automatic rollback on production failure

**Triggers**: Only when `deploy-production` fails.

- **Force new deployment**: Restarts the service with the previous task definition.
- **Print events**: Logs ECS service events for debugging.

**Why**: Provides automatic recovery from failed production deployments.

### 8. Post-deploy (`post-deploy`)
**Purpose**: Post-deployment notification

**Triggers**: Always runs after `deploy-production` (success or failure).

- **Placeholder**: Replace with actual notification (e.g., Slack, email).

**Why**: Informs stakeholders of deployment status.

---

## Pipeline Flow

```
validate → test → security → build → deploy-staging → deploy-production → post-deploy
                ↓ (on failure)          ↓ (on failure)
              rollback              rollback
```

## Key Notes

- **PRs**: Only run `validate`, `test`, and `security` — no builds or deployments.
- **Push to main**: Full pipeline runs including deployments.
- **Concurrency**: Cancels in-progress runs for the same branch/ref.
- **Timeouts**: All jobs have 30-minute timeouts.
- **Placeholders**: Several steps are stubs — implement them for real functionality.

### Required GitHub Secrets

Auto-provisioned by this pipeline:
- [x] `AWS_DEPLOY_ROLE_ARN`
- [x] `AWS_REGION`
- [x] `CONTAINER_NAME`
- [x] `ECS_CLUSTER_NAME`
- [x] `ECS_SERVICE_NAME`
- [x] `ECS_TASK_FAMILY`

Unresolved / failed to provision (add manually in GitHub before merging):
- [ ] `ECR_REPOSITORY_URL`
