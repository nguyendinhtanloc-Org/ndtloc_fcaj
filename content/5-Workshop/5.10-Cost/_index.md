---
title: "5.10 - Cost Estimation"
date: 2026-10-01
weight: 10
chapter: false
pre: " <b> 5.10. </b> "
---

# Cost Estimation

## Overview

This section provides a detailed monthly cost estimation for the **Monitoring & Observability System with Telegraf on AWS** in `ap-southeast-1 (Singapore)`, along with practical cost optimization strategies aligned with the **AWS Well-Architected Framework (Cost Optimization Pillar)**.

---

## Service Costs

### 1. EC2 Instance (t2.micro)

| Item | Specification | Cost |
|------|-------------|------|
| Instance | t2.micro, 750h/month (Free Tier) | $0.00 |
| Storage | 8GB EBS gp3 | ~$0.80/month |

### 2. CloudWatch Metrics

| Metric Type | Free Tier | Beyond Free |
|-------------|-----------|------------|
| Metrics | 10/month | $0.30 per metric |
| Dashboards | 3 | $3.00 per dashboard |
| Alarms | 10 | $0.10 per alarm |

### 3. CloudWatch Logs

| Item | Cost |
|------|------|
| Ingestion | $0.03 per GB |
| Storage | $0.03 per GB |
| Analytics | $0.007 per GB scanned |

### 4. SNS

| Item | Cost |
|------|------|
| Publish | $0.50 per million |
| Email | Free tier: 1M emails/month |

### 5. S3

| Storage | Cost |
|---------|------|
| Standard | $0.023 per GB |

---

## Total Estimated Cost

| Service | Monthly Cost (USD) |
|---------|------------------|
| EC2 (t2.micro) | $0.00 - $0.80 |
| CloudWatch Metrics | $0.00 - $5.00 |
| CloudWatch Logs | $0.50 - $2.00 |
| SNS | $0.00 |
| S3 | $0.50 - $2.00 |
| **Total** | **$1.00 - $10.00/month** |

---

## AWS Pricing Calculator

Use the official [AWS Pricing Calculator](https://calculator.aws/) to model custom metric volumes and EC2 instance counts as your monitored fleet scales.

---

## Cost Optimization

1. **Use Free Tier** - t2.micro 750h/month free
2. **Reduce collection interval** - 60s instead of 10s
3. **S3 Lifecycle** - Move old data to Glacier after 30 days
4. **Delete resources after lab** - Stop EC2 when not in use
5. **CloudWatch Logs retention** - Set 7 days instead of unlimited

---

## References

- [AWS Pricing Calculator](https://calculator.aws/)
- [CloudWatch Pricing](https://aws.amazon.com/cloudwatch/pricing/)
- [EC2 Pricing](https://aws.amazon.com/ec2/pricing/)
