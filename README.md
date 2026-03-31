# goit-neo-devops-lesson-8-9# GitOps CI/CD: Jenkins + Terraform + Helm + Argo CD

## Overview

This repository showcases the implementation of an end-to-end CI/CD pipeline built with Terraform, Jenkins, Helm, Argo CD, and AWS services such as Amazon EKS and Amazon ECR.

The goal of the project is to demonstrate a modern software delivery workflow based on GitOps principles. In this model, infrastructure is defined declaratively using Terraform, Continuous Integration tasks are handled by Jenkins, Continuous Deployment is orchestrated by Argo CD, and application releases are driven entirely by version-controlled changes stored in Git repositories.

## Architecture

### Infrastructure

- Remote Terraform state stored in Amazon S3 with state locking managed by DynamoDB
- A Virtual Private Cloud (VPC) containing both public and private subnets along with a NAT Gateway
- An Amazon EKS cluster configured with a managed node group
- An Amazon ECR repository used for storing Docker container images

### CI/CD

- Jenkins deployed to the EKS cluster using Helm charts
- A Jenkins pipeline that builds Docker images, pushes them to Amazon ECR, and updates image tags in Helm chart values stored in Git
- Argo CD installed on the EKS cluster via Helm
- An Argo CD Application configured to continuously watch the repository and synchronise changes with the Kubernetes cluster in line with GitOps practices

## Repository Structure

### Infrastructure repository  
`lesson-8-9-infra/`

- backend.tf  
- providers.tf  
- k8s_providers.tf  
- main.tf  
- variables.tf  
- outputs.tf  
- modules/  
  - s3-backend  
  - vpc  
  - ecr  
  - eks  
  - jenkins  
  - argo_cd  
- README.md  

### Helm charts repository  
`lesson-8-9-charts/`

- charts/  
  - django-app  

## Applying Terraform

### Prerequisites

- AWS CLI configured with `aws configure`
- Terraform version 1.5 or newer
- An AWS account with sufficient permissions to create the required infrastructure resources

### Steps

1. Change directory to the infrastructure repository:
   ```
   cd lesson-8-9-infra
   ```
2. Initialise the Terraform working directory:
   ```
   terraform init
   ```
3. Deploy the infrastructure:
   ```
   terraform apply
   ```

Running Terraform provisions the necessary AWS components, deploys Jenkins and Argo CD using Helm, and sets up an Argo CD Application to support a GitOps-driven deployment workflow.

## Testing the Jenkins Pipeline

1. After `terraform apply` completes successfully, Jenkins becomes available through a Kubernetes LoadBalancer service.
2. Retrieve the Jenkins admin password:
   ```
   terraform output jenkins_admin_password
   ```
3. Log in to the Jenkins web interface.
4. Run the pipeline, which will:
   - build the Docker image,
   - push the image to Amazon ECR,
   - update the image tag in the Helm chart stored in the Git repository.

## Verifying Deployment in Argo CD

1. Argo CD is also exposed via a Kubernetes LoadBalancer service.
2. Obtain the initial Argo CD admin password:
   ```
   terraform output argocd_initial_admin_password
   ```
3. Sign in to the Argo CD web UI.
4. Open the `django-app` Application, which continuously monitors the Helm chart repository.
5. When Jenkins commits updated Helm values to Git, Argo CD detects the change, synchronises the desired state, and deploys the new application version to the cluster automatically.

## Known Limitations

During local development, connections to the Kubernetes API server via `kubectl`, as well as through the Terraform Kubernetes and Helm providers, may occasionally fail. This is typically caused by DNS resolution problems related to the `*.eks.amazonaws.com` domain and depends on the configuration of the local network or router.

Even when this issue occurs, the infrastructure itself is created successfully:

- the EKS cluster reaches the `ACTIVE` state,
- the managed node group is provisioned and becomes `ACTIVE`,
- Jenkins and Argo CD are properly defined and installed through Terraform and Helm.

In CI environments, production networks, or when using public DNS resolvers such as `1.1.1.1`, the deployment works as expected.

## Cleanup

To avoid unnecessary AWS costs, all created resources can be removed by running:
```
terraform destroy
```

This command also deletes the S3 bucket and DynamoDB table that were used for storing and locking the Terraform state.

## Summary

This project illustrates how Infrastructure as Code with Terraform, Continuous Integration with Jenkins, and Continuous Deployment with Argo CD can be combined into a cohesive GitOps-based workflow on Amazon EKS. The resulting setup reflects a modern DevOps approach that enables automated, repeatable, and reliable software delivery.