---
title: "5.2 - Prerequisite"
date: 2026-10-01
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

# Prerequisite

## Overview

Before starting the workshop, prepare the following resources and configurations:

---

## 1. AWS Account

### Requirements:
- AWS Account with sufficient IAM permissions
- AWS Credits or valid payment method
- Region: **ap-southeast-1 (Singapore)** (recommended)

### Verification:
```bash
aws sts get-caller-identity
```

Expected output:
```json
{
    "UserId": "AIDAI...",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/username"
}
```

---

## 2. Install AWS CLI

### macOS/Linux:
```bash
# Install AWS CLI v2
curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg"
sudo installer -pkg AWSCLIV2.pkg -target /

# Or using Homebrew
brew install awscli
```

### Linux (yum-based):
```bash
sudo yum install awscli -y
```

### Windows:
Download from: https://aws.amazon.com/cli/

### Verification:
```bash
aws --version
# Output: aws-cli/2.x.x Python/3.x.x linux/amd64
```

---

## 3. Configure AWS Credentials

### Method 1: AWS CLI configure
```bash
aws configure
AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE
AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
Default region name [None]: ap-southeast-1
Default output format [None]: json
```

### Method 2: Environment Variables (Recommended for workshop)
```bash
export AWS_ACCESS_KEY_ID="your-access-key"
export AWS_SECRET_ACCESS_KEY="your-secret-key"
export AWS_DEFAULT_REGION="ap-southeast-1"
```

⚠️ **Security Note:** Never store credentials in code. Use IAM Role for EC2 instead of Access Key in production.

---

## 4. Create IAM Role for EC2

### Purpose:
Allow EC2 instance to send metrics to CloudWatch without Access Key.

### Create via AWS Console:
1. Go to IAM Console
2. Select **Roles** → **Create role**
3. Select **AWS service** → **EC2**
4. Attach policies:
   - `CloudWatchAgentServerPolicy`
   - `CloudWatchLogsFullAccess`
   - `S3FullAccess` (or more restricted as needed)

5. Name: `Telegraf-EC2-Role`
6. Review and Create role

### Create via AWS CLI:
```bash
# Create IAM Role
aws iam create-role --role-name Telegraf-EC2-Role \
    --assume-role-policy-document '{
        "Version": "2012-10-17",
        "Statement": [{
            "Effect": "Allow",
            "Principal": {"Service": "ec2.amazonaws.com"},
            "Action": "sts:AssumeRole"
        }]
    }'

# Attach policies
aws iam attach-role-policy --role-name Telegraf-EC2-Role \
    --policy-arn arn:aws:iam::aws:policy/CloudWatchAgentServerPolicy
    
aws iam attach-role-policy --role-name Telegraf-EC2-Role \
    --policy-arn arn:aws:iam::aws:policy/CloudWatchLogsFullAccess
    
aws iam attach-role-policy --role-name Telegraf-EC2-Role \
    --policy-arn arn:aws:iam::aws:policy/AmazonS3FullAccess

# Create Instance Profile
aws iam create-instance-profile --instance-profile-name Telegraf-EC2-Profile
aws iam add-role-to-instance-profile --instance-profile-name Telegraf-EC2-Profile --role-name Telegraf-EC2-Role
```

---

## 5. VPC Preparation (Optional)

### Recommendations:
- Use **default VPC** for simple lab
- Or create custom VPC with:
  - 1 Public Subnet (for SSH access)
  - Internet Gateway
  - Security Group allowing port 22 (SSH)

### Check VPC:
```bash
aws ec2 describe-vpcs --region ap-southeast-1
```

---

## 6. Install SSH Client

### macOS/Linux:
Built-in terminal with SSH.

### Windows:
- Use **Windows Terminal** (includes SSH)
- Or **PuTTY**
- Or **PowerShell**

### Verification:
```bash
ssh -V
# OpenSSH_8.x, OpenSSL x.x.x
```

---

## 7. Set Up Billing Alarm (Important!)

### Purpose:
Receive alerts when costs exceed safe threshold.

### Create via AWS Console:
1. Go to **AWS Console** → **Billing**
2. Select **Budgets** → **Create budget**
3. Select **Zero-Spend Budget**
4. Set alert threshold: $50
5. Enter email to receive alerts

### Or via AWS CLI:
```bash
# Create CloudWatch Alarm for billing
aws cloudwatch put-metric-alarm \
    --alarm-name "Billing-Alarm" \
    --alarm-description "Alert when estimated charges exceed $50" \
    --metric-name "EstimatedCharges" \
    --namespace "AWS/Billing" \
    --statistic "Maximum" \
    --period 21600 \
    --threshold 50 \
    --comparison-operator "GreaterThanThreshold" \
    --evaluation-periods 1 \
    --alarm-actions arn:aws:sns:ap-southeast-1:123456789012:billing-alerts
```

---

## Pre-Workshop Checklist

| # | Item | Status |
|---|------|--------|
| 1 | AWS Account active | ☐ |
| 2 | AWS CLI installed and configured | ☐ |
| 3 | IAM Role created | ☐ |
| 4 | SSH client ready | ☐ |
| 5 | Billing alarm set | ☐ |

---

## References

- [AWS CLI Installation](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
- [IAM Roles for EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html)
- [AWS Budgets](https://docs.aws.amazon.com/cost-management/)
