# blue-green-prod-deployment


## Project Overview

![blue-green FINAL](https://github.com/user-attachments/assets/837fa174-e784-4d3b-bbfc-e4c0dbaee5ad)


This repository contains the configuration and infrastructure code for a complete CI/CD pipeline with Blue-Green deployment strategy. The solution is designed to ensure zero-downtime deployments with built-in rollback capabilities for a Java-based application deployed on Kubernetes.

## Architecture

The pipeline consists of the following components:

1. **CI/CD Pipeline** - Jenkins-based continuous integration and deployment pipeline
2. **Infrastructure as Code** - AWS infrastructure provisioned using Terraform
3. **Containerization** - Docker-based application packaging
4. **Orchestration** - Kubernetes deployment on AWS EKS
5. **Blue-Green Deployment** - Traffic switching between environments with automated health check rollbacks

## CI/CD Pipeline Stages

| Stage | Description |
|-------|-------------|
| Tool Install | Prepare pipeline environment with required tools |
| Git Checkout | Pull application source code from Git repository |
| Maven Build | Compile and package Java application |
| SonarQube Analysis | Static code analysis for quality and security |
| Trivy File Scan | Scan application files for vulnerabilities |
| Docker Build | Create container image for application |
| Trivy Image Scan | Scan container image for vulnerabilities |
| Docker Push Image | Push container images to registry (Blue & Green variants) |
| Deploy MySQL DB | Deploy/update MySQL database instance |
| Deploy App SVC | Deploy Kubernetes service and load balancer |
| Deploy to Kubernetes | Deploy application to Kubernetes cluster |
| Switch Traffic | Switch traffic between Blue and Green environments |
| Deployment Verification | Verify successful deployment with health checks |

## Blue-Green Deployment Strategy

The deployment uses a Blue-Green strategy with the following characteristics:

- Two identical environments (Blue and Green)
- Only one environment active at a time
- New deployments go to the inactive environment
- Traffic is switched after successful deployment
- Automatic rollback if health checks fail
- Shared database across both environments


## Monitoring and Rollback

The system includes:
- Automated health checks after deployment
- Automatic rollback on deployment failure
- Transparent switching between environments

## Security Features

- SonarQube code quality analysis
- Trivy vulnerability scanning for both files and container images
- Secure pipeline with credential management
