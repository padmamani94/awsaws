# AWS Infrastructure Provisioning with Terraform

## 📌 Project Overview

This project demonstrates how to provision a basic AWS infrastructure using **Terraform**. It creates a networking environment and launches an EC2 instance using Infrastructure as Code (IaC).

The infrastructure includes:

* AWS Provider Configuration
* Remote Terraform State (S3 Backend)
* Virtual Private Cloud (VPC)
* Public Subnet
* Internet Gateway
* Route Table & Route Table Association
* Security Group (SSH & HTTP)
* Amazon EC2 Instance

---

## 🛠️ Technologies Used

* Terraform
* AWS EC2
* AWS VPC
* AWS Security Groups
* AWS Internet Gateway
* AWS Route Tables
* Amazon S3 (Terraform Backend)

---

## 📁 Project Structure

```text
terraform-aws-infrastructure/
│
├── provider.tf      # AWS Provider & S3 Backend Configuration
├── vpc.tf           # VPC, Subnet, Internet Gateway & Route Table
├── security.tf      # Security Group Rules
├── ec2.tf           # EC2 Instance Configuration
└── README.md
```

---

## 📋 Infrastructure Created

### 1. Provider Configuration

* Configures AWS provider
* Uses **ap-south-1 (Mumbai)** region
* Stores Terraform state in an S3 bucket

---

### 2. VPC

Creates a custom VPC with:

* CIDR Block: `10.0.0.0/16`

---

### 3. Public Subnet

Creates a public subnet:

* CIDR Block: `10.0.1.0/24`
* Auto assigns public IP

---

### 4. Internet Gateway

Attaches an Internet Gateway to the VPC to enable internet connectivity.

---

### 5. Route Table

Creates a public route table with:

```
Destination : 0.0.0.0/0
Target      : Internet Gateway
```

Associates the route table with the public subnet.

---

### 6. Security Group

Allows:

| Port | Protocol | Purpose     |
| ---- | -------- | ----------- |
| 22   | TCP      | SSH Access  |
| 80   | TCP      | HTTP Access |

Outbound traffic is allowed to all destinations.

---

### 7. EC2 Instance

Launches:

* Amazon Linux EC2 Instance
* Instance Type: `t2.micro`
* Public Subnet
* Attached Security Group
* SSH Key Pair

---

## 🚀 Deployment Steps

### Initialize Terraform

```bash
terraform init
```

### Validate Configuration

```bash
terraform validate
```

### Preview Infrastructure

```bash
terraform plan
```

### Create Infrastructure

```bash
terraform apply
```

Type:

```text
yes
```

when prompted.

---

## 🗑️ Destroy Infrastructure

To remove all AWS resources:

```bash
terraform destroy
```

---

## 📌 Prerequisites

Before running this project, ensure you have:

* AWS Account
* IAM User with required permissions
* AWS CLI configured
* Terraform installed
* Existing EC2 Key Pair
* S3 Bucket for Terraform backend

---

## ⚙️ Configuration

Update the following before deployment:

### Region

```terraform
region = "ap-south-1"
```

### S3 Backend

Replace with your own bucket name if necessary.

```terraform
bucket = "your-terraform-state-bucket"
```

### EC2 Key Pair

Replace:

```terraform
key_name = "your-key-name"
```

with your existing AWS key pair.

---

## 📚 Terraform Commands

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
terraform destroy
```

---

## 📖 Learning Outcomes

This project demonstrates:

* Infrastructure as Code (IaC)
* AWS Networking with Terraform
* Remote State Management
* EC2 Provisioning
* Security Group Configuration
* Route Table Configuration
* Terraform Resource Dependencies

---

## 👨‍💻 Author

**Padmavathi Mani**

AWS DevOps Engineer

---

## ⭐ Future Enhancements

* Private Subnet
* NAT Gateway
* Application Load Balancer
* Auto Scaling Group
* RDS Database
* IAM Roles
* CloudWatch Monitoring
* Route53
* ACM SSL Certificates
* CI/CD Pipeline using GitHub Actions or Jenkins
