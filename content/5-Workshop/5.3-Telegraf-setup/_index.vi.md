---
title: "5.3 - Cài Đặt Telegraf"
date: 2026-10-01
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

# Cài Đặt Telegraf Agent

## Tổng Quan

Trong bước này, chúng ta sẽ khởi tạo máy chủ **Amazon EC2** được gán sẵn **IAM Role (`Telegraf-EC2-Role`)**, kết nối SSH/Session Manager vào máy chủ và cài đặt **Telegraf Agent** từ repository chính thức của InfluxData để thu thập các chỉ số hệ thống (CPU, RAM, Disk, Network).

---

## 1. Tạo EC2 Instance

### Chọn AMI:
- **Amazon Linux 2023** (khuyến nghị)
- Hoặc Ubuntu 22.04 LTS

### Chọn Instance Type:
- **t2.micro** (Free Tier eligible)
- Hoặc **t3.micro**

### Cấu hình:
- Assign IAM Role: `Telegraf-EC2-Role`
- Security Group: cho phép SSH (port 22) từ IP cá nhân

### Tạo qua AWS Console:
1. EC2 Dashboard → Instances → Launch instance
2. Name: `telegraf-server`
3. OS: Amazon Linux 2023
4. Instance type: `t2.micro`
5. Key pair: tạo mới hoặc chọn existing
6. Network settings: chọn VPC, Subnet, Security Group
7. Advanced details → IAM instance profile: chọn `Telegraf-EC2-Role`
8. Launch instance

### Tạo qua AWS CLI:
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

## 2. Kết Nối SSH

```bash
chmod 400 your-key-pair.pem
ssh -i your-key-pair.pem ec2-user@<ec2-public-ip>
```

---

## 3. Cài Đặt Telegraf

### Trên Amazon Linux / RHEL:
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

## 4. Cấu Hình Cơ Bản Telegraf (`/etc/telegraf/telegraf.conf`)

```toml
[agent]
  interval = "60s"
  round_interval = true
  flush_interval = "60s"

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

## 5. Khởi Động Dịch Vụ Telegraf

```bash
sudo systemctl enable telegraf
sudo systemctl start telegraf
sudo systemctl status telegraf
```

---

## References

- [Telegraf Installation Guide](https://docs.influxdata.com/telegraf/latest/install/)
