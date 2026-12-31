# Module 06: AWS DevOps & CI/CD

Automated static-site deployment pipeline built with **GitHub Actions** and **Amazon S3** in `ap-south-1`.

## Overview
- **Repository:** `likithm617-rgb/module06-aws-devops-cicd`
- **Workflow File:** `.github/workflows/deploy.yml`
- **Target Bucket:** `s3://likith-portfolio-s3-2027/index.html`
- **AWS Region:** `ap-south-1`

## Pipeline Triggers
- **Pull Request → `main`:** Runs validation only (`test -f index.html`).
- **Push → `main`:** Runs validation, authenticates to AWS via GitHub Secrets, and deploys `index.html` to S3.

## Required GitHub Secrets
Configured under **Settings → Secrets and variables → Actions**:
- `AWS_ACCESS_KEY_ID` (scoped IAM user with `s3:PutObject`, `s3:GetObject`, `s3:ListBucket` on `likith-portfolio-s3-2027`)
- `AWS_SECRET_ACCESS_KEY`

## Deployment Workflow
1. Checkout repository (`actions/checkout@v4`)
2. Validate required file (`index.html`)
3. Configure AWS credentials (`aws-actions/configure-aws-credentials@v4`, region `ap-south-1`)
4. Upload `index.html` to `s3://likith-portfolio-s3-2027/index.html`

## Rollback Procedure
To revert a bad deployment without rewriting Git history:
```bash
git revert HEAD --no-edit
git push origin main
