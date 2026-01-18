# AWS Static Portfolio Website Demo

## Overview

This repository contains a simple static website hosted on an AWS S3 bucket, configured for static website hosting and public access. The infrastructure is provisioned using **AWS CloudFormation** (Infrastructure as Code).

The goal of this project is to demonstrate:
- Practical AWS skills (S3 static hosting, CloudFormation).
- Modern security best practices (policy-based access, no deprecated ACLs).
- Clean documentation and responsible resource management.
- Effective use of AI tools in development.

**Live Website** (after deployment):  
http://your-bucket-name.s3-website.your-region.amazonaws.com  
*(Replace with your actual WebsiteURL from CloudFormation Outputs after deploying.)*

## Message to Future Employers

To my future employer,

I have just started this repository to demonstrate my commitment to developing and showcasing my skills, as well as my continuous improvement.

Hello! 😊

I am using Grok (built by xAI) as my development companion to also show my willingness to embrace and leverage AI tools effectively.

Thank you for considering my application!

## Project Files

- `index.html` – The static webpage content.
- `s3-static-site.yaml` – CloudFormation template that creates and configures the S3 bucket (modern best practices: OwnershipControls, PublicAccessBlockConfiguration, public policy).
- `README.md` – This documentation file.

## Full Deployment Instructions

### Prerequisites
- AWS account with an IAM user (never use root for daily work).
- IAM user has sufficient permissions (AdministratorAccess for learning, or specific CloudFormation + S3 permissions).
- AWS CLI installed and configured with your IAM credentials (`aws configure`).
- Git (optional, for version control).

### Step-by-Step Deployment

1. **Clone or download** this repository to your local machine.

2. **Choose a globally unique bucket name**:
   - Lowercase letters, numbers, hyphens only.
   - 3–63 characters.
   - Example: `my-portfolio-2026-jan18-unique-xyz123`

3. **Deploy the CloudFormation stack** (this creates the bucket and configures it):

   ```bash
   aws cloudformation create-stack \
     --stack-name my-portfolio-site-stack \
     --template-body file://s3-static-site.yaml \
     --parameters ParameterKey=BucketName,ParameterValue=your-unique-bucket-name-here

4. **Wait for completion**
    - Check status: aws cloudformation describe-stacks --stack-name my-portfolio-site-stack
    - Takes 1–2 minutes. Status should become CREATE_COMPLETE.

5. **Get the live website URL:**
    ```bash
    aws cloudformation describe-stacks \
      --stack-name my-portfolio-site-stack \
      --query "Stacks[0].Outputs"
Look for WebsiteURL in the output.

6. **Upload the static content:**
    ```bash
    aws s3 cp index.html s3://your-unique-bucket-name/

7. **Open the website in your browser using the WebsiteURL. Your portfolio page is now live!**

##  Cleanup / Deletion Instructions (Always Do This When Finished)

Responsible resource management is critical in cloud environments.

1. **(Optional) Remove uploaded files:**
    ```bash
    aws s3 rm s3://your-unique-bucket-name/index.html

2. **Delete the CloudFormation stack (automatically deletes the S3 bucket and all configurations):**
    ```bash
    aws cloudformation delete-stack --stack-name my-portfolio-site-stack

3. **Verify cleanup:**
    ```bash
    aws cloudformation describe-stacks --stack-name my-portfolio-site-stack

The stack should no longer exist. The bucket will be gone from the S3 console.

##  Technologies and Tools Used

- AWS Services:
    - Amazon S3 (static website hosting)
    - AWS CloudFormation (Infrastructure as Code)

- Development Tools:
    - VS Code (or PyCharm) with AWS Toolkit
    - Node.js (local preview, optional)
    - AWS CLI
    - Git / AWS CodeCommit (version control)

- Frontend:
    - HTML5 + CSS

- AI Assistance:
    - Grok (built by xAI) – used throughout planning, coding, debugging, and documentation.


##  Project Background
Created in January 2026 as part of my AWS hands-on learning and job preparation. This project started with basic IAM best practices, progressed through S3 static hosting, incorporated programmatic deployment options, and settled on CloudFormation for reproducible IaC. All steps were refined iteratively with AI guidance to ensure professional quality.Feel free to fork, modify, or use as inspiration for your own portfolio!

