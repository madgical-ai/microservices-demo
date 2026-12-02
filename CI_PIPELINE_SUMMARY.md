# CI/CD Pipeline Walkthrough

This document explains the GitHub Actions workflow that runs on push to `main` and pull requests targeting `main`. It automates code quality checks, testing, security scanning, container image build, and deployment to AWS ECS.

## Prerequisites

Before the pipeline can run successfully, the following must be in place:

- **Runtime & Tooling**:
  - Python 3.11 (used in validate, test, security jobs)
  - Node.js 22 and 20 (for frontend and auth-service Docker builds, but not used in CI directly)
  - Docker (for building images)
  - AWS CLI and jq (used in deployment steps)

- **Docker Base Images** (from Dockerfiles):
  - `python:3.11-slim` (data-service)
  - `node:22-alpine` (frontend)
  - `node:20-slim` (auth-service)

- **Exposed Ports**:
  - data-service: 3000
  - frontend: 3000
  - auth-service: 4000

- **System Packages**:
  - `wget` and `sudo` (used to install Trivy)
  - `jq` (used in deployment steps)

- **Environment Variables** (set in workflow):
  - `IMAGE_TAG` (set to commit SHA)
  - `AWS_REGION` (us-east-1)
  - `PYTHON_VERSION` (3.11)
  - `IMAGE_NAME` (microservices-dem-dev-ecr-200772)

- **Secrets** (must be configured in GitHub repository):
  - `AWS_DEPLOY_ROLE_ARN` – IAM role to assume for AWS operations
  - `ECR_REPOSITORY_URL` – ECR repository URL
  - `ECS_TASK_FAMILY` – ECS task definition family
  - `ECS_SERVICE_NAME` – ECS service name
  - `ECS_CLUSTER_NAME` – ECS cluster name
  - `CONTAINER_NAME` – Container name in task definition

- **AWS Permissions**:
  - The IAM role must have permissions to: ECR push/pull, ECS describe/update services, and task definition operations.

- **Repository Structure**:
  - `data-service/Dockerfile` must exist (used in build job).
  - `requirements.txt` at root (used in validate/test/security jobs).
  - Test files under `tests/` with pattern `test_*.py`.

## Pipeline Stages

### 1. Validate (lint & type-check)
- **Purpose**: Ensure code syntax and type correctness.
- **Steps**:
  - Checkout code.
  - Set up Python 3.11.
  - Install dependencies from `requirements.txt`.
  - Run `py_compile` on all Python files (lint).
  - Run a placeholder type check (currently just echoes).
- **Note**: The lint step is skipped when running locally with `act` (env `ACT`).

### 2. Test (unit, integration, coverage)
- **Purpose**: Run tests and generate coverage reports.
- **Steps**:
  - Checkout, setup Python, install dependencies.
  - Run unit tests with `unittest`.
  - Run integration tests (placeholder).
  - Run coverage using `coverage` and generate XML report.
  - Upload test artifacts (test results, coverage) as a GitHub artifact.
- **Note**: Artifacts are uploaded even if tests fail (using `if: always()`).

### 3. Security (SAST, deps, secrets)
- **Purpose**: Scan for vulnerabilities and secrets.
- **Steps**:
  - Checkout, setup Python, install dependencies.
  - Install security tools: `trufflehog`, `semgrep`, and `trivy` (via .deb package).
  - Run Trivy filesystem scan for HIGH/CRITICAL vulnerabilities.
  - Run TruffleHog to scan for secrets (only verified, fails on findings).
  - Run Semgrep with auto config for code scanning.
- **Note**: Secret scan is skipped when running locally with `act`.

### 4. Build (build, push & scan image)
- **Purpose**: Build Docker image, push to ECR, and scan it.
- **Triggers**: Only on push to main or manual workflow dispatch (not on PRs).
- **Depends on**: validate, test, security (all must pass).
- **Steps**:
  - Checkout code.
  - Configure AWS credentials using OIDC (assume role).
  - Login to Amazon ECR.
  - Build Docker image from `data-service/Dockerfile`.
  - Tag image with commit SHA and `latest`.
  - Push both tags to ECR.
  - Scan the image with Trivy (fail on HIGH/CRITICAL).
  - Upload build artifacts (reports, dist) if any.
- **Note**: The image name is hardcoded; ensure it matches the ECR repo.

### 5. Deploy to Staging
- **Purpose**: Deploy the built image to staging ECS service.
- **Triggers**: Same as build (push or dispatch).
- **Depends on**: build.
- **Steps**:
  - Checkout, configure AWS credentials, login to ECR.
  - Download current task definition.
  - Render new task definition with the new image.
  - Deploy to ECS service and wait for stability.
  - Run health check and smoke test (placeholders).
  - Upload artifacts.

### 6. Deploy to Production
- **Purpose**: Deploy to production after staging succeeds.
- **Depends on**: deploy-staging.
- **Steps**: Similar to staging, but with production environment and health checks.
- **Note**: No manual approval gate; automatic on push to main.

### 7. Rollback
- **Purpose**: Automatically trigger if production deployment fails.
- **Triggers**: `if: failure()` on the deploy-production job.
- **Steps**:
  - Configure AWS credentials.
  - Force a new deployment of the ECS service (this does not actually rollback to a previous image; it just restarts the service).
- **Note**: This is a basic rollback; consider implementing a proper rollback to previous task definition.

### 8. Post-deploy Notification
- **Purpose**: Placeholder for post-deployment notifications.
- **Triggers**: Always after deploy-production (even on failure).
- **Steps**: Echo a message.

## How Stages Connect

- **PRs**: Only validate, test, and security run (build and deploy are skipped).
- **Push to main**: All stages run sequentially: validate → test → security → build → deploy-staging → deploy-production → post-deploy. If deploy-production fails, rollback runs.
- **Concurrency**: Only one run per branch at a time; new runs cancel in-progress ones.

## Important Notes
- Several steps are placeholders (type_check, integration_test, health checks, smoke tests) and need real implementation.
- The rollback step is not a true rollback; it just forces a new deployment.
- Security scans may produce false positives; review and adjust thresholds if needed.
- Ensure all secrets are set in GitHub repository settings before running the pipeline.

### Required GitHub Secrets

Auto-provisioned by this pipeline:
- [x] `AWS_DEPLOY_ROLE_ARN`
- [x] `AWS_REGION`
- [x] `CONTAINER_NAME`
- [x] `ECR_REPOSITORY_URL`
- [x] `ECS_CLUSTER_NAME`
- [x] `ECS_SERVICE_NAME`
- [x] `ECS_TASK_FAMILY`
