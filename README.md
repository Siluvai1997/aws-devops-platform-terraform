# AWS DevOps Platform Automation with Terraform
This repository provisions an AWS DevOps platform using Terraform to support Java application delivery through a CI/CD approach.
The main idea behind this project is to separate **platform engineering responsibilities** from **application development responsibilities**.
- Platform engineers use this repository to provision the AWS CI/CD foundation and shared DevOps services.
- Developers focus on building and updating application code in a separate Java source repository.
- When developers push code changes to the application repository, the AWS pipeline services provisioned by this platform handle the CI/CD workflow.

This project demonstrates how to build a reusable AWS delivery platform instead of manually creating CI/CD services for every new application.

---

## Project goal
The goal of this project is to provide a standardized AWS DevOps platform where:
- Terraform provisions the shared CI/CD infrastructure
- Java application teams can use a pre-built delivery platform
- code changes can move through an automated CI/CD process
- supporting services such as code quality and artifact management are already integrated

This helps reduce manual setup effort and improves consistency across application delivery workflows.

---

## Architecture overview

```text
Developer
   |
   | Push code changes
   v
Private Java Application Repository
   |
   | Source change trigger
   v
AWS CodeCommit / Pipeline Source Stage
   |
   v
AWS CodeBuild
   |-- Validation / Build
   |-- Code Quality Checks
   |-- Artifact Packaging
   v
AWS CodePipeline
   |
   v
Application Delivery Workflow

---------------------------------------------------------

Terraform Platform Repository
   |
   | Provisions
   v
- CodeCommit
- CodeBuild
- CodePipeline
- IAM roles and policies
- S3 backend and logging buckets
- DynamoDB state locking
- SNS notifications
- SonarQube
- Nexus
- Project-specific delivery modules
```
---

## What this repository provisions
This repository is organized into multiple Terraform layers.

### Layer 1 – Core AWS DevOps foundation
The root layer provisions the shared platform components used for infrastructure delivery and CI/CD orchestration.
It includes:
- AWS CodeCommit
- AWS CodeBuild
- AWS CodePipeline
- Amazon S3 for Terraform backend and logging
- Amazon DynamoDB for Terraform state locking
- AWS IAM roles and policies
- Amazon SNS notifications
- SonarQube
- Nexus

This layer acts as the reusable DevOps foundation.

---

### Layer 2 – Project delivery modules
The project-specific modules provision the resources needed for Java application delivery workflows.
These modules are organized under:
- `modules/project1`
- `modules/project2`

They extend the shared platform and support project-level CI/CD components such as repository integration, build configuration, pipeline stages, access control, and delivery-related resources.

---

### Layer 3 – Application delivery flow
The actual Java application source code is maintained in a separate repository.
Once the platform is provisioned:
1. A developer pushes code changes to the Java application repository.
2. The configured AWS CI/CD services are triggered.
3. The application moves through build, quality, artifact, and delivery stages.
4. The platform handles the operational CI/CD flow so the developer can focus on application development.

> Note: This repository provisions the **platform and delivery foundation**.  
> The Java application source code itself is stored in a separate private repository.

---

## Repository structure

```text
.
├── main.tf
├── config.tf
├── buildspec_terraform_validation.yml
├── buildspec_terraform_plan.yml
├── buildspec_terraform_apply.yml
└── modules
    ├── root
    │   ├── bootstrap
    │   ├── codebuild
    │   ├── codecommit
    │   ├── codepipeline
    │   ├── sns
    │   ├── sonarqube
    │   └── nexus
    ├── project1
    │   ├── bootstrap
    │   ├── codebuild
    │   ├── codecommit
    │   ├── codepipeline
    │   ├── iam
    │   └── sns
    └── project2
        ├── bootstrap
        ├── codebuild
        ├── codecommit
        ├── codepipeline
        └── ecr
```

---

## CI/CD stages for Terraform platform provisioning
This repository includes separate buildspec files for a staged Terraform delivery process.

### Validation stage
Uses `buildspec_terraform_validation.yml`

Purpose:
- install Terraform
- install TFLint
- validate Terraform configuration
- run linting checks before planning or applying changes

### Plan stage
Uses `buildspec_terraform_plan.yml`

Purpose:
- initialize Terraform
- validate the configuration
- generate a Terraform execution plan

### Apply stage
Uses `buildspec_terraform_apply.yml`

Purpose:
- initialize Terraform
- apply the Terraform configuration
- provision the AWS DevOps platform resources

This approach keeps the infrastructure provisioning workflow structured and repeatable.

---

## Key features
- Terraform-based AWS platform provisioning
- Modular Infrastructure as Code design
- Remote Terraform state management using S3 and DynamoDB
- AWS-native CI/CD foundation using CodeCommit, CodeBuild, and CodePipeline
- IAM-based access control for pipeline execution
- SNS-based notifications
- SonarQube integration for code quality workflows
- Nexus integration for artifact management workflows
- Separate project modules for Java delivery use cases
- Platform-oriented design that supports developer self-service through CI/CD automation
---

## Tech stack
- Terraform
- AWS CodeCommit
- AWS CodeBuild
- AWS CodePipeline
- Amazon S3
- Amazon DynamoDB
- AWS IAM
- Amazon SNS
- Amazon ECR
- SonarQube
- Nexus
- Java
---

## Example use case
A development team wants to deliver a Java application through a standardized AWS CI/CD workflow.
Instead of manually creating repositories, build projects, pipelines, IAM roles, backend storage, notifications, and supporting services for every application, this repository provisions the reusable delivery platform once.

After that:
- platform engineers manage the shared CI/CD foundation
- developers work only in their application repository
- application changes flow through the pre-built pipeline automatically

This improves consistency, reduces repeated setup effort, and supports a cleaner separation between platform and application responsibilities.

---

## Why this project matters
This project demonstrates:
- AWS platform engineering
- DevOps automation
- Infrastructure as Code using Terraform
- CI/CD foundation provisioning
- reusable delivery platform design
- support for Java application deployment workflows

It reflects a platform-first approach where developers focus on code, while the platform handles the delivery pipeline.

---
## Getting started

### Prerequisites
- AWS account
- Terraform installed
- AWS CLI configured
- permissions to create CI/CD, IAM, storage, and related AWS resources

### Basic steps
1. Clone the repository
2. Review `config.tf`
3. Review `main.tf`
4. Update backend and environment-specific values as needed
5. Run Terraform init
6. Run Terraform plan
7. Run Terraform apply

Example:
```bash
terraform init
terraform plan
terraform apply
```
---

## Future improvements
- Add environment separation for dev, test, and prod
- Add diagrams for application onboarding flow
- Modernize Terraform and provider versions
- Add module-level documentation
- Add automated testing for Terraform modules
- Add deployment target documentation for application delivery
---
