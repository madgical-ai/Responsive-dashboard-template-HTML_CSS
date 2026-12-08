# CI/CD Pipeline Walkthrough

This document explains how the GitHub Actions workflow builds, tests, secures, and deploys the containerized nginx application to AWS ECS.

## Prerequisites

- **Runtime/Base Image:** `nginx:1.27.4-alpine` (Dockerfile base image)
- **Exposed Port:** `80` (container), mapped to host port `80` in CI test step
- **Environment Variables (container):** `NGINX_PORT`
- **CI Runner:** `ubuntu-latest` for all jobs
- **Toolchains used in CI:**
  - Docker Buildx (image build)
  - Hadolint (Dockerfile linting)
  - Trivy (filesystem + image vulnerability scanning)
  - TruffleHog (secret scanning)
  - Semgrep (static code analysis)
  - AWS CLI + `jq` (ECS task definition manipulation)
- **AWS Setup Required:**
  - IAM role for OIDC-based GitHub Actions auth (`AWS_DEPLOY_ROLE_ARN`)
  - ECR repository to store built images
  - ECS cluster, service, and task family already provisioned
- **Required GitHub Secrets:**
  - `AWS_DEPLOY_ROLE_ARN`
  - `ECR_REPOSITORY_URL`
  - `ECS_TASK_FAMILY`
  - `ECS_SERVICE_NAME`
  - `ECS_CLUSTER_NAME`
  - `CONTAINER_NAME`
- **Required GitHub Environments:** `staging`, `production` (used for environment-scoped secrets/protection rules)
- **Workflow-level Env Vars:** `REGISTRY=ecr`, `AWS_REGION=us-east-1`, `IMAGE_TAG=<git sha>`, `HOST_PORT=80`, `CONTAINER_PORT=80`

## Trigger Conditions

Runs on:
- Push to `main`
- Pull requests targeting `main`
- Manual `workflow_dispatch`

Concurrency is limited per branch/workflow — new runs cancel in-progress ones to avoid redundant pipeline executions.

## Job-by-Job Breakdown

### 1. Validate
Lints the Dockerfile with Hadolint (fails on error-level issues) and runs a type-check placeholder. This catches Dockerfile anti-patterns early, before any image is built.

### 2. Test
Builds a local test image, runs the container mapping port 80→80, and curls `localhost` to confirm nginx serves traffic. Also includes placeholders for unit/integration tests and coverage reporting. Test logs are uploaded as artifacts regardless of outcome, and the container is always cleaned up.

### 3. Security
Runs three scanners in parallel steps:
- **Trivy** scans the filesystem for HIGH/CRITICAL dependency vulnerabilities (blocking)
- **TruffleHog** scans for verified secrets in the repo (blocking)
- **Semgrep** performs SAST using the `auto` ruleset (non-blocking by default config shown)

Reports/dist artifacts are uploaded for review.

### 4. Build (gated: push or manual dispatch only)
Depends on `validate`, `test`, and `security` all passing. Authenticates to AWS via OIDC, logs into ECR, builds and tags the image with both the commit SHA and `latest`, then runs a Trivy **image** scan before pushing to ECR. This ensures no vulnerable image reaches the registry.

### 5. Deploy to Staging
Depends on `build`. Pulls the current ECS task definition, strips immutable fields, injects the new image via `render-task-definition`, and deploys to the `staging` ECS service, waiting for stability. Runs placeholder health/smoke checks afterward. On failure, prints ECS service events for debugging.

### 6. Deploy to Production
Depends on `deploy-staging` succeeding — acts as a gate ensuring staging validation happens first. Follows the identical deploy pattern against the `production` ECS service/cluster, with its own health and smoke check placeholders.

### 7. Rollback
Triggers automatically if any prior job (specifically the production deploy chain) fails. Looks up the previous ECS task definition revision for the family and forces a new deployment using it, waiting for service stability. If no previous revision exists, it logs a message instead of failing.

### 8. Post-Deploy Notification
Always runs last (`if: always()`), regardless of success/failure upstream. Reports the final result of the `deploy-production` job — useful as a hook for Slack/Teams notifications in the future.

## How Stages Connect

```
validate ─┐
test      ├─► build ─► deploy-staging ─► deploy-production ─► post-deploy
security ─┘                                      │
                                                  └─► rollback (on failure)
```

Each stage acts as a quality gate — code must pass linting, tests, and security scans before an image is even built, and staging must succeed before production deployment is attempted.

### Required GitHub Secrets

Auto-provisioned by this pipeline:
- [x] `AWS_DEPLOY_ROLE_ARN`
- [x] `AWS_REGION`
- [x] `CONTAINER_NAME`
- [x] `ECR_REPOSITORY_URL`
- [x] `ECS_CLUSTER_NAME`
- [x] `ECS_SERVICE_NAME`
- [x] `ECS_TASK_FAMILY`
