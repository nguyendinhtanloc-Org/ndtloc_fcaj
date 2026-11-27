---
title: "5.4 - CloudWatch Integration"
date: 2026-10-01
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

# CloudWatch Integration

## Tổng Quan

Sau khi cài đặt Telegraf Agent trên EC2, chúng ta sẽ cấu hình output plugin `[[outputs.cloudwatch]]` để Telegraf tự động xác thực thông qua IAM Instance Profile của EC2 và đẩy các custom metrics (CPU, Memory, Disk, Network) lên **Amazon CloudWatch Metrics** trong namespace `Telegraf`.

---

## Kiến Trúc

```
┌─────────────┐      ┌──────────────┐
│  Telegraf   │──────│ CloudWatch   │
│  (EC2)      │      │   Metrics    │
└─────────────┘      └──────────────┘
```

---

## Cấu Hình CloudWatch Output

### Thêm vào /etc/telegraf/telegraf.conf:

```toml
[[outputs.cloudwatch]]
  region = "ap-southeast-1"
  namespace = "Telegraf"
  ratelimit_seconds = 1
  shared_concurrency = 1
  validation = true
```

---

## Tạo CloudWatch Alarm

```bash
aws cloudwatch put-metric-alarm \
    --alarm-name "High-CPU-Alarm" \
    --alarm-description "Alert when CPU > 80%" \
    --metric-name "cpu_usage" \
    --namespace "Telegraf" \
    --statistic "Average" \
    --period 300 \
    --threshold 80 \
    --comparison-operator "GreaterThanThreshold" \
    --evaluation-periods 2
```

---

## Kiểm Tra

1. Truy cập **AWS Management Console → CloudWatch → Metrics → All metrics**.
2. Trong mục **Custom namespaces**, chọn namespace **`Telegraf`**.
3. Chọn dimension theo `host` hoặc `InstanceId` để xem biểu đồ dữ liệu `cpu_usage_active`, `mem_used_percent`, `disk_used_percent` được cập nhật mỗi 60 giây.
4. Hoặc kiểm tra nhanh bằng AWS CLI:
```bash
aws cloudwatch list-metrics --namespace "Telegraf" --region ap-southeast-1
```
