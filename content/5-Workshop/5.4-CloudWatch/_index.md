---
title: "5.4 - CloudWatch Integration"
date: 2026-10-01
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

# CloudWatch Integration

## Overview

Once Telegraf is running on EC2, we configure the `[[outputs.cloudwatch]]` output plugin so Telegraf authenticates automatically using the EC2 IAM Instance Profile and publishes custom OS metrics (CPU, Memory, Disk, Network) to **Amazon CloudWatch Metrics** under the `Telegraf` namespace.

---

## Architecture

```
┌─────────────┐      ┌──────────────┐
│  Telegraf   │──────│ CloudWatch   │
│  (EC2)      │      │   Metrics    │
└─────────────┘      └──────────────┘
```

---

## CloudWatch Output Configuration

### Add to /etc/telegraf/telegraf.conf:

```toml
[[outputs.cloudwatch]]
  region = "ap-southeast-1"
  namespace = "Telegraf"
  ratelimit_seconds = 1
  shared_concurrency = 1
  validation = true
```

---

## Create CloudWatch Alarm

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

## Verification

1. Open the **AWS Management Console → CloudWatch → Metrics → All metrics**.
2. Under **Custom namespaces**, select the **`Telegraf`** namespace.
3. Browse metrics by `host` or `InstanceId` dimensions to verify `cpu_usage_active`, `mem_used_percent`, and `disk_used_percent` data points arriving every 60 seconds.
4. Or verify via AWS CLI:
```bash
aws cloudwatch list-metrics --namespace "Telegraf" --region ap-southeast-1
```
