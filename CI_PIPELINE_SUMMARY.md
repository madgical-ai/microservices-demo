# CI/CD Pipeline Walkthrough

This document explains the GitHub Actions workflow that validates, tests, scans, builds, and deploys the application to AWS ECS.

## Prerequisites

Before CI can run successfully, the following must be in place:

### Runtime & Toolchain
- **Python 3.11** (set via `PYTHON_VERSION` env) — used in validate, test, security jobs
- **Node.js** (for Docker builds only — `node:22-alpine` and `node:20-slim` base images)
- **Docker** with Buildx support (build job)
- **jq** (used in deploy jobs to process task definitions)

### Docker Base Images
- `python:3.11-slim` — used by `data-service/Dockerfile` (build job)
- `node:22-alpine` — used by `frontend/Dockerfile` (not built in this workflow)
- `node:20-slim` — used by `auth-service/Dockerfile` (not built in this workflow)

### Exposed Ports
- `data-service`: port **3000** (Dockerfile) — but `CONTAINER_PORT` env is set to **4000** (verify alignment)
- `frontend`: port **3000**
- `auth-service`: port **4000**

### Required Environment Variables (set in workflow)
- `IMAGE_TAG` = GitHub SHA
- `REGISTRY` = `ghcr.io`
- `AWS_REGION` = `us-east-1`
- `PYTHON_VERSION` = `3.11`
- `HOST_PORT` = `80`
- `CONTAINER_PORT` = `4000`

### Required Secrets
- `GITHUB_TOKEN` (auto-provided)
- `AWS_DEPLOY_ROLE_ARN` — IAM role for AWS credentials
- `ECS_TASK_FAMILY` — ECS task definition family name
- `ECS_SERVICE_NAME` — ECS service name
- `ECS_CLUSTER_NAME` — ECS cluster name
- `CONTAINER_NAME` — container name in the task definition

### System Packages / Dependencies
- Python dependencies from `requirements.txt` (installed in validate, test, security jobs)
- `semgrep` (installed via pip in security job)
- `trivy` (via action)
- `gitleaks` (via action)

### Permissions
- `contents: read` (all jobs)
- `id-token: write` (for AWS OIDC auth)
- `packages: write` (build job only, for GHCR push)

---

## Pipeline Stages

### 1. Validate (lint & type-check)
- **Purpose**: Catch syntax errors and type issues early.
- **Steps**:
  - Checkout code
  - Set up Python 3.11
  - Install dependencies from `requirements.txt`
  - Run `py_compile` on all tracked `.py` files (skipped when running locally with `act`)
  - Placeholder `type_check` step (currently just echoes)

### 2. Test (unit, integration, coverage)
- **Purpose**: Verify code correctness.
- **Steps**:
  - Checkout, Python setup, install dependencies
  - Run unit tests via `unittest discover`
  - Placeholder integration test step
  - Placeholder coverage step (skipped in `act`)
  - Upload test results and coverage as artifacts (even on failure)

### 3. Security (SAST, deps, secrets)
- **Purpose**: Identify vulnerabilities and leaked secrets.
- **Steps**:
  - Checkout, Python setup, install dependencies
  - **Trivy** filesystem scan (HIGH/CRITICAL severity, fails on findings)
  - **Gitleaks** secret scan (uses `GITHUB_TOKEN`)
  - **Semgrep** code scan (installed via pip, `--config=auto`)

### 4. Build (build, push & scan image)
- **Runs after**: validate, test, security all pass
- **Trigger**: push to `main` or manual dispatch (not on PRs)
- **Purpose**: Build Docker image, push to GHCR, scan for vulnerabilities.
- **Steps**:
  - Checkout, set up Buildx
  - Log in to GHCR using `GITHUB_TOKEN`
  - Normalize repository name to lowercase
  - Build & push image from `data-service/Dockerfile` with tags: `{sha}` and `latest`
  - **Trivy image scan** (HIGH/CRITICAL, fails on findings)
  - Upload build artifacts (reports, dist)

### 5. Deploy-Staging
- **Runs after**: build succeeds
- **Trigger**: push to `main` or manual dispatch
- **Environment**: `staging`
- **Purpose**: Deploy to staging ECS cluster.
- **Steps**:
  - Checkout
  - Configure AWS credentials via OIDC role assumption
  - Log in to Amazon ECR
  - Download current task definition from ECS
  - Render task definition with new image
  - Deploy to ECS (waits for service stability)
  - Placeholder health check and smoke test
  - Upload artifacts

### 6. Deploy-Production
- **Runs after**: deploy-staging succeeds
- **Trigger**: push to `main` or manual dispatch
- **Environment**: `production`
- **Purpose**: Deploy to production ECS cluster.
- **Steps**: Same as staging (download task def, render, deploy, health check, smoke test, upload artifacts).

### 7. Rollback (on production failure)
- **Runs after**: deploy-production **fails**
- **Purpose**: Attempt recovery by forcing a new deployment.
- **Steps**:
  - Configure AWS credentials
  - Force new deployment on the ECS service
  - Print ECS service events for debugging
- **Note**: This does NOT roll back to a previous image — it just restarts the current deployment.

### 8. Post-Deploy (notification)
- **Runs after**: deploy-production (always, even on failure)
- **Purpose**: Placeholder for notifications or post-deployment tasks.
- **Steps**: Echo placeholder.

---

## How Stages Connect

```
validate → test → security → build → deploy-staging → deploy-production → post-deploy
                                        ↓ (on failure)
                                      rollback
```

- **validate, test, security** run in parallel (no `needs` between them)
- **build** waits for all three to pass
- **deploy-staging** waits for build
- **deploy-production** waits for staging
- **rollback** triggers only if production deploy fails
- **post-deploy** always runs after production deploy

## Important Notes

- Several steps are placeholders (`echo`) and do not perform real checks — replace them with actual implementations.
- The build job only uses `data-service/Dockerfile`; frontend and auth-service Dockerfiles are not built.
- Port mismatch: Dockerfile exposes 3000, but `CONTAINER_PORT` is 4000 — verify ECS task definition port mappings.
- Rollback is minimal and does not revert to a previous image version.

### Required GitHub Secrets

Auto-provisioned by this pipeline:
- [x] `AWS_DEPLOY_ROLE_ARN`
- [x] `AWS_REGION`
- [x] `CONTAINER_NAME`
- [x] `ECR_REPOSITORY_URL`
- [x] `ECS_CLUSTER_NAME`
- [x] `ECS_SERVICE_NAME`
- [x] `ECS_TASK_FAMILY`
