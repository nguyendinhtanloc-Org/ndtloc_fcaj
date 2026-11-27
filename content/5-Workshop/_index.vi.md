---
title: "Workshop - Hệ Thống Monitoring & Observability"
menuTitle: "Workshop Telegraf"
date: 2024-10-01
weight: 6
chapter: false
pre: " <b> 5. </b> "
---

# Hệ Thống Monitoring & Observability với Telegraf trên AWS

## Tổng Quan Workshop

**Đề tài:** Monitoring & Observability sử dụng Telegraf Agent trên AWS

**Mục tiêu:** Xây dựng hệ thống giám sát infrastructure và application sử dụng Telegraf agent thu thập metrics, đẩy dữ liệu qua AWS services (CloudWatch, S3, SNS) để lưu trữ, phân tích và cảnh báo.

---

## Nội Dung Workshop

1. [5.1 - Tổng quan](./5.1-Workshop-overview/) - Giới thiệu kiến trúc và use-case
2. [5.2 - Chuẩn bị](./5.2-Prerequisite/) - Tài khoản AWS, EC2, IAM roles
3. [5.3 - Cài đặt Telegraf](./5.3-Telegraf-setup/) - Cài và cấu hình Telegraf agent
4. [5.4 - CloudWatch Integration](./5.4-CloudWatch/) - Đẩy metrics vào CloudWatch
5. [5.5 - S3 Data Lake](./5.5-S3-Datalake/) - Lưu trữ metrics logs dài hạn
6. [5.6 - SNS Alerts](./5.6-SNS-Alerts/) - Cấu hình CloudWatch Alarms và SNS
7. [5.7 - Dashboard](./5.7-Dashboard/) - Tạo dashboard với CloudWatch
8. [5.8 - IaC Terraform](./5.8-Terraform/) - Infrastructure as Code
9. [5.9 - Testing](./5.9-Testing/) - Kiểm thử và troubleshooting
10. [5.10 - Cost Estimation](./5.10-Cost/) - Ước tính chi phí
11. [5.11 - Clean-up](./5.11-Cleanup/) - Dọn dẹp tài nguyên

---

## Kiến Trúc Hệ Thống

```
┌─────────────────────────────────────────────────────────────────┐
│                        AWS Cloud                                 │
│                                                                 │
│  ┌─────────────┐      ┌──────────────┐      ┌─────────────┐   │
│  │   EC2       │      │  CloudWatch  │      │     SNS     │   │
│  │  (Telegraf) │──────│   Metrics    │──────│   Alerts    │   │
│  └─────────────┘      └──────────────┘      └─────────────┘   │
│         │                    │                    │            │
│         │             ┌───────┴───────┐            │            │
│         │             │               │            │            │
│         ▼             ▼               ▼            │            │
│  ┌─────────────┐  ┌─────────┐   ┌───────────┐     │            │
│  │    S3      │  │ CloudWatch│   │  Email/   │     │            │
│  │ (Data Lake)│◄─│ Logs    │   │  SMS      │◄────┘            │
│  └─────────────┘  └─────────┘   └───────────┘                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## AWS Services Sử Dụng

| Service | Mục đích | Chi phí ước tính |
|---------|---------|---------------|
| EC2 (t2.micro) | Chạy Telegraf agent | ~$10-15/tháng |
| CloudWatch Metrics | Lưu metrics | ~$0.30/1,000 metrics |
| CloudWatch Logs | Lưu logs | ~$0.03/GB |
| SNS | Gửi cảnh báo | Miễn phí (dưới 1M emails) |
| S3 | Data lake | ~$0.023/GB |

---

## References

- [Telegraf Documentation](https://docs.influxdata.com/telegraf/)
- [CloudWatch Documentation](https://docs.aws.amazon.com/cloudwatch/)
- [AWS Free Tier](https://aws.amazon.com/free/)
- [AWS Pricing Calculator](https://calculator.aws/)
