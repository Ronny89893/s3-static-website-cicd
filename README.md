# AWS S3 Static Website Deployment with GitHub Actions (CI/CD)

![diagram](https://github.com/Ronny89893/s3-static-website-cicd/blob/e5b0a41da42dc34fa6d1a15c356fbd5d06000048/Screenshots/Diagram.png)

## 1. Project Overview
This project demonstrates how to host a static website using Amazon S3 and automate website deployment through GitHub Actions (CI/CD).

Whenever changes are pushed to the main branch of the GitHub repository, GitHub Actions automatically runs the deployment workflow and synchronizes the website files to the S3 bucket.

### Project objectives:
- Host a static website using Amazon S3.
- Configure AWS IAM Role with GitHub OIDC authentication.
- Set up GitHub Actions for automated deployment.
- Implement a basic CI/CD pipeline.
- Test automatic website updates after changes are committed.

## 2. Technologies Used

| Technology | Purpose |
| :--- | :--- |
| **GitHub** | Source code repository |
| **GitHub Actions** | CI/CD automation |
| **AWS IAM** | Access management |
| **AWS OIDC** | Secure authentication between GitHub and AWS |
| **AWS S3** | Static website hosting and file storage |
| **HTML** | Website development |

## 3. Project Architecture
The deployment process follows this workflow:
1. Developer updates website files in GitHub.
2. Changes are committed and pushed to the main branch.
3. GitHub Actions automatically triggers the deployment workflow.
4. GitHub authenticates with AWS using OIDC.
5. AWS IAM Role grants the required S3 permissions.
6. GitHub Actions synchronizes website files to Amazon S3.
7. The updated website becomes available through the S3 website endpoint.

## 4. AWS Configuration
### S3 Bucket
 - Bucket name: ronny-01122026
 - Region: ap-southeast-3
 - Hosting type: Static Website Hosting
 - Index document: index.html
 - Error document: error.html

### IAM Role
- Role name: gitlab-s3-demo-role
- Authentication method: GitHub OIDC
- Permissions:
 - s3:ListBucket
 - s3:PutObject
 - s3:DeleteObject

An inline IAM policy named GitHubActionsS3DeployPolicy was attached to the IAM Role.

### GitHub OIDC Configuration

The GitHub OIDC provider was configured in AWS IAM.

- Provider URL: https://token.actions.githubusercontent.com
- Audience: sts.amazonaws.com

The IAM Trust Policy allows the GitHub repository and main branch to assume the AWS IAM Role.

The repository uses GitHub's immutable OIDC subject format, which includes the repository owner ID and repository ID.

## 5. GitHub Actions Configuration
A workflow file was created at:
 .github/workflows/deploy.yml

The workflow performs the following tasks:
1. Checks out the GitHub repository.
2. Configures AWS credentials using OIDC.
3. Synchronizes website files to the S3 bucket.

The AWS Role ARN is stored securely as a GitHub repository secret named AWS_ROLE_ARN.

No permanent AWS access keys are required.

### 6. Deployment Workflow

The workflow is triggered whenever code is pushed to the main branch.
```
name: Deploy Website to S3

on:
  push:
    branches:
      - main

permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    name: Deploy to S3
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: ap-southeast-1

      - name: Deploy files to S3
        run: |
          aws s3 sync . s3://ronny-01122026/ \
            --exclude ".git/*" \
            --exclude ".github/*" \
            --delete
```

## 7. Testing and Verification

The following tests were performed successfully:
| Test | Result |
| :--- | ---: |
| **GitHub repository created** | Passed |
| **HTML files uploaded to GitHub** | Passed |
| **AWS IAM Role configured** | Passed |
| **GitHub OIDC authentication** | Passed |
| **S3 deployment permissions configured** | Passed |
| **GitHub Actions workflow executed** | Passed |
| **Website files uploaded to S3** | Passed |
| **S3 Static Website Hosting enabled** | Passed |
| **Website accessed through S3 endpoint** | Passed |
| **Website updated after GitHub commit** | Passed |

### CI/CD Automation Test

To verify automatic deployment:

1. Updated the welcome message in index.html.
2. Committed the changes to the main branch.
3. GitHub Actions automatically triggered the workflow.
4. The deployment completed successfully.
5. Refreshed the S3 website endpoint.
6. Confirmed that the latest website version was displayed.

Result: Automatic deployment was successful.

## 8. Screenshots
![Homev1](https://github.com/Ronny89893/s3-static-website-cicd/blob/e417b4fa737243e6f2f32ec39fbf2de0ed2f18f3/Screenshots/Home.png)
![Homev2](https://github.com/Ronny89893/s3-static-website-cicd/blob/e417b4fa737243e6f2f32ec39fbf2de0ed2f18f3/Screenshots/Homev2.png)
![s3 Bucket](https://github.com/Ronny89893/s3-static-website-cicd/blob/e417b4fa737243e6f2f32ec39fbf2de0ed2f18f3/Screenshots/s3%20bucket.png)

## 9. Project Outcome

Successfully implemented an automated CI/CD pipeline using GitHub Actions and Amazon S3.

The project demonstrates how to:
- Host a static website on AWS.
- Configure secure GitHub-to-AWS authentication using OIDC.
- Manage AWS permissions through IAM Roles and policies.
- Automate website deployment using GitHub Actions.
- Update website content automatically after GitHub commits.

