---
title: "5.6 - SNS Alerts"
date: 2026-10-01
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

# SNS Alerts Configuration

## Tổng Quan

Trong phần này, chúng ta thiết lập cơ chế cảnh báo chủ động bằng cách kết hợp **Amazon CloudWatch Alarms** và **Amazon Simple Notification Service (Amazon SNS)**. Khi chỉ số hệ thống (như CPU hoặc Memory do Telegraf gửi lên) vượt ngưỡng quy định (ví dụ > 80% trong 2 chu kỳ liên tiếp), hệ thống sẽ tự động gửi email cảnh báo cho người quản trị.

---

## Tạo SNS Topic

```bash
aws sns create-topic --name telegraf-alerts --region ap-southeast-1
```

---

## Subscribe Email

```bash
aws sns subscribe \
    --topic-arn arn:aws:sns:ap-southeast-1:123456789012:telegraf-alerts \
    --protocol email \
    --notification-endpoint your-email@example.com
```

---

## Tạo CloudWatch Alarm với SNS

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
    --evaluation-periods 2 \
    --alarm-actions arn:aws:sns:ap-southeast-1:123456789012:telegraf-alerts
```

---

## Kiểm Tra Alarm

Sau khi xác nhận (Confirm subscription) trong hộp thư email, bạn có thể kích hoạt thử trạng thái cảnh báo bằng AWS CLI để kiểm chứng luồng gửi thông báo của SNS:

```bash
aws cloudwatch set-alarm-state \
    --alarm-name "High-CPU-Alarm" \
    --state-value ALARM \
    --state-reason "Testing SNS email alert notification" \
    --region ap-southeast-1
```
