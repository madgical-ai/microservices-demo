# CI/CD Pipeline Walkthrough

This document explains the CI/CD pipeline for developers, covering each job's purpose, how stages connect, and what's needed to run it.

## Prerequisites

### Runtime & Tooling
- **Python 3.11** (for validate, test, security jobs)
- **Node.js 22** (for frontend Docker build)
- **Node.js 20** (for auth-service Docker build)
- **Docker** (for build job)
- **AWS CLI** (for deployment jobs)

### Docker Base Images
- `python:3.11-slim` (data-service)
- `node:22-alpine` (frontend)
- `node:20-slim` (auth-service)

### Exposed Ports
- data-service: 3000
- frontend: 3000
- auth-service: 4000
- Workflow uses container port 4000, host port 80

### Required Environment Variables
- `AWS_REGION`: us-east-1
- `IMAGE_TAG`: GitHub SHA
- `ECR_REPOSITORY_URL`: 663505294625.dkr.ecr.us-east-1.amazonaws.com/microservices-dem-dev-ecr-200772
- `CONTAINER_PORT`: 4000
- `HOST_PORT`: 80

### Required Secrets
- `AWS_DEPLOY_ROLE_ARN`: IAM role for AWS credentials
- `ECS_TASK_FAMILY`: ECS task definition family
- `ECS_SERVICE_NAME`: ECS service name
- `ECS_CLUSTER_NAME`: ECS cluster name
- `CONTAINER_NAME`: Container name in task definition

### System Packages
- `jq` (for task definition JSON processing)
- `trivy` (installed via pip in security job)
- `semgrep` (installed via pip in security job)
- `trufflehog` (installed via pip in security job)

## Pipeline Overview

The pipeline runs on pushes to `main` and pull requests targeting `main`. It uses concurrency control to cancel in-progress runs for the same branch.

## Job Breakdown

### 1. Validate (lint & type-check)
- **Purpose**: Ensure code quality and syntax correctness
- **Steps**: Checkout → Setup Python → Cache pip → Install deps → Compile Python files → Type-check placeholder
- **Runs on**: All pushes and PRs
- **Note**: Uses `py_compile` for syntax checking; type-check is a placeholder

### 2. Test (unit, integration, coverage)
- **Purpose**: Verify functionality through automated tests
- **Steps**: Checkout → Setup Python → Cache pip → Install deps → Run unit tests → Integration test placeholder → Coverage placeholder → Upload artifacts
- **Runs on**: All pushes and PRs
- **Note**: Unit tests use `unittest` discovery; integration and coverage are placeholders

### 3. Security (SAST, deps, secrets)
- **Purpose**: Identify vulnerabilities and security issues
- **Steps**: Checkout → Setup Python → Cache pip → Install deps → Install security tools → Dependency scan (Trivy) → Secret scan (TruffleHog) → Code scan (Semgrep)
- **Runs on**: All pushes and PRs
- **Note**: Trivy fails on HIGH/CRITICAL vulnerabilities; TruffleHog only checks verified secrets

### 4. Build (build, push & scan image)
- **Purpose**: Create Docker image, push to ECR, and scan for vulnerabilities
- **Depends on**: validate, test, security (all must pass)
- **Runs on**: Push to main or manual dispatch
- **Steps**: Checkout → AWS credentials → ECR login → Docker Buildx → Build image → Tag as latest → Push to ECR → Image scan (Trivy) → Upload artifacts
- **Note**: Uses `data-service/Dockerfile`; image tagged with SHA and `latest`

### 5. Deploy-Staging
- **Purpose**: Deploy to staging ECS environment
- **Depends on**: build
- **Runs on**: Push to main or manual dispatch
- **Environment**: staging
- **Steps**: Checkout → AWS credentials → ECR login → Download task definition → Render with new image → Deploy to ECS → Health check placeholder → Smoke test placeholder → Upload artifacts
- **Note**: Waits for service stability before proceeding

### 6. Deploy-Production
- **Purpose**: Deploy to production ECS environment
- **Depends on**: deploy-staging
- **Runs on**: Push to main or manual dispatch
- **Environment**: production
- **Steps**: Same as staging but with production-specific checks
- **Note**: Requires staging deployment to succeed first

### 7. Rollback (on production deploy failure)
- **Purpose**: Automatically revert to previous task definition if production deployment fails
- **Depends on**: deploy-production (runs on failure)
- **Steps**: Checkout → AWS credentials → ECR login → Get previous revision → Update service → Wait for stability → Rollback placeholder
- **Note**: Decrements task definition revision by 1 and forces new deployment

### 8. Post-Deploy (notification)
- **Purpose**: Send notifications after deployment
- **Depends on**: deploy-production (runs always)
- **Steps**: Post-deploy placeholder
- **Note**: Currently a placeholder; implement actual notification logic

## Stage Connections

```
Validate → Test → Security → Build → Deploy-Staging → Deploy-Production
                                                          ↓ (on failure)
                                                      Rollback
                                                          ↓ (always)
                                                      Post-Deploy
```

## Important Notes

1. **PRs only run validate, test, and security** — no build or deployment
2. **Deployment requires push to main** or manual workflow dispatch
3. **Security scans can block the pipeline** if critical vulnerabilities are found
4. **Rollback is automatic** on production deployment failure
5. **Several steps are placeholders** (echo commands) and need real implementation
6. **Port mismatch**: Dockerfiles expose ports 3000/4000, but workflow uses container port 4000
7. **No test coverage threshold** is enforced
8. **Concurrency control** cancels in-progress runs for the same branch

### Required GitHub Secrets

Auto-provisioned by this pipeline:
- [x] `AWS_DEPLOY_ROLE_ARN`
- [x] `AWS_REGION`
- [x] `CONTAINER_NAME`
- [x] `ECR_REPOSITORY_URL`
- [x] `ECS_CLUSTER_NAME`
- [x] `ECS_SERVICE_NAME`
- [x] `ECS_TASK_FAMILY`
