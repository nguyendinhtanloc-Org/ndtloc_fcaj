---
title: "5.10 - Cost Estimation"
date: 2026-10-01
weight: 10
chapter: false
pre: " <b> 5.10. </b> "
---

# Ước Tính Chi Phí

## Tổng Quan

Phần này phân tích chi tiết chi phí ước tính hàng tháng cho toàn bộ hệ thống **Monitoring & Observability với Telegraf trên AWS** tại region `ap-southeast-1 (Singapore)`, đồng thời đưa ra các giải pháp tối ưu chi phí theo chuẩn **AWS Well-Architected Framework (Cost Optimization Pillar)**.

---

## Chi Phí Các Dịch Vụ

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

## Tổng Hợp Chi Phí Ước Tính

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

Truy cập công cụ ước tính chi phí chính thức của AWS tại: [https://calculator.aws/](https://calculator.aws/) để tùy chỉnh số lượng EC2 instances và số lượng custom metrics theo quy mô hệ thống thực tế.

---

## Tối Ưu Chi Phí

1. **Sử dụng Free Tier** - t2.micro 750h/month miễn phí
2. **Giảm collection interval** - 60s thay vì 10s
3. **S3 Lifecycle** - Chuyển data cũ sang Glacier sau 30 ngày
4. **Xóa resources sau lab** - Tắt EC2 khi không sử dụng
5. **CloudWatch Logs retention** - Set 7 ngày thay vì không giới hạn

---

## References

- [AWS Pricing Calculator](https://calculator.aws/)
- [CloudWatch Pricing](https://aws.amazon.com/cloudwatch/pricing/)
- [EC2 Pricing](https://aws.amazon.com/ec2/pricing/)
