---
title: "Workshop - Monitoring & Observability System"
menuTitle: "Telegraf Workshop"
date: 2024-10-01
weight: 6
chapter: false
pre: " <b> 5. </b> "
---

# Monitoring & Observability System with Telegraf on AWS

## Workshop Overview

**Topic:** Monitoring & Observability using Telegraf Agent on AWS

**Objective:** Build an infrastructure and application monitoring system using Telegraf agent to collect metrics, push data through AWS services (CloudWatch, S3, SNS) for storage, analysis, and alerting.

---

## Workshop Contents

1. [5.1 - Overview](./5.1-Workshop-overview/) - Architecture and use-case introduction
2. [5.2 - Prerequisite](./5.2-Prerequisite/) - AWS account, EC2, IAM roles
3. [5.3 - Telegraf Setup](./5.3-Telegraf-setup/) - Install and configure Telegraf agent
4. [5.4 - CloudWatch Integration](./5.4-CloudWatch/) - Push metrics to CloudWatch
5. [5.5 - S3 Data Lake](./5.5-S3-Datalake/) - Long-term metrics logs storage
6. [5.6 - SNS Alerts](./5.6-SNS-Alerts/) - Configure CloudWatch Alarms and SNS
7. [5.7 - Dashboard](./5.7-Dashboard/) - Create dashboard with CloudWatch
8. [5.8 - IaC Terraform](./5.8-Terraform/) - Infrastructure as Code
9. [5.9 - Testing](./5.9-Testing/) - Testing and troubleshooting
10. [5.10 - Cost Estimation](./5.10-Cost/) - Cost estimation
11. [5.11 - Clean-up](./5.11-Cleanup/) - Resource cleanup

---

## System Architecture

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

## AWS Services Used

| Service | Purpose | Estimated Cost |
|---------|---------|---------------|
| EC2 (t2.micro) | Run Telegraf agent | ~$10-15/month |
| CloudWatch Metrics | Store metrics | ~$0.30/1,000 metrics |
| CloudWatch Logs | Store logs | ~$0.03/GB |
| SNS | Send alerts | Free (under 1M emails) |
| S3 | Data lake | ~$0.023/GB |

---

## References

- [Telegraf Documentation](https://docs.influxdata.com/telegraf/)
- [CloudWatch Documentation](https://docs.aws.amazon.com/cloudwatch/)
- [AWS Free Tier](https://aws.amazon.com/free/)
- [AWS Pricing Calculator](https://calculator.aws/)
