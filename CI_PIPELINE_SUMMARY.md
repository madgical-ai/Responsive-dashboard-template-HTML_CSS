# CI/CD Pipeline Walkthrough

This pipeline builds, tests, secures, and deploys a containerized Nginx-based application to AWS ECS (staging then production), with automated rollback on production failure.

## Prerequisites

- **Runtime/Base Image**: `nginx:1.27.4-alpine` (from Dockerfile)
- **Exposed Port**: `80` (container serves HTTP on this port; tested via `curl http://localhost:80` in the `test` job)
- **Entrypoint**: `nginx -g daemon off;`
- **Environment Variables**:
  - `NGINX_PORT` (defined in Dockerfile — ensure it's set/consistent with exposed port 80)
  - Workflow-level: `AWS_REGION` (us-east-1), `IMAGE_TAG` (git SHA), `IMAGE_NAME`
- **Required GitHub Secrets**:
  - `AWS_DEPLOY_ROLE_ARN` — IAM role assumed via OIDC for AWS access
  - `ECR_REPOSITORY_URL` — target ECR repo for image push
  - `ECS_TASK_DEFINITION_FAMILY`, `ECS_CONTAINER_NAME`, `ECS_SERVICE_NAME`, `ECS_CLUSTER_NAME` — ECS deployment targets
- **GitHub Environments**: `staging` and `production` must exist (used for deployment approval/protection rules)
- **Runner**: `ubuntu-latest` for all jobs; Docker and Buildx available (no self-hosted runner needed)
- **System Tools**: Docker CLI (for build/run), AWS CLI (used directly in deploy/rollback steps)
- **Build Args**: None explicitly defined; image built from root `Dockerfile` with no `--build-arg` flags

## Job-by-Job Breakdown

### 1. Validate
Lints the Dockerfile using `hadolint` (containerized) and runs a placeholder type-check step. Acts as a fast first gate — catches Dockerfile anti-patterns before expensive build/test steps.

### 2. Test
Builds the image locally with Buildx, runs it on port 80, and does a basic `curl` health check (unit test). Also runs placeholder integration test and coverage steps. Uploads any test-results/coverage artifacts for later inspection.

### 3. Security
Runs three scans in parallel steps:
- **Trivy** — filesystem dependency scan (HIGH/CRITICAL)
- **TruffleHog** — verified secret scanning (fails build on detection)
- **Semgrep** — static code analysis (`--config=auto`)
Artifacts (reports/dist) are uploaded if present.

### 4. Build (needs: validate, test, security)
Only runs on `push` to `main` or manual dispatch (not on PRs). Authenticates to AWS via OIDC, logs into ECR, builds the final image tagged with both the commit SHA and `latest`, scans the image with Trivy (fails on CRITICAL/HIGH), and pushes both tags to ECR.

### 5. Deploy to Staging (needs: build)
Uses the `staging` GitHub Environment. Pulls the current ECS task definition, renders it with the new image tag, and deploys via `amazon-ecs-deploy-task-definition`, waiting for service stability. Runs placeholder health-check/smoke-test steps. On failure, prints ECS service events for debugging.

### 6. Deploy to Production (needs: deploy-staging)
Same pattern as staging but targets the `production` Environment. **Note:** this runs automatically after staging succeeds — any manual approval gate must be configured on the `production` Environment itself in repo settings.

### 7. Rollback (needs: deploy-production, if: failure())
Triggers only if the production deploy job fails. Looks up the previously ACTIVE ECS task definition and redeploys it via `update-service --force-new-deployment`, waiting for stability. Falls back gracefully if no previous definition is found.

### 8. Post-Deploy Notification (needs: deploy-production, if: always())
Runs regardless of success/failure of production deploy — intended for sending status notifications (currently a placeholder `echo`).

## How It Connects
`validate`, `test`, and `security` run in parallel as independent quality gates. `build` waits on all three and only proceeds for push/dispatch events (PRs stop after security checks). `build` → `deploy-staging` → `deploy-production` forms a strict linear deployment chain, each gated by environment protection rules. `rollback` is a safety net specifically for production failures, and `post-deploy` always fires last to report outcome.

### Required GitHub Secrets

Auto-provisioned by this pipeline:
- [x] `AWS_DEPLOY_ROLE_ARN`
- [x] `AWS_REGION`
- [x] `CONTAINER_NAME`
- [x] `ECR_REPOSITORY_URL`
- [x] `ECS_CLUSTER_NAME`
- [x] `ECS_CONTAINER_NAME`
- [x] `ECS_SERVICE_NAME`
- [x] `ECS_TASK_DEFINITION_FAMILY`
- [x] `ECS_TASK_FAMILY`
