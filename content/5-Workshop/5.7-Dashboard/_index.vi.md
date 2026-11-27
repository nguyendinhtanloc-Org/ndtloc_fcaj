---
title: "5.7 - Dashboard"
date: 2026-10-01
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

# CloudWatch Dashboard

## Tổng Quan

Trong phần này, chúng ta sẽ xây dựng **Amazon CloudWatch Dashboard** để trực quan hóa tập trung theo thời gian thực toàn bộ các chỉ số hiệu năng hệ thống (CPU, Memory, Disk, Network) do Telegraf Agent thu thập từ máy chủ EC2.

---

## Tạo Dashboard

### AWS Console:
1. CloudWatch Console → Dashboards → Create dashboard
2. Đặt tên: `telegraf-monitoring`
3. Thêm widgets: Line, Number, Gauge

### AWS CLI:
```bash
aws cloudwatch put-dashboard \
    --dashboard-name telegraf-monitoring \
    --dashboard-body '{
        "widgets": [
            {
                "type": "metric",
                "properties": {
                    "metrics": [["Telegraf", "cpu_usage", "InstanceId", "i-1234567890"]],
                    "period": 300,
                    "stat": "Average",
                    "region": "ap-southeast-1",
                    "title": "CPU Usage"
                }
            }
        ]
    }'
```

---

## Widget Types

| Type | Use Case |
|------|----------|
| Line | Trends over time |
| Stacked Area | Multiple metrics comparison |
| Number | Current value display |
| Gauge | Percentage/ratio display |

---

## Dashboard JSON Template

```json
{
  "widgets": [
    {
      "type": "metric",
      "x": 0,
      "y": 0,
      "width": 12,
      "height": 6,
      "properties": {
        "metrics": [
          [ "Telegraf", "cpu_usage_active", "cpu", "cpu-total" ]
        ],
        "period": 60,
        "stat": "Average",
        "region": "ap-southeast-1",
        "title": "EC2 CPU Usage (%)"
      }
    },
    {
      "type": "metric",
      "x": 12,
      "y": 0,
      "width": 12,
      "height": 6,
      "properties": {
        "metrics": [
          [ "Telegraf", "mem_used_percent" ],
          [ "Telegraf", "disk_used_percent" ]
        ],
        "period": 60,
        "stat": "Average",
        "region": "ap-southeast-1",
        "title": "Memory & Disk Utilization (%)"
      }
    }
  ]
}
```
