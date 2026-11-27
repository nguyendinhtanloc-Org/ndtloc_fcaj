---
title: "5.9 - Testing"
date: 2026-10-01
weight: 9
chapter: false
pre: " <b> 5.9. </b> "
---

# Testing và Troubleshooting

## Overview

After configuring Telegraf, CloudWatch, the S3 Data Lake, and SNS Alerts, we perform end-to-end verification, run synthetic load tests (CPU Stress Test) to validate automated alarm notifications, and review common troubleshooting steps.

---

## 1. Verify Telegraf

### View Logs:
```bash
sudo journalctl -u telegraf -f
sudo tail -f /var/log/telegraf/telegraf.log
```

### Test Config:
```bash
sudo telegraf --config /etc/telegraf/telegraf.conf --test
```

---

## 2. Verify CloudWatch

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

## 3. Stress Testing

### CPU Stress Test:
```bash
# Install stress tool
sudo yum install stress -y

# Run stress test
stress --cpu 1 --timeout 60s
```

### Test Alarm:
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
| Telegraf can't send metrics | Check IAM Role, credentials |
| CloudWatch not receiving metrics | Check region, namespace |
| Alarm not triggering | Check threshold, period |
| SNS not sending email | Confirm subscription |

---

## 5. Network Troubleshooting

```bash
# Check CloudWatch connection
nc -zv monitoring.ap-southeast-1.amazonaws.com 443

# Check DNS
nslookup monitoring.ap-southeast-1.amazonaws.com
```

---

## References

- [Telegraf Troubleshooting](https://docs.influxdata.com/telegraf/latest/troubleshooting/)
- [CloudWatch Troubleshooting](https://docs.aws.amazon.com/cloudwatch/)
