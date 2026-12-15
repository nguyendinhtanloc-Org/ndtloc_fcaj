---
title: "System Cost Estimation (~$40/month)"
menuTitle: "Cost (~$40/month)"
date: 2024-10-01
weight: 10
chapter: false
pre: " <b> 5.10. </b> "
---

# System Cost Estimation (`ap-southeast-1`)

## 1. Monthly Cost Breakdown (30,000 Orders/Day Target Load)

| AWS Service | Estimated Load & Specification | Monthly Cost (USD) |
|-------------|--------------------------------|--------------------|
| **API Gateway + Lambda** | Webhook Receiver (~100k req/mo) + Processor + Reconciler | ~$1.20 |
| **SQS FIFO + DLQ** | Per-order FIFO sequencing queue | ~$0.40 |
| **Amazon S3** | 10 GB Raw (Glacier after 30d) + 20 GB Silver/Gold Iceberg | ~$1.20 |
| **Amazon DynamoDB** | On-demand (~1M writes + 2M reads/month) | ~$2.50 |
| **Amazon Athena v3 Serverless (Lakehouse)** | 24 hourly `MERGE INTO` runs (~50 MB scan/run) + BI queries | **~$1.50** |
| **Amazon QuickSight** | 1 Author + Reader sessions | ~$29.00 |
| **KMS, CloudWatch, Secrets Manager** | Key rotation, 14-day log retention, AWS Budgets alerts | ~$4.50 |
| **Total** | **Full End-to-End Platform with BI Dashboard** | **~$40.30 / month** |

---

## 2. Five Implemented Cost Optimization Strategies

1. **Athena v3 Serverless over Glue PySpark (ADR 005):** Cuts Lakehouse compute from `$30–$60/month` down to **~$1.50/month** (> 90% savings).
2. **14-Day Rolling Partition Pruning & 10 GB Workgroup Cutoff:** Keeps each `MERGE INTO` scan to tens of megabytes and prevents runaway ad-hoc queries.
3. **Zero NAT Gateway / Zero Firehose:** Fully serverless architecture eliminates ~$32/month fixed hourly NAT Gateway costs.
4. **S3 Lifecycle & Buffer Pruning:** Transitions `S3 Raw` to Glacier after 30 days (expires at 365 days) and prunes `bronze_staging` after 7 days.
5. **AWS Budgets 80% Alerting:** Keeps total spend safely within the `$200` 3-month credit allocation.

---

## 3. AWS Pricing Calculator Estimate

- **AWS Pricing Calculator Share Link:** `[TODO: Paste https://calculator.aws/ share link here]`

<!-- ![AWS Pricing Calculator Breakdown](/images/5-Workshop/aws-pricing-calculator.png) -->
*TODO: Add screenshot `static/images/5-Workshop/aws-pricing-calculator.png` exported from [AWS Pricing Calculator](https://calculator.aws/).*
