# CI/CD Pipeline Walkthrough

This document explains the CI/CD pipeline for the static frontend application. The pipeline validates, tests, secures, builds, and deploys the application to AWS S3 + CloudFront.

## Prerequisites

Before this pipeline can run successfully, the following must be in place:

### Runtime & Tooling
- **Node.js 20** (used in the build job)
- **Docker** (used for linting, testing, and building)
- **Python/pip** (for installing security tools: ruff, semgrep)
- **AWS CLI** (for S3 sync and CloudFront operations)

### Docker Image
- **Base image**: `nginxinc/nginx-unprivileged:1.27.4-alpine`
- **Exposed port**: `3001` (container port)
- **Entrypoint**: `CMD ["nginx", "-g", "daemon off;"]`
- **Environment variable**: `NGINX_PORT` (set inside container)

### AWS Resources
- **S3 bucket**: `responsive-dashbo-dev-frontend-adf425`
- **CloudFront distribution ID**: `E7IEFWC4Y697O`
- **AWS region**: `us-east-1`
- **IAM role**: Must have permissions for S3 sync, CloudFront invalidation, and S3 backup/restore

### GitHub Secrets
- `AWS_DEPLOY_ROLE_ARN` — ARN of the IAM role to assume for AWS operations

### Environment Variables (set in workflow)
- `REGISTRY`: `ghcr.io`
- `IMAGE_NAME`: GitHub repository name
- `IMAGE_TAG`: GitHub commit SHA
- `AWS_REGION`: `us-east-1`
- `S3_BUCKET`: `responsive-dashbo-dev-frontend-adf425`
- `CLOUDFRONT_DIST_ID`: `E7IEFWC4Y697O`
- `HOST_PORT`: `80`
- `CONTAINER_PORT`: `3001`

### System Packages (installed during pipeline)
- `ruff` (Python linter)
- `semgrep` (static analysis)
- `trivy` (container/vulnerability scanner)
- `trufflehog` (secret scanner)

---

## Pipeline Stages

### 1. Validate (lint & type-check)
**Purpose**: Ensure code quality and Dockerfile correctness before proceeding.

- Runs `hadolint` on the Dockerfile to catch Docker best-practice violations
- Executes a placeholder type-check step
- **Why**: Catches issues early, preventing wasted build/test cycles

### 2. Test (unit, integration, coverage)
**Purpose**: Verify application functionality and collect test metrics.

- Builds the Docker image from the Dockerfile
- Runs the container on port 3001 and performs a basic HTTP health check
- Executes placeholder integration tests and coverage collection
- Uploads test artifacts (coverage/, test-results/) for later inspection
- **Why**: Ensures the application works before deployment

### 3. Security (SAST, deps, secrets)
**Purpose**: Identify security vulnerabilities in code, dependencies, and secrets.

- Installs security tools (ruff, semgrep)
- Runs `trivy` to scan for HIGH/CRITICAL vulnerabilities in dependencies
- Runs `trufflehog` to detect leaked secrets (only on verified secrets)
- Runs `semgrep` with auto rules for static code analysis
- **Why**: Prevents security issues from reaching production

### 4. Build (static frontend)
**Purpose**: Compile the frontend into static files for deployment.

- **Depends on**: validate, test, security (all must pass)
- **Only runs on**: push to main or manual workflow dispatch
- Sets up Node.js 20
- Installs dependencies using `npm ci`, `yarn install`, or `npm install` (based on lockfile)
- Runs `npm run build` to generate static output
- Verifies `dist/index.html` exists
- Uploads the build as an artifact for deployment jobs
- **Why**: Produces the deployable static site

### 5. Deploy-Staging
**Purpose**: Deploy the built frontend to the staging environment.

- **Depends on**: build
- **Environment**: staging
- Downloads the build artifact
- Assumes AWS IAM role for credentials
- Syncs `dist/` to S3 bucket (with `--delete` to remove stale files)
- Invalidates CloudFront cache
- Performs health check (10 retries, 5s apart) against the CloudFront URL
- Runs smoke test to verify HTML content is served
- **Why**: Validates deployment in a staging environment before production

### 6. Deploy-Production
**Purpose**: Deploy the built frontend to the production environment.

- **Depends on**: deploy-staging (must succeed)
- **Environment**: production
- Same steps as staging deployment (S3 sync, CloudFront invalidation, health check, smoke test)
- **Why**: Makes the application available to end users

### 7. Rollback
**Purpose**: Automatically revert to a previous deployment if production fails.

- **Depends on**: deploy-production
- **Runs when**: deploy-production fails (`if: failure()`)
- Syncs from `s3://bucket/backup/` back to the main bucket
- Invalidates CloudFront cache
- **Why**: Provides automatic recovery from failed deployments

### 8. Post-Deploy
**Purpose**: Send notifications or perform post-deployment tasks.

- **Depends on**: deploy-production
- **Runs always** (even if deployment fails)
- Currently just logs a message (placeholder for notification integration)
- **Why**: Ensures teams are notified of deployment outcomes

---

## How Stages Connect

```
Validate → Test → Security → Build → Deploy-Staging → Deploy-Production → Post-Deploy
                                    ↓                        ↓
                              (on failure)            (on failure)
                                    ↓                        ↓
                                 Rollback               Rollback
```

- **Validate, Test, Security** run in parallel (no dependencies between them)
- **Build** waits for all three to pass
- **Deploy-Staging** waits for Build
- **Deploy-Production** waits for Deploy-Staging
- **Rollback** triggers if Deploy-Production fails
- **Post-Deploy** always runs after Deploy-Production

## Important Notes

- The pipeline only deploys on **push to main** or **manual workflow dispatch** (not on PRs)
- PRs trigger validate, test, and security jobs only
- Concurrency is limited to one run per branch/ref (new runs cancel in-progress ones)
- The same S3 bucket and CloudFront distribution are used for both staging and production — ensure this is intentional

### Required GitHub Secrets

Auto-provisioned by this pipeline:
- [x] `AWS_DEPLOY_ROLE_ARN`
- [x] `AWS_REGION`
- [x] `CLOUDFRONT_DISTRIBUTION_ID`
- [x] `S3_BUCKET_NAME`
