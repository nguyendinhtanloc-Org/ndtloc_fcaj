---
title: "5.11 - Cleanup"
date: 2026-10-01
weight: 11
chapter: false
pre: " <b> 5.11. </b> "
---

# Dọn Dẹp Tài Nguyên

## Tổng Quan

**⚠️ QUAN TRỌNG:** Sau khi hoàn thành workshop, hãy dọn dẹp tất cả tài nguyên để tránh phát sinh chi phí không cần thiết.

---

## Các Bước Dọn Dẹp

### 1. Dừng/Xóa EC2 Instance

```bash
# Stop instance (giữ lại EBS để restart sau)
aws ec2 stop-instances --instance-ids i-1234567890abcdef0

# Terminate instance (xóa hoàn toàn)
aws ec2 terminate-instances --instance-ids i-1234567890abcdef0
```

### 2. Xóa IAM Role

```bash
# Xóa instance profile
aws iam remove-role-from-instance-profile \
    --instance-profile-name Telegraf-EC2-Profile \
    --role-name Telegraf-EC2-Role

# Xóa role
aws iam delete-role --role-name Telegraf-EC2-Role
```

### 3. Xóa Security Group

```bash
aws ec2 delete-security-group --group-id sg-0123456789abcdef0
```

### 4. Xóa S3 Bucket

```bash
# Xóa objects trước
aws s3 rm s3://telegraf-datalake-20261001 --recursive

# Xóa bucket
aws s3 rb s3://telegraf-datalake-20261001
```

### 5. Xóa SNS Topic

```bash
aws sns delete-topic --topic-arn arn:aws:sns:ap-southeast-1:123456789012:telegraf-alerts
```

### 6. Xóa CloudWatch Resources

```bash
# Xóa alarms
aws cloudwatch delete-alarms --alarm-names "High-CPU-Alarm"

# Xóa dashboards
aws cloudwatch delete-dashboards --dashboard-names telegraf-monitoring
```

---

## Terraform Cleanup

```bash
cd terraform/
terraform destroy
```

---

## Checklist Dọn Dẹp

| # | Resource | Status |
|---|----------|--------|
| 1 | EC2 Instance | ☐ |
| 2 | IAM Role & Profile | ☐ |
| 3 | Security Group | ☐ |
| 4 | S3 Bucket | ☐ |
| 5 | SNS Topic | ☐ |
| 6 | CloudWatch Alarms | ☐ |
| 7 | CloudWatch Dashboard | ☐ |
| 8 | Key Pair (optional) | ☐ |

---

## Xác Nhận Không Còn Chi Phí

1. Truy cập AWS Console → Billing Dashboard
2. Kiểm tra "Current Estimated Charges"
3. Xác nhận không có charges phát sinh

---

## References

- [AWS Cost Management](https://docs.aws.amazon.com/cost-management/)
- [Cleaning Up AWS Resources](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/terminating-instances.html)
