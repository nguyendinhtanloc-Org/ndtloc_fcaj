---
title: "5.11 - Cleanup"
date: 2026-10-01
weight: 11
chapter: false
pre: " <b> 5.11. </b> "
---

# Resource Cleanup

## Overview

**⚠️ IMPORTANT:** After completing the workshop, clean up all resources to avoid unnecessary charges.

---

## Cleanup Steps

### 1. Stop/Terminate EC2 Instance

```bash
# Stop instance (keep EBS for restart)
aws ec2 stop-instances --instance-ids i-1234567890abcdef0

# Terminate instance (delete completely)
aws ec2 terminate-instances --instance-ids i-1234567890abcdef0
```

### 2. Delete IAM Role

```bash
# Remove instance profile
aws iam remove-role-from-instance-profile \
    --instance-profile-name Telegraf-EC2-Profile \
    --role-name Telegraf-EC2-Role

# Delete role
aws iam delete-role --role-name Telegraf-EC2-Role
```

### 3. Delete Security Group

```bash
aws ec2 delete-security-group --group-id sg-0123456789abcdef0
```

### 4. Delete S3 Bucket

```bash
# Delete objects first
aws s3 rm s3://telegraf-datalake-20261001 --recursive

# Delete bucket
aws s3 rb s3://telegraf-datalake-20261001
```

### 5. Delete SNS Topic

```bash
aws sns delete-topic --topic-arn arn:aws:sns:ap-southeast-1:123456789012:telegraf-alerts
```

### 6. Delete CloudWatch Resources

```bash
# Delete alarms
aws cloudwatch delete-alarms --alarm-names "High-CPU-Alarm"

# Delete dashboards
aws cloudwatch delete-dashboards --dashboard-names telegraf-monitoring
```

---

## Terraform Cleanup

```bash
cd terraform/
terraform destroy
```

---

## Cleanup Checklist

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

## Confirm No Charges

1. Go to AWS Console → Billing Dashboard
2. Check "Current Estimated Charges"
3. Confirm no unexpected charges

---

## References

- [AWS Cost Management](https://docs.aws.amazon.com/cost-management/)
- [Cleaning Up AWS Resources](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/terminating-instances.html)
