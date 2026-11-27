---
title: "5.5 - S3 Data Lake"
date: 2026-10-01
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

# S3 Data Lake

## Tổng Quan

Bên cạnh việc gửi metrics thời gian thực lên CloudWatch, chúng ta cấu hình Telegraf xuất bản ghi metrics nén (`gzip`) theo định dạng JSON về **Amazon S3 Data Lake** theo chu kỳ hàng giờ. Cách tiếp cận này giúp lưu trữ dữ liệu lịch sử dài hạn với chi phí cực thấp và sẵn sàng cho việc truy vấn phân tích bằng **AWS Glue & Amazon Athena**.

---

## Tạo S3 Bucket

```bash
aws s3 mb s3://telegraf-datalake-$(date +%Y%m%d) --region ap-southeast-1
```

---

## Cấu Hình S3 Output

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

Để tối ưu chi phí lưu trữ dài hạn trên S3 Data Lake, chúng ta thiết lập **S3 Lifecycle Rule** tự động chuyển dữ liệu sau 30 ngày sang tầng **S3 Standard-IA** và sau 90 ngày sang **S3 Glacier Instant Retrieval**:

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
