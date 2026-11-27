---
title: "5.8 - Terraform Infrastructure"
date: 2026-10-01
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

# Terraform Infrastructure as Code

## Tổng Quan

Thay vì khởi tạo thủ công từng dịch vụ trên AWS Console, chúng ta sử dụng **Terraform (Infrastructure as Code - IaC)** để tự động hóa 100% quy trình triển khai IAM Role, Instance Profile, EC2 Instance, S3 Data Lake, CloudWatch Alarms và SNS Topic. Điều này giúp môi trường luôn đồng nhất và dễ dàng thu hồi sạch tài nguyên bằng một lệnh `terraform destroy`.

---

## Cài Đặt Terraform

```bash
# macOS
brew install terraform

# Linux
wget https://releases.hashicorp.com/terraform/1.6.0/terraform_1.6.0_linux_amd64.zip
unzip terraform_1.6.0_linux_amd64.zip
sudo mv terraform /usr/local/bin/
```

---

## Cấu Trúc Project

```
terraform/
├── main.tf
├── variables.tf
├── outputs.tf
└── terraform.tfvars
```

---

## main.tf

```hcl
# AWS Provider
provider "aws" {
  region = "ap-southeast-1"
}

# IAM Role
resource "aws_iam_role" "telegraf_role" {
  name = "telegraf-ec2-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = {
        Service = "ec2.amazonaws.com"
      }
    }]
  })
}

# IAM Policy Attachment
resource "aws_iam_role_policy_attachment" "cloudwatch_policy" {
  role       = aws_iam_role.telegraf_role.name
  policy_arn = "arn:aws:iam::aws:policy/CloudWatchAgentServerPolicy"
}

# EC2 Instance
resource "aws_instance" "telegraf" {
  ami           = "ami-0abcdef1234567890"
  instance_type = "t2.micro"
  key_name      = var.key_name

  iam_instance_profile = aws_iam_instance_profile.telegraf.name

  tags = {
    Name = "telegraf-server"
  }
}
```

---

## variables.tf

```hcl
variable "key_name" {
  description = "SSH key pair name"
  type        = string
}

variable "ami_id" {
  description = "AMI ID for EC2"
  type        = string
  default     = "ami-0abcdef1234567890"
}
```

---

## Deploy Infrastructure

```bash
terraform init
terraform plan
terraform apply
```

---

## Cleanup

```bash
terraform destroy
```
