# CI/CD Pipeline Walkthrough

This pipeline builds, tests, secures, and deploys an Nginx-based static/web app to AWS EC2 via SSM, triggered on `push`/`pull_request` to `main` and manual `workflow_dispatch`.

## Prerequisites

- **Runtime/Base Image**: `nginx:1.27.4-alpine` (serves app content; no app runtime like Node/Python needed beyond what's baked into the image)
- **Exposed Port**: `80` (container) → mapped to host port `80` in staging/production
- **Dockerfile ENV vars**: `NGINX_PORT` (ensure this is set/consistent with `CONTAINER_PORT=80` used by CI)
- **CI Runner**: `ubuntu-latest` (GitHub-hosted) for all jobs
- **Tooling used via Docker (no host install needed)**: Hadolint, Trivy, TruffleHog, Semgrep, Docker Buildx
- **AWS CLI + SSM Agent**: Required on the target EC2 instance (pipeline auto-installs Docker there if missing)
- **Required GitHub Secrets**:
  - `AWS_DEPLOY_ROLE_ARN` — IAM role assumed via OIDC for AWS access
  - `AWS_REGION` — target AWS region for STS/SSM (note: also hardcoded as `us-east-1` in `env.AWS_REGION`)
  - `EC2_INSTANCE_ID` — target deploy host
  - `GHCR_USER`, `GHCR_TOKEN` — credentials for the EC2 instance to pull from GHCR
  - `GITHUB_TOKEN` — auto-provided, used to push images to GHCR from the runner
- **Required GitHub Environments**: `staging`, `production` (used for environment-scoped secrets/protection rules)
- **Permissions**: workflow requests `contents: read`, and per-job `packages: write` / `id-token: write` for OIDC + GHCR push

## Job-by-Job Breakdown

### 1. Validate
Runs Hadolint against the `Dockerfile` to catch bad practices (skipped under `act`). A placeholder type-check step runs unconditionally. This is the first gate — catches Dockerfile issues before anything is built.

### 2. Test
Builds the Docker image using Buildx, runs it locally mapping port 80, and curls `http://localhost:80` to confirm the container serves traffic. Also runs placeholder integration/coverage steps and uploads whatever's in the repo root as `test-results` artifacts. The test container is always torn down (`if: always()`).

### 3. Security
Runs three scanners in parallel steps, all via Docker (no pre-installed tools needed):
- **Trivy** — filesystem dependency scan (HIGH/CRITICAL)
- **TruffleHog** — verified secret detection (fails build if found; skipped under `act`)
- **Semgrep** — SAST with auto config
Uploads anything under `reports/**` or `dist/**` as artifacts (warns if absent — likely a no-op unless those dirs are populated elsewhere).

### 4. Build (needs: validate, test, security)
Only runs on `push`/`workflow_dispatch` (not PRs). Rebuilds the image, tags it as both `:<sha>` and `:latest`, scans the **built image** with Trivy Action (fails on CRITICAL/HIGH — stricter gate than the filesystem scan), then logs into GHCR and pushes both tags.

### 5. Deploy Staging (needs: build)
Assumes an AWS IAM role via OIDC, then sends an SSM `RunShellScript` command to the EC2 instance to:
1. Ensure Docker is installed/running
2. Log into GHCR and pull the new image
3. Start it as `app-staging-new`, health-check via `curl`/`wget` inside the container
4. Stop/remove the old `app-staging` container and promote the new one under that name, binding host:container port 80:80
5. Prune dangling images

Polls SSM command status up to 5 minutes before failing. Followed by a redundant health-check step and a placeholder smoke test.

### 6. Deploy Production (needs: deploy-staging)
Identical flow to staging, targeting container name `app` instead of `app-staging`. Only runs after staging succeeds — acts as the gate between environments (though there's no manual approval step; add environment protection rules in GitHub if manual gating is desired).

### 7. Rollback (needs: deploy-production, if: failure())
Triggers only if any upstream job failed. Computes the previous commit's SHA (`HEAD~1`) and redeploys that image tag to the `app` container via the same SSM pattern. **Caveat**: assumes the previous commit's image was already pushed to GHCR — won't work correctly on first deploy or squashed history.

### 8. Post-deploy (needs: deploy-production, if: always())
Runs regardless of outcome. If production deploy succeeded, queries the EC2 instance via SSM for the running container's status (`docker ps`) and prints it. Always prints the final `deploy-production` result as a simple notification — this is a stub; wire in Slack/email/webhook here if real notifications are needed.

## How It Connects
```
validate ─┐
test      ├─► build ─► deploy-staging ─► deploy-production ─┬─► post-deploy
security ─┘                                                   └─► rollback (on failure)
```
Every stage gates the next; failures short-circuit deployment, and production failures trigger automatic rollback to the prior image.

### Required GitHub Secrets

Auto-provisioned by this pipeline:
- [x] `AWS_DEPLOY_ROLE_ARN`
- [x] `AWS_REGION`
- [x] `DEPLOYMENT_NAME`
- [x] `EC2_INSTANCE_ID`
- [x] `GHCR_TOKEN`
- [x] `GHCR_USER`
