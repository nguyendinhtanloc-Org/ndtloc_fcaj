---
title: "5.3 - Telegraf Setup"
date: 2026-10-01
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

# Telegraf Agent Installation

## Overview

In this step, we launch an **Amazon EC2** instance attached to our **IAM Role (`Telegraf-EC2-Role`)**, connect via SSH or Session Manager, and install the **Telegraf Agent** from the official InfluxData repository to collect OS-level metrics (CPU, Memory, Disk, Network).

---

## 1. Create EC2 Instance

### Select AMI:
- **Amazon Linux 2023** (recommended)
- Or Ubuntu 22.04 LTS

### Create via AWS CLI:
```bash
aws ec2 run-instances \
    --image-id ami-0abcdef1234567890 \
    --instance-type t2.micro \
    --key-name your-key-pair \
    --security-group-ids sg-0123456789abcdef0 \
    --iam-instance-profile Name=Telegraf-EC2-Profile \
    --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=telegraf-server}]'
```

---

## 2. Install Telegraf

### On Amazon Linux / RHEL:
```bash
cat << EOF | sudo tee /etc/yum.repos.d/influxdata.repo
[influxdata]
name = InfluxData
baseurl = https://repos.influxdata.com/rhel/\$releasever/\$basearch/stable
enabled = 1
gpgcheck = 1
gpgkey = https://repos.influxdata.com/influxdata-archive.key
EOF
sudo yum install telegraf -y
```

---

## 3. Configure Telegraf

```toml
[agent]
  interval = "60s"

[[outputs.cloudwatch]]
  region = "ap-southeast-1"
  namespace = "Telegraf"

[[inputs.cpu]]
  percpu = true
  totalcpu = true

[[inputs.mem]]
[[inputs.disk]]
[[inputs.net]]
```

---

## 4. Start Telegraf

```bash
sudo systemctl enable telegraf
sudo systemctl start telegraf
sudo systemctl status telegraf
```

---

## References

- [Telegraf Installation](https://docs.influxdata.com/telegraf/latest/install/)
