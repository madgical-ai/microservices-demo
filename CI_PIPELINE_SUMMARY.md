# CI/CD Pipeline Walkthrough

This document explains the GitHub Actions workflow that runs on push to `main` and pull requests targeting `main`. It covers validation, testing, security, container build, and deployment to AWS ECS.

## Prerequisites

Before the pipeline can run successfully, the following must be in place:

- **Runtime & Tooling**:
  - Python 3.11 (used in validate, test, security jobs)
  - Node.js 22 and 20 (for frontend and auth-service Docker builds, but not used in this workflow directly)
  - Docker (for build job)
  - AWS CLI (for deploy jobs)

- **Docker Base Images** (from Dockerfiles):
  - `python:3.11-slim` (data-service)
  - `node:22-alpine` (frontend)
  - `node:20-slim` (auth-service)

- **Exposed Ports**:
  - data-service: 8000
  - frontend: 80
  - auth-service: 4000

- **System Packages**:
  - `jq` (used in deploy jobs to process task definitions)
  - `git` (for checkout and file listing)

- **Environment Variables** (set in workflow):
  - `AWS_REGION: us-east-1`
  - `IMAGE_TAG: ${{ github.sha }}`
  - `PYTHON_VERSION: '3.11'`

- **Secrets** (must be configured in GitHub repository settings):
  - `AWS_DEPLOY_ROLE_ARN` — IAM role ARN for AWS credentials
  - `ECR_REPOSITORY_URL` — ECR repository URL (e.g., `123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app`)
  - `ECS_TASK_FAMILY` — ECS task definition family name
  - `ECS_SERVICE_NAME` — ECS service name
  - `ECS_CLUSTER_NAME` — ECS cluster name
  - `CONTAINER_NAME` — Container name in the task definition

- **Build Args**: None explicitly defined in the workflow; Docker build uses default context.

## Pipeline Stages

### 1. Validate (lint & type-check)
- **Purpose**: Ensure code quality and basic syntax correctness.
- **Steps**:
  - Checkout code.
  - Set up Python 3.11.
  - Install dependencies from `requirements.txt`.
  - Run `py_compile` on all Python files (skipped if `ACT` env var is set, e.g., local testing).
  - Placeholder for type checking (currently just echoes).
- **Why**: Catches syntax errors early and enforces basic code hygiene.

### 2. Test (unit, integration, coverage)
- **Purpose**: Run automated tests and collect coverage.
- **Steps**:
  - Checkout, set up Python, install dependencies.
  - Run unit tests via `unittest` discovery.
  - Placeholder for integration tests (echo).
  - Placeholder for coverage (echo, skipped if `ACT`).
  - Upload test artifacts (test results and coverage) even on failure.
- **Why**: Verifies functionality and tracks code coverage.

### 3. Security (SAST, deps, secrets)
- **Purpose**: Identify vulnerabilities and secrets in the codebase.
- **Steps**:
  - Checkout, set up Python, install dependencies.
  - Install security tools: `semgrep` and `ruff`.
  - Run Trivy filesystem scan (HIGH/CRITICAL severity, fails on findings).
  - Run Gitleaks secret scan (fails on findings).
  - Run Semgrep with auto config.
- **Why**: Ensures no known vulnerabilities or leaked secrets are introduced.

### 4. Build, push & scan image
- **Purpose**: Build Docker image, push to ECR, and scan the image.
- **Triggers**: Only on push to `main` or manual dispatch (not on PRs).
- **Depends on**: `test` and `security` jobs.
- **Steps**:
  - Checkout.
  - Configure AWS credentials using OIDC role.
  - Login to Amazon ECR.
  - Set up Docker Buildx.
  - Build and push image with tags: `$IMAGE_TAG` and `latest`.
  - Scan the pushed image with Trivy (HIGH/CRITICAL, fails on findings).
  - Upload build artifacts (reports, dist).
- **Why**: Produces a deployable container and ensures it is secure.

### 5. Deploy to staging
- **Purpose**: Deploy the built image to the staging environment.
- **Triggers**: Same as build (push or manual dispatch).
- **Depends on**: `build`.
- **Steps**:
  - Checkout, configure AWS credentials, login to ECR.
  - Download current ECS task definition.
  - Render task definition with the new image.
  - Deploy to ECS service (waits for stability).
  - Run staging health check and smoke test (placeholders).
  - Upload artifacts.
- **Why**: Validates the deployment in a safe environment before production.

### 6. Deploy to production
- **Purpose**: Deploy the image to production after staging succeeds.
- **Depends on**: `deploy-staging`.
- **Steps**: Similar to staging, but with production health check and smoke test.
- **Why**: Releases the application to end users.

### 7. Rollback on production deploy failure
- **Purpose**: Automatically rollback to the `latest` image if production deployment fails.
- **Triggers**: Runs only if `deploy-production` fails.
- **Steps**:
  - Checkout, configure AWS, login to ECR.
  - Download task definition, render with `latest` image.
  - Deploy the `latest` image to ECS.
  - Force a new deployment to ensure rollback.
- **Why**: Minimizes downtime by reverting to the last known good image.

### 8. Post-deploy notification
- **Purpose**: Placeholder for post-deployment notifications (e.g., Slack, email).
- **Triggers**: Always runs after `deploy-production` (even on failure).
- **Steps**: Echo placeholder.
- **Why**: Can be extended to notify teams of deployment status.

## How Stages Connect

- **PRs**: Only `validate`, `test`, and `security` run. This gives quick feedback without deploying.
- **Push to main**: All stages run sequentially: validate → test → security → build → deploy-staging → deploy-production → post-deploy. If production fails, rollback runs.
- **Concurrency**: Only one run per branch at a time; new runs cancel in-progress ones.

## Notes
- Many steps are placeholders (e.g., type_check, integration_test, health checks). These should be replaced with real commands.
- The rollback uses the `latest` tag, so ensure that tag always points to a stable image.
- Security scans are strict (fail on HIGH/CRITICAL) — keep dependencies updated.

For questions, contact the DevOps team.

### Required GitHub Secrets

Auto-provisioned by this pipeline:
- [x] `AWS_DEPLOY_ROLE_ARN`
- [x] `AWS_REGION`
- [x] `CONTAINER_NAME`
- [x] `ECR_REPOSITORY_URL`
- [x] `ECS_CLUSTER_NAME`
- [x] `ECS_SERVICE_NAME`
- [x] `ECS_TASK_FAMILY`
