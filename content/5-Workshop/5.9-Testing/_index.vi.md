---
title: "5.9 - Testing"
date: 2026-10-01
weight: 9
chapter: false
pre: " <b> 5.9. </b> "
---

# Testing và Troubleshooting

## Tổng Quan

Sau khi hoàn tất cấu hình Telegraf, CloudWatch, S3 Data Lake và SNS Alerts, chúng ta thực hiện kiểm thử toàn diện hệ thống (End-to-End Testing), giả lập tải cao (CPU Stress Test) để kiểm chứng cảnh báo tự động và tổng hợp cách xử lý các lỗi thường gặp (Troubleshooting).

---

## 1. Kiểm Tra Telegraf

### Xem Logs:
```bash
sudo journalctl -u telegraf -f
sudo tail -f /var/log/telegraf/telegraf.log
```

### Kiểm tra Config:
```bash
sudo telegraf --config /etc/telegraf/telegraf.conf --test
```

---

## 2. Kiểm Tra CloudWatch

### List Metrics:
```bash
aws cloudwatch list-metrics \
    --namespace "Telegraf" \
    --region ap-southeast-1
```

### Get Metric Statistics:
```bash
aws cloudwatch get-metric-statistics \
    --namespace "Telegraf" \
    --metric-name "cpu_usage" \
    --start-time 2026-10-01T00:00:00 \
    --end-time 2026-10-02T00:00:00 \
    --period 3600 \
    --statistics Average
```

---

## 3. Test Stress

### CPU Stress Test:
```bash
# Cài stress tool
sudo yum install stress -y

# Chạy stress test
stress --cpu 1 --timeout 60s
```

### Kiểm tra Alarm:
```bash
# Trigger alarm
aws cloudwatch set-alarm-state \
    --alarm-name "High-CPU-Alarm" \
    --state-value ALARM \
    --state-reason "Manual test"
```

---

## 4. Common Issues

| Issue | Solution |
|-------|----------|
| Telegraf không gửi được metrics | Kiểm tra IAM Role, credentials |
| CloudWatch không nhận metrics | Kiểm tra region, namespace |
| Alarm không trigger | Kiểm tra threshold, period |
| SNS không gửi email | Confirm subscription |

---

## 5. Network Troubleshooting

```bash
# Kiểm tra kết nối CloudWatch
nc -zv monitoring.ap-southeast-1.amazonaws.com 443

# Kiểm tra DNS
nslookup monitoring.ap-southeast-1.amazonaws.com
```

---

## References

- [Telegraf Troubleshooting](https://docs.influxdata.com/telegraf/latest/troubleshooting/)
- [CloudWatch Troubleshooting](https://docs.aws.amazon.com/cloudwatch/)
