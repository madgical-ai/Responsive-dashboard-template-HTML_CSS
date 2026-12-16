# CI/CD Pipeline Walkthrough

This pipeline builds, tests, scans, and deploys a containerized Nginx-based application to AWS ECS through staging and production environments, with automatic rollback on production failure.

## Prerequisites

- **Runtime/Base Image:** `nginxinc/nginx-unprivileged:1.29-alpine` (non-root Nginx)
- **Exposed Port:** `80` (container listens here; staging/prod health checks and the test-stage curl check assume this)
- **Entrypoint:** `nginx -g 'daemon off;'`
- **Required ENV vars (container):** `NGINX_PORT`
- **CI Runner:** `ubuntu-latest` for all jobs
- **Toolchain on runner:** Docker (with Buildx), AWS CLI, GitHub CLI (via actions)
- **Required GitHub Secrets:**
  - `AWS_DEPLOY_ROLE_ARN` — IAM role assumed via OIDC for AWS access
  - `ECR_REPOSITORY_URL` — target ECR repo for image push
  - `ECS_TASK_DEFINITION_FAMILY`, `ECS_SERVICE_NAME`, `ECS_CLUSTER_NAME`, `CONTAINER_NAME` — ECS deployment targets
- **Required GitHub Environments:** `staging`, `production` (should have protection rules/approvals configured)
- **AWS Region:** `us-east-1` (hardcoded via `AWS_REGION` env var)
- **Image tagging:** Uses `github.sha` as the immutable tag, plus `latest`

## Job-by-Job Breakdown

### 1. Validate
Runs Hadolint against the Dockerfile to catch bad practices, plus a placeholder type-check step. This is the fast-fail linting gate before any build happens.

### 2. Test
Builds the Docker image locally (via Buildx, loaded into the runner's Docker daemon), runs the container, and does a basic `curl` health check against port 80 to confirm the app boots correctly. Placeholder steps exist for integration tests and coverage reporting. Test results are uploaded as artifacts (non-blocking if missing).

### 3. Security
Runs three scanners in parallel-ish fashion within one job:
- **Trivy** (filesystem scan) — reports HIGH/CRITICAL vulns but doesn't fail the build (`exit-code: 0`)
- **TruffleHog** — scans for verified secrets in the repo; **fails the build** if any are found
- **Semgrep** — static analysis with the `auto` ruleset
Artifacts (reports/dist) are uploaded if present.

### 4. Build
*Runs only on `push` to main or manual dispatch* — not on PRs, since it pushes to ECR. It:
1. Authenticates to AWS via OIDC (`configure-aws-credentials`) and logs into ECR
2. Builds the production image tagged with both the commit SHA and `latest`
3. Runs a **blocking** Trivy image scan (`exit-code: 1` on CRITICAL/HIGH) — this is the real vulnerability gate
4. Pushes both tags to ECR

This job depends on `validate`, `test`, and `security` all passing first.

### 5. Deploy to Staging
Downloads the current ECS task definition, renders it with the new image tag, and deploys to the ECS service in the `staging` environment (GitHub Environment protection applies here). Waits for service stability, runs a health check and smoke test. On failure, prints ECS service events for debugging.

### 6. Deploy to Production
Identical pattern to staging, but targets the `production` environment. Also explicitly restores desired task count (`desired-count 1`) after deployment — useful if production was previously scaled down. Runs health checks and production smoke tests.

### 7. Rollback
Triggers **only if `deploy-production` fails**. It looks up the second-most-recent task definition revision for the family and forces a new ECS deployment back to that revision, waiting for stability. This is a safety net to auto-recover from a bad production rollout.

### 8. Post-deploy
Runs **always**, regardless of upstream success/failure, and reports the final result of the `deploy-production` job — useful as a notification hook (e.g., Slack/Teams integration point).

## How It Connects
```
validate ─┐
test ─────┼─▶ build ─▶ deploy-staging ─▶ deploy-production ─┬─▶ rollback (on failure)
security ─┘                                                   └─▶ post-deploy (always)
```

PRs only run through `validate → test → security` (build/deploy are gated to `push`/`workflow_dispatch`), keeping PR checks fast while reserving deployment for merges to `main`.

### Required GitHub Secrets

Auto-provisioned by this pipeline:
- [x] `AWS_DEPLOY_ROLE_ARN`
- [x] `AWS_REGION`
- [x] `CONTAINER_NAME`
- [x] `ECR_REPOSITORY_URL`
- [x] `ECS_CLUSTER_NAME`
- [x] `ECS_SERVICE_NAME`
- [x] `ECS_TASK_DEFINITION_FAMILY`
- [x] `ECS_TASK_FAMILY`
