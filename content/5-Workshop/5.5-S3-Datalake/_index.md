---
title: "5.5 - S3 Data Lake"
date: 2026-10-01
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

# S3 Data Lake

## Overview

In addition to streaming real-time metrics to CloudWatch, we configure Telegraf to batch and archive gzip-compressed JSON metric logs into an **Amazon S3 Data Lake** hourly. This enables low-cost long-term retention and downstream historical analytics using **AWS Glue & Amazon Athena**.

---

## Create S3 Bucket

```bash
aws s3 mb s3://telegraf-datalake-$(date +%Y%m%d) --region ap-southeast-1
```

---

## S3 Output Configuration

```toml
[[outputs.s3]]
  region = "ap-southeast-1"
  bucket = "telegraf-datalake-20261001"
  filename_suffix = "_metrics.json"
  content_encoding = "gzip"
  period = "3600"
```

---

## S3 Lifecycle Policy

To optimize long-term storage costs in the S3 Data Lake, configure an **S3 Lifecycle Rule** that transitions metric archives to **S3 Standard-IA** after 30 days and to **S3 Glacier Instant Retrieval** after 90 days:

```bash
aws s3api put-bucket-lifecycle-configuration \
    --bucket telegraf-datalake-20261001 \
    --lifecycle-configuration '{
      "Rules": [
        {
          "ID": "ArchiveOldMetricsToGlacier",
          "Status": "Enabled",
          "Filter": { "Prefix": "" },
          "Transitions": [
            { "Days": 30, "StorageClass": "STANDARD_IA" },
            { "Days": 90, "StorageClass": "GLACIER_IR" }
          ],
          "Expiration": { "Days": 365 }
        }
      ]
    }'
```
