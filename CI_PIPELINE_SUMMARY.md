# CI/CD Pipeline Walkthrough

This pipeline builds, tests, scans, and deploys a containerized nginx-based dashboard app to AWS ECS (staging → production) via ECR, with automated rollback on production failure.

## Prerequisites

- **Runtime/Base Image**: `nginx:1.27.4-alpine` (Alpine-based nginx, used to serve the dashboard's static assets).
- **Exposed Port**: `80` (container port; mapped to host port `80` during test stage via `HOST_PORT`/`CONTAINER_PORT` env vars).
- **Entrypoint**: `nginx -g 'daemon off;'` — standard foreground nginx process.
- **Env Vars (Dockerfile)**: `NGINX_PORT` — ensure this is set consistently with `CONTAINER_PORT` used in CI.
- **CI Runner**: `ubuntu-latest` GitHub-hosted runner for all jobs.
- **Toolchain in CI**: Docker Buildx (image build), AWS CLI (via `aws-actions`), `jq` (task definition manipulation).
- **Required GitHub Secrets**:
  - `AWS_DEPLOY_ROLE_ARN` — IAM role assumed via OIDC for AWS access.
  - `ECR_REPOSITORY_URL` — target ECR repo for image push.
  - `ECS_TASK_FAMILY`, `ECS_SERVICE_NAME`, `ECS_CLUSTER_NAME`, `CONTAINER_NAME` — ECS deployment targets.
- **Required GitHub Environments**: `staging` and `production` (for environment-scoped secrets/protection rules).
- **Workflow-level Env Vars**: `IMAGE_TAG` (git SHA), `REGISTRY=ecr`, `AWS_REGION=us-east-1`, `HOST_PORT=80`, `CONTAINER_PORT=80`, `IMAGE_NAME=dashboard-ci-image`.
- **Permissions**: `contents: read` globally; `id-token: write` added in build/deploy jobs for AWS OIDC federation.

## Job-by-Job Breakdown

### 1. `validate` — Lint & Type-Check
Runs Hadolint against the Dockerfile to catch bad practices early, plus a placeholder type-check step. This is the fastest feedback loop and runs on every push/PR.

### 2. `test` — Build & Test
Builds the Docker image locally (via Buildx), starts a container mapping port 80, and performs a basic `curl` health check to confirm nginx serves traffic. Integration tests and coverage are placeholders today but are wired into the job for future expansion. Test/coverage artifacts are uploaded regardless of outcome (`if: always()`).

### 3. `security` — Multi-layer Security Scanning
Runs three scanners in parallel-within-job:
- **Trivy** (filesystem scan) for vulnerable dependencies, failing on HIGH/CRITICAL.
- **TruffleHog** for verified secrets in the repo.
- **Semgrep** (`auto` config) for SAST issues.
Any findings fail the job, blocking downstream build/deploy. Reports are uploaded as artifacts.

### 4. `build` — Build, Scan & Push Image
Only runs on `push` to `main` or manual `workflow_dispatch` (not on PRs). Authenticates to AWS via OIDC, logs into ECR, builds the final image tagged with both the commit SHA and `latest`, scans the **built image** with Trivy before pushing (catching OS/package vulnerabilities baked into the image), then pushes both tags to ECR. Exposes the final `image_uri` as a job output for downstream deploy jobs.

### 5. `deploy-staging` — Deploy to Staging
Depends on `build`. Pulls the current ECS task definition, renders a new version with the freshly-pushed image, and deploys it to the `staging` ECS service/cluster, waiting for service stability. On failure, it dumps ECS service events for debugging. Runs a smoke test afterward (currently a placeholder).

### 6. `deploy-production` — Deploy to Production
Depends on `deploy-staging` succeeding. Mirrors the staging deploy logic (render task def, deploy, wait for stability, health check, smoke test) but targets the `production` ECS environment. **Note**: there's no manual approval step in the workflow file itself — any gating must come from GitHub Environment protection rules configured outside this YAML.

### 7. `rollback` — Automatic Rollback
Triggers only if `deploy-production` fails (`if: failure()`). Looks up the previous ECS task definition revision for the family and forces a new deployment back to it, waiting for the service to stabilize. If no previous revision exists or rollback doesn't stabilize, it fails loudly with diagnostic ECS events.

### 8. `post-deploy` — Notification
Runs `always()` after `deploy-production`, regardless of success/failure/rollback. Currently a placeholder (`echo`) — intended hook point for Slack/Teams/webhook notifications.

## How It All Connects

```
validate ─┐
test ──────┼─► security ─► build ─► deploy-staging ─► deploy-production ─┬─► rollback (on failure)
           │                                                              └─► post-deploy (always)
```

`validate`, `test`, and `security` run independently and gate the `build` job. `build` only proceeds on pushes to `main` or manual dispatch — PRs stop after security scanning, giving fast feedback without deploying. Deployment is a strict linear chain (staging must succeed before production), with rollback and notification as safety nets at the end.

### Required GitHub Secrets

Auto-provisioned by this pipeline:
- [x] `AWS_DEPLOY_ROLE_ARN`
- [x] `AWS_REGION`
- [x] `CONTAINER_NAME`
- [x] `ECR_REPOSITORY_URL`
- [x] `ECS_CLUSTER_NAME`
- [x] `ECS_SERVICE_NAME`
- [x] `ECS_TASK_FAMILY`
