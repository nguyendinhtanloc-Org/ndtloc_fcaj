---
title: "5.2 - Chuẩn Bị"
date: 2026-10-01
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

# Chuẩn Bị (Prerequisite)

## Tổng Quan

Trước khi bắt đầu workshop, cần chuẩn bị các tài nguyên và cấu hình sau:

---

## 1. Tài Khoản AWS

### Yêu cầu:
- AWS Account với quyền IAM đầy đủ
- AWS Credits hoặc phương thức thanh toán hợp lệ
- Region: **ap-southeast-1 (Singapore)** (khuyến nghị)

### Kiểm tra:
```bash
# Kiểm tra thông tin tài khoản AWS
aws sts get-caller-identity
```

Kết quả mong đợi:
```json
{
    "UserId": "AIDAI...",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/username"
}
```

---

## 2. Cài Đặt AWS CLI

### macOS/Linux:
```bash
# Cài đặt AWS CLI v2
curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg"
sudo installer -pkg AWSCLIV2.pkg -target /

# Hoặc sử dụng Homebrew
brew install awscli
```

### Linux (yum-based):
```bash
sudo yum install awscli -y
```

### Windows:
Tải và cài đặt từ: https://aws.amazon.com/cli/

### Kiểm tra:
```bash
aws --version
# Output: aws-cli/2.x.x Python/3.x.x linux/amd64
```

---

## 3. Cấu Hình AWS Credentials

### Cách 1: AWS CLI configure
```bash
aws configure
AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE
AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
Default region name [None]: ap-southeast-1
Default output format [None]: json
```

### Cách 2: Environment Variables (Khuyến nghị cho workshop)
```bash
export AWS_ACCESS_KEY_ID="your-access-key"
export AWS_SECRET_ACCESS_KEY="your-secret-key"
export AWS_DEFAULT_REGION="ap-southeast-1"
```

⚠️ **Lưu ý bảo mật:** Không lưu credentials trong code. Sử dụng IAM Role cho EC2 thay vì Access Key khi production.

---

## 4. Tạo IAM Role cho EC2

### Mục đích:
Cho phép EC2 instance gửi metrics đến CloudWatch mà không cần Access Key.

### Tạo IAM Role qua AWS Console:
1. Truy cập IAM Console
2. Chọn **Roles** → **Create role**
3. Select **AWS service** → **EC2**
4. Attach policies:
   - `CloudWatchAgentServerPolicy`
   - `CloudWatchLogsFullAccess`
   - `S3FullAccess` (hoặc giới hạn hơn theo nhu cầu)

5. Đặt tên: `Telegraf-EC2-Role`
6. Review và Create role

### Tạo qua AWS CLI:
```bash
# Tạo IAM Role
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

# Tạo Instance Profile
aws iam create-instance-profile --instance-profile-name Telegraf-EC2-Profile
aws iam add-role-to-instance-profile --instance-profile-name Telegraf-EC2-Profile --role-name Telegraf-EC2-Role
```

---

## 5. Chuẩn Bị VPC (Tùy chọn)

### Khuyến nghị:
- Sử dụng **default VPC** cho lab đơn giản
- Hoặc tạo VPC riêng với:
  - 1 Public Subnet (để SSH access)
  - Internet Gateway
  - Security Group cho phép port 22 (SSH)

### Kiểm tra VPC:
```bash
aws ec2 describe-vpcs --region ap-southeast-1
```

---

## 6. Cài Đặt SSH Client

### macOS/Linux:
Đã có sẵn terminal với SSH.

### Windows:
- Sử dụng **Windows Terminal** (có sẵn SSH)
- Hoặc **PuTTY**
- Hoặc **PowerShell**

### Kiểm tra:
```bash
ssh -V
# OpenSSH_8.x, OpenSSL x.x.x
```

---

## 7. Thiết Lập Billing Alarm (Quan trọng!)

### Mục đích:
Nhận cảnh báo khi chi phí vượt ngưỡng an toàn.

### Tạo Billing Alert:
1. Vào **AWS Console** → **Billing**
2. Chọn **Budgets** → **Create budget**
3. Chọn **Zero-Spend Budget**
4. Set alert threshold: $50
5. Nhập email để nhận cảnh báo

### Hoặc qua AWS CLI:
```bash
# Tạo CloudWatch Alarm cho billing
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

## Checklist Trước Khi Bắt Đầu

| # | Item | Status |
|---|------|--------|
| 1 | AWS Account hoạt động | ☐ |
| 2 | AWS CLI cài đặt và cấu hình | ☐ |
| 3 | IAM Role đã tạo | ☐ |
| 4 | SSH client sẵn sàng | ☐ |
| 5 | Billing alarm đã đặt | ☐ |

---

## References

- [AWS CLI Installation](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
- [IAM Roles for EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html)
- [AWS Budgets](https://docs.aws.amazon.com/cost-management/)
