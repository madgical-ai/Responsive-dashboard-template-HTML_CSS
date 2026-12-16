# CI/CD Pipeline Walkthrough

This document explains how the GitHub Actions pipeline works, stage by stage, to help you onboard quickly.

## Prerequisites

**Runtime / Base Image**
- Final container runs on `nginxinc/nginx-unprivileged:1.29-alpine` (non-root Nginx)
- No application runtime version beyond what's baked into the Docker image (static/served content assumed)

**Exposed Ports**
- `8080` (both the test container in CI and the Nginx entrypoint `CMD ["nginx", "-g", "daemon off;"]`)

**Environment Variables**
- `NGINX_PORT` — consumed by the Nginx image/config
- Pipeline-level env vars (set in workflow, not secrets): `AWS_REGION`, `ECR_REGISTRY`, `ECR_REPOSITORY`, `IMAGE_TAG` (git SHA), `CONTAINER_NAME`, `ECS_CLUSTER_NAME`, `ECS_SERVICE_NAME`, `ECS_TASK_FAMILY`

**Required Secrets** (must be configured in repo/environment settings)
- `AWS_DEPLOY_ROLE_ARN` — IAM role assumed via OIDC for AWS access
- `ECR_REPOSITORY_URL` — full ECR repo URL used for build/push/deploy
- `ECS_TASK_FAMILY`, `ECS_SERVICE_NAME`, `ECS_CLUSTER_NAME`, `CONTAINER_NAME` — referenced as secrets in deploy jobs (note: these duplicate the plain env vars of similar names — verify intended source)

**Toolchain / Runners**
- All jobs run on `ubuntu-latest` GitHub-hosted runners
- Docker Buildx for image builds
- AWS CLI, `aws-actions/*` actions for ECR/ECS integration
- Scanning tools pulled as containers: `hadolint/hadolint`, `aquasecurity/trivy-action`, `trufflesecurity/trufflehog`, `returntocorp/semgrep`

**GitHub Environments**
- `staging` and `production` environments must exist with any desired protection rules (manual approval, required reviewers) configured in repo settings — the YAML itself doesn't enforce manual approval beyond job sequencing.

---

## Pipeline Stages

### 1. Validate
Checks out code, runs **hadolint** against the Dockerfile to catch bad practices, and a placeholder type-check step. This is the fastest feedback loop and runs on every push/PR.

### 2. Test
Builds a throwaway Docker image tagged `test-<sha>`, starts it, and curls `localhost:8080` as a basic smoke/unit test. Also runs placeholder integration test and coverage steps. Test artifacts (coverage/test-results) are uploaded regardless of outcome for later inspection.

### 3. Security
Runs three scanners in parallel-ish fashion within one job:
- **Trivy** (filesystem scan for dependency vulnerabilities, non-blocking: `exit-code: 0`)
- **TruffleHog** (verified secrets only, blocking via `--fail`)
- **Semgrep** (SAST with auto config)
Artifacts like `reports/` and `dist/` are uploaded if present.

### 4. Build (needs: validate, test, security)
Only runs on `push` to `main` or manual dispatch (not on PRs). Authenticates to AWS via OIDC, logs into ECR, builds the production image tagged with both the commit SHA and `latest`. Runs **Trivy image scan** that **blocks** the pipeline (`exit-code: 1`) on HIGH/CRITICAL vulnerabilities before pushing to ECR.

### 5. Deploy to Staging (needs: build)
Fetches the current ECS task definition, renders it with the new image, and deploys via `amazon-ecs-deploy-task-definition`, waiting for service stability. Restores desired count to 1 (likely compensating for a scale-down elsewhere), runs a health check and smoke test. On failure, prints ECS service events for debugging.

### 6. Deploy to Production (needs: deploy-staging)
Identical pattern to staging: renders task definition, deploys, waits for stability, restores capacity, runs production health check and smoke test. Gated by the `production` GitHub Environment, so reviewers can add manual approval here.

### 7. Rollback (needs: deploy-production, runs only if deploy-production fails)
Looks up the second-most-recent task definition revision and forces a new deployment back to it, then waits for the service to stabilize. If no previous revision exists, it fails loudly instead of silently succeeding.

### 8. Post-deploy (needs: deploy-production, always runs)
Sends a simple notification/report of the production deploy result (`success`/`failure`/`skipped`), useful as a hook point for Slack/Teams integration.

---

## How It Connects
```
validate ─┐
test ─────┼─► build ─► deploy-staging ─► deploy-production ─► post-deploy
security ─┘                                      │
                                                  └─► rollback (on failure)
```
Each stage gates the next — a failure in validate/test/security blocks build entirely. Build only triggers on push/dispatch, keeping PRs limited to validation/testing/security feedback without deploying.

### Required GitHub Secrets

Auto-provisioned by this pipeline:
- [x] `AWS_DEPLOY_ROLE_ARN`
- [x] `AWS_REGION`
- [x] `CONTAINER_NAME`
- [x] `ECR_REPOSITORY_URL`
- [x] `ECS_CLUSTER_NAME`
- [x] `ECS_SERVICE_NAME`
- [x] `ECS_TASK_FAMILY`
