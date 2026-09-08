# AWS Infrastructure Automation using Terraform

## 📖 Project Overview

This project demonstrates how to provision a modular AWS infrastructure using Terraform by following Infrastructure as Code (IaC) best practices. The infrastructure is organized into reusable modules for networking, compute, security, identity management, and storage.

The project includes:

- Virtual Private Cloud (VPC)
- Public Subnet
- Internet Gateway
- Route Table and Route Table Association
- Security Group
- EC2 Instance
- IAM Role and Instance Profile
- Amazon S3 Bucket
- Reusable Terraform Modules
## 🏗️ Architecture

The infrastructure is organized into reusable Terraform modules.

```text
                    Internet
                        │
                Internet Gateway
                        │
                Public Subnet
                        │
                EC2 Instance
                 /           \
                /             \
     Security Group      IAM Role
                               │
                               │
                         IAM Policy
                               │
                               │
                          Amazon S3
```
## ☁️ AWS Services Used

| Service | Purpose |
|----------|----------|
| Amazon VPC | Create an isolated virtual network |
| Internet Gateway | Allow internet access to the VPC |
| Public Subnet | Host the EC2 instance |
| Route Table | Route traffic between subnet and internet |
| Security Group | Control inbound and outbound traffic |
| Amazon EC2 | Host the application server |
| IAM Role & Instance Profile | Securely provide AWS permissions to EC2 |
| Amazon S3 | Object storage with versioning and encryption |

## 📂 Project Structure

```
aws-terraform-infrastructure/
│
├── modules/
│   │
│   ├── vpc/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   ├── security_group/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   ├── ec2/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   ├── iam/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   └── s3/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
│
├── main.tf
├── provider.tf
├── variables.tf
├── terraform.tfvars
├── outputs.tf
├── README.md
└── .gitignore
```
## 🧩 Terraform Modules

The infrastructure is divided into reusable Terraform modules. Each module is responsible for managing a specific AWS component.

| Module | Responsibility |
|--------|----------------|
| VPC Module | Creates VPC, Internet Gateway, Public Subnet, Route Table, and networking components |
| Security Group Module | Creates firewall rules to control inbound and outbound traffic |
| EC2 Module | Provisions EC2 instance and attaches networking/security configurations |
| IAM Module | Creates IAM Role, Instance Profile, and permissions for AWS service access |
| S3 Module | Creates secure S3 storage with versioning, encryption, and public access blocking |

### Benefits of using modules:

- Improves code reusability
- Makes infrastructure easier to maintain
- Separates responsibilities between components
- Allows teams to reuse tested infrastructure patterns

## 🚀 Terraform Workflow

### Prerequisites

Before running this project, install:

- Terraform
- AWS CLI
- Git

---

### Terraform Commands

Initialize Terraform:

```bash
terraform init
```

Validate Terraform configuration:

```bash
terraform validate
```

Format Terraform files:

```bash
terraform fmt
```

Preview infrastructure changes:

```bash
terraform plan
```

Deploy infrastructure:

```bash
terraform apply
```

Remove infrastructure:

```bash
terraform destroy
```

---

### Terraform Lifecycle

The typical Terraform workflow used in this project:

```
Write Terraform Code
        |
        ▼
terraform init
        |
        ▼
terraform validate
        |
        ▼
terraform plan
        |
        ▼
terraform apply
        |
        ▼
Infrastructure Created
```
## 🔐 Security Best Practices Implemented

This project follows AWS security best practices:

| Security Practice | Implementation |
|------------------|----------------|
| Least Privilege Access | Created custom IAM policies instead of using excessive permissions |
| IAM Role Usage | Used IAM Role and Instance Profile for EC2 instead of storing access keys |
| Network Security | Implemented Security Groups to control inbound and outbound traffic |
| S3 Protection | Enabled S3 versioning and server-side encryption |
| S3 Public Access Protection | Blocked public access to the S3 bucket |
| Infrastructure Isolation | Created resources inside a dedicated VPC |

### Security Design

```
EC2 Instance
      |
      ▼
IAM Instance Profile
      |
      ▼
IAM Role
      |
      ▼
IAM Policy

EC2 Traffic
      |
      ▼
Security Group Rules

S3 Bucket
      |
      ├── Encryption Enabled
      ├── Versioning Enabled
      └── Public Access Blocked
```
## 📚 Challenges Faced & Learnings

During this project, I gained practical experience with:

- Designing reusable Terraform modules
- Managing dependencies between Terraform modules using outputs and variables
- Understanding AWS networking components such as VPC, Subnets, Route Tables, and Internet Gateway
- Implementing AWS security concepts using IAM Roles, Policies, and Security Groups
- Structuring Infrastructure as Code projects using Terraform best practices
- Troubleshooting Terraform initialization, validation, and module-related issues

### Key Learning

This project improved my understanding of how cloud infrastructure can be designed, version-controlled, and automated using Infrastructure as Code principles.

## 📝 Project Summary

This project demonstrates the design and automation of AWS cloud infrastructure using Terraform following Infrastructure as Code (IaC) principles.

The infrastructure was developed using reusable Terraform modules for networking, compute, security, identity management, and storage.

Key concepts demonstrated:

- Infrastructure as Code using Terraform
- Modular Terraform architecture
- AWS networking fundamentals
- AWS IAM security practices
- EC2 provisioning
- S3 security configuration
- Terraform variables, outputs, and dependencies
- Cloud infrastructure automation

This project helped build practical knowledge in designing maintainable and scalable cloud infrastructure.

## 👨‍💻 Author

**Pranav Sankar**

Aspiring Cloud / DevOps Engineer with experience in:
- AWS Cloud
- Terraform
- Docker
- Kubernetes
- CI/CD
- Linux
- Git & GitHub