# AWS Infrastructure Automation with Terraform

## Overview

This project demonstrates the deployment and management of AWS infrastructure using Terraform (Infrastructure as Code).

It provisions a custom AWS network environment, deploys an Ubuntu EC2 web server running Nginx, configures secure instance access through AWS Systems Manager (SSM), and stores Terraform state remotely in Amazon S3.

The project focuses on infrastructure automation, network configuration, IAM security, remote state management, and repeatable deployments.

## Architecture

```mermaid
flowchart TD
    Internet((Internet)) --> IGW[Internet Gateway]
    IGW --> RT[Public Route Table]
    RT --> PublicSubnet

    subgraph VPC["AWS VPC - 10.0.0.0/16"]
        PublicSubnet["Public Subnet - 10.0.1.0/24"]
        PrivateSubnet["Private Subnet - 10.0.2.0/24"]

        PublicSubnet --> EC2["EC2 - Ubuntu 24.04"]
        EC2 --> Nginx["Nginx Web Server"]
        SG["Security Group - HTTP 80"] --> EC2
    end

    SSM["AWS Systems Manager"] -.-> EC2
    IAM["IAM Role and Instance Profile"] -.-> EC2

    Terraform["Terraform"] --> VPC
    Terraform --> EC2
    Terraform --> IAM
    Terraform --> S3["Amazon S3 Remote State"]
```

### Network Design

- Custom VPC with CIDR `10.0.0.0/16`.
- Public subnet: `10.0.1.0/24`.
- Private subnet: `10.0.2.0/24`.
- Internet Gateway for public internet connectivity.
- Public Route Table with a default route to the Internet Gateway.
- Public subnet automatically assigns public IPv4 addresses to launched instances.

- The current deployment uses a single Availability Zone (`us-east-1a`) and is intended for learning, not high availability.
**Note:** The private subnet is provisioned but does not currently host any workloads or have NAT-based outbound internet connectivity.

## AWS Resources

| Resource | Purpose |
|---|---|
| Amazon VPC | Isolated network environment |
| Public Subnet | Hosts the web server |
| Private Subnet | Reserved for future private workloads |
| Internet Gateway | Internet connectivity |
| Route Table | Public routing configuration |
| Security Group | Controls inbound and outbound traffic |
| Amazon EC2 | Ubuntu web server |
| IAM Role | Grants EC2 permissions for SSM |
| IAM Instance Profile | Attaches the IAM role to EC2 |
| AWS Systems Manager | Secure instance management |
| Amazon S3 | Remote Terraform state storage |

## EC2 Configuration

- Operating System: Ubuntu Server 24.04 LTS.
- Instance Type: `t3.micro`.
- Storage: 8 GB encrypted GP3 EBS volume.
- Web Server: Nginx.
- Automated installation and configuration using Terraform `user_data`.

The web server displays a simple HTML page to verify successful deployment.

## Security Implementation

- EC2 access through AWS Systems Manager Session Manager.
- No inbound SSH (TCP port 22) rule.
- IAM Role with `AmazonSSMManagedInstanceCore`.
- Encrypted EBS root volume.
- HTTP inbound traffic allowed through the Security Group.
- S3 Block Public Access enabled on the remote state bucket.
- S3 server-side encryption enabled.
- S3 bucket versioning enabled.
- Terraform state locking using S3 lockfiles.

**Security consideration:** HTTP traffic on port 80 is publicly accessible in this learning project. Production deployments should use HTTPS, restrict access where appropriate, and implement additional security controls.

## Terraform Remote State

Terraform state is stored remotely in Amazon S3.

The backend configuration includes:

- S3 backend.
- Server-side encryption (SSE-S3).
- State versioning.
- State locking with `use_lockfile = true`.

### Create and Secure the S3 Backend Bucket

Before initializing Terraform, create an S3 bucket with a globally unique name:

```bash
aws s3api create-bucket \
  --bucket YOUR_UNIQUE_BUCKET_NAME \
  --region us-east-1

aws s3api put-bucket-versioning \
  --bucket YOUR_UNIQUE_BUCKET_NAME \
  --versioning-configuration Status=Enabled

aws s3api put-public-access-block \
  --bucket YOUR_UNIQUE_BUCKET_NAME \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true

aws s3api put-bucket-encryption \
  --bucket YOUR_UNIQUE_BUCKET_NAME \
  --server-side-encryption-configuration \
  '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'
```

### Configure the Terraform Backend

Update the S3 backend configuration in `provider.tf`:

- Replace the bucket name with your own bucket name.
- Update the AWS CLI profile if necessary.
- Keep the region consistent with your bucket location.

The IAM identity running Terraform must have the required S3 permissions to access the state file and manage the lockfile.

Then initialize Terraform:

```bash
terraform init
```

**Important:** The backend bucket must exist before running `terraform init`. Never commit AWS credentials, access keys, or sensitive `.tfvars` files to GitHub.

## Project Structure

```text
aws-terraform-infrastructure/
│
├── main.tf
├── provider.tf
├── variables.tf
├── outputs.tf
├── .gitignore
├── .terraform.lock.hcl
└── README.md
```

Sensitive and environment-specific files such as `terraform.tfvars` and Terraform state files are excluded from version control.

## Prerequisites

- AWS Account.
- AWS CLI configured with valid credentials.
- Terraform 1.10 or later (required for S3 lockfile support).
- An existing S3 bucket configured for the Terraform backend.
- Appropriate AWS IAM permissions.

## Deployment

### 1. Clone the repository

```bash
git clone https://github.com/aed9476-ar/aws-terraform-infrastructure.git
cd aws-terraform-infrastructure
```

### 2. Configure AWS credentials

Configure an AWS CLI profile and update the provider and backend profile settings in `provider.tf` if your profile name differs.

### 3. Configure Terraform variables

Create a local `terraform.tfvars` file with the desired environment-specific values.

Example:

```hcl
instance_type       = "t3.micro"
environment         = "learning"
vpc_cidr            = "10.0.0.0/16"
public_subnet_cidr  = "10.0.1.0/24"
private_subnet_cidr = "10.0.2.0/24"
availability_zone   = "us-east-1a"
allowed_http_cidr   = "0.0.0.0/0"
```

### 4. Initialize Terraform

```bash
terraform init
```

### 5. Format and validate

```bash
terraform fmt
terraform validate
```

### 6. Review the execution plan

```bash
terraform plan
```

### 7. Deploy the infrastructure

```bash
terraform apply
```

Review the execution plan and confirm the proposed changes before applying.

## Verification

Retrieve the deployment outputs:

```bash
terraform output
```

Test the web server using the generated website URL:

```bash
curl -I http://<EC2_PUBLIC_IP>
```

Expected result:

```text
HTTP/1.1 200 OK
```

Instance management can be performed through AWS Systems Manager Session Manager without requiring SSH access.

## Cleanup

To remove the infrastructure created by this project:

```bash
terraform destroy
```

Review the destruction plan carefully before confirming.

**Important:** The S3 backend bucket is a separate prerequisite and is not managed by this project's Terraform configuration. Destroying the infrastructure does not automatically delete the remote state bucket.

## Current Limitations and Future Improvements

- Deploy workloads across multiple Availability Zones.
- Add HTTPS using ACM and an Application Load Balancer.
- Introduce Docker-based application deployment.
- Add CI/CD automation using GitHub Actions.
- Deploy private workloads and evaluate secure outbound connectivity.
- Implement monitoring and alerting using Amazon CloudWatch.
- Improve network segmentation and security controls.

## Technologies Used

- Amazon Web Services (AWS)
- Terraform
- Amazon VPC
- Amazon EC2
- Amazon S3
- AWS IAM
- AWS Systems Manager
- Ubuntu Linux
- Nginx
- Git and GitHub

---

**Project Goal:** Demonstrate practical cloud engineering skills through automated AWS infrastructure provisioning, secure instance management, network design, and Terraform remote state management.
