# CI/CD Pipeline Walkthrough

This GitHub Actions workflow builds, tests, scans, and deploys the `dashboard` container service to AWS ECS (staging then production), with automatic rollback support.

## Prerequisites

- **Runtime/Base Image**: `nginxinc/nginx-unprivileged:1.29-alpine` — an unprivileged Nginx image serving the dashboard app.
- **Exposed Port**: `8080` (container listens here; used in test health-check `curl http://localhost:8080`).
- **Entrypoint**: `nginx -g 'daemon off;'`
- **Required ENV vars (container)**:
  - `NGINX_PORT`
- **CI Runner**: `ubuntu-latest` for all jobs.
- **Required Tools** (pulled via Docker, no host install needed): `hadolint`, `trufflehog`, `semgrep`, `trivy`, Docker Buildx.
- **AWS Resources**:
  - ECR repository: `responsive-dashbo-ecr-b48f6c`
  - ECS cluster: `responsive-dashbo-ecs-cluster-b48f6c`
  - ECS service: `responsive-dashbo-service-b48f6c`
  - ECS task family: `responsive-dashbo-task-b48f6c`
  - Region: `us-east-1`
- **Required GitHub Secrets**:
  - `AWS_DEPLOY_ROLE_ARN` (OIDC role for AWS auth)
  - `ECR_REPOSITORY_URL`
  - `ECS_TASK_FAMILY`, `ECS_CLUSTER_NAME`, `ECS_SERVICE_NAME`, `CONTAINER_NAME`
- **Repo-level config**: GitHub Environments named `staging` and `production` (for deployment protection rules/approvals).

## Job-by-Job Breakdown

### 1. Validate
Runs Hadolint against the `Dockerfile` to catch bad practices, plus a type-check step (placeholder). This gate runs first and fast, catching obvious issues before heavier jobs run.

### 2. Test
Builds a local Docker image tagged with the commit SHA, runs it, and curls `localhost:8080` to confirm the app boots correctly. Also runs placeholder integration-test and coverage steps, then always cleans up the test container and uploads any test/coverage artifacts.

### 3. Security
Runs three scanners in parallel-style steps:
- **Trivy** (filesystem scan for HIGH/CRITICAL vulnerable dependencies, non-blocking)
- **TruffleHog** (verified secret detection, blocking)
- **Semgrep** (static code analysis with auto config)
Artifacts (reports/dist) are uploaded if present.

### 4. Build (needs: validate, test, security)
Only runs on `push` to `main` or manual `workflow_dispatch` — not on PRs. Authenticates to AWS via OIDC, logs into ECR, builds the production image, scans it with Trivy (this time **blocking** on CRITICAL/HIGH), and pushes both the SHA-tagged and `latest` tags to ECR.

### 5. Deploy to Staging (needs: build)
Downloads the current ECS task definition, renders it with the new image, and deploys to the `staging` ECS service, waiting for stability. Runs health-check and smoke-test placeholders. On failure, prints ECS service events for debugging.

### 6. Deploy to Production (needs: deploy-staging)
Same pattern as staging: render task def, deploy, wait for stability, then explicitly restores desired count to 1 (useful if a previous rollback scaled down), and runs production health/smoke checks. Prints ECS events on failure.

### 7. Rollback (needs: deploy-production, runs only `if: failure()`)
Triggered automatically if production deploy fails. Looks up the current task definition revision, decrements it by one, and forces a new deployment using that previous revision. Fails safely if no earlier revision exists (revision < 1). Waits for service stability and always prints ECS events afterward for visibility.

### 8. Post-deploy (needs: deploy-production, always runs)
Final step that runs regardless of pipeline outcome — logs a notification and reports the production deploy job's result status, useful for alerting/observability integrations.

## How Stages Connect
```
validate ─┐
test ─────┼─▶ build ─▶ deploy-staging ─▶ deploy-production ─┬─▶ rollback (on failure)
security ─┘                                                   └─▶ post-deploy (always)
```
Each stage gates the next: code quality and security must pass before any image is built; the image must build and scan clean before staging deployment; staging must succeed before production; and production failures trigger automatic rollback while always notifying via post-deploy.

### Required GitHub Secrets

Auto-provisioned by this pipeline:
- [x] `AWS_DEPLOY_ROLE_ARN`
- [x] `AWS_REGION`
- [x] `CONTAINER_NAME`
- [x] `ECR_REPOSITORY_URL`
- [x] `ECS_CLUSTER_NAME`
- [x] `ECS_SERVICE_NAME`
- [x] `ECS_TASK_FAMILY`
