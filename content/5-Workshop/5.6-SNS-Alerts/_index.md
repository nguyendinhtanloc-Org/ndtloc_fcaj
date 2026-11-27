---
title: "5.6 - SNS Alerts"
date: 2026-10-01
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

# SNS Alerts Configuration

## Overview

In this section, we configure proactive threshold alerting by integrating **Amazon CloudWatch Alarms** with **Amazon Simple Notification Service (Amazon SNS)**. Whenever an OS metric collected by Telegraf (such as CPU or Memory utilization) exceeds the defined threshold (e.g., > 80% across 2 consecutive evaluation periods), SNS automatically dispatches an email alert to the administrator.

---

## Create SNS Topic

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

## Create CloudWatch Alarm with SNS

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

## Test Alarm

After confirming the email subscription in your inbox, manually trigger the alarm state via AWS CLI to verify end-to-end SNS email delivery:

```bash
aws cloudwatch set-alarm-state \
    --alarm-name "High-CPU-Alarm" \
    --state-value ALARM \
    --state-reason "Testing SNS email alert notification" \
    --region ap-southeast-1
```
