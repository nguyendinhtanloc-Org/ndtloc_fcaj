---
title: "Week 3 - Storage, Database, High Availability & Thảo Luận Kiến Trúc Project"
menuTitle: "Tuần 3 (15/10 - 21/10)"
date: 2024-10-01
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

# Week 3 - Storage, Database, High Availability & Thảo Luận Kiến Trúc Project

## Thời Gian

15/10/2026 - 21/10/2026

---

## Mục Tiêu Tuần 3

- Hoàn thành toàn bộ phần còn lại của học phần **Explore AWS Services - Building Your AWS Foundation** (Amazon S3, Amazon RDS, EC2 Auto Scaling, Amazon CloudWatch, Route 53, Highly Available Web Application).
- Bắt đầu học phần **Migrate to AWS** với công cụ AWS VM Import/Export.
- Lên văn phòng AWS 2 buổi (**16/10** và **21/10**) để thực hành lab và bàn luận sâu với mentor về kiến trúc dữ liệu cho Project Proposal & Workshop.

---

## Ngày 15/10/2026 (Thứ Năm)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Nghiên cứu lý thuyết về dịch vụ lưu trữ đối tượng **Amazon S3** (Storage Classes, Bucket Policy, Versioning, Lifecycle Rules) và cơ sở dữ liệu quan hệ **Amazon RDS** (Multi-AZ, Read Replicas, Automated Backups).
2. Chuẩn bị slide tóm tắt bài toán và sơ đồ luồng dữ liệu sơ bộ của dự án để trình bày với mentor trong buổi lên văn phòng ngày 16/10.

### Kết quả
- Nắm vững kiến thức nền tảng về S3 và RDS trước khi bước vào thực hành.
- Hoàn tất tài liệu tóm tắt ý tưởng project để thảo luận tại văn phòng.

---

## Ngày 16/10/2026 (Thứ Sáu) - Lên Văn Phòng AWS (Buổi 2)

**Thời gian:** 09:00 - 17:00  
**Địa điểm:** Văn phòng AWS - Bitexco Financial Tower, TP.HCM

### Công việc đã làm
1. **Học & Thực hành tại văn phòng (Buổi sáng):**
   - [Hosting static website with Amazon S3](https://000057.awsfcaj.com/)
   - [Create a database on Amazon Relational Database Service (Amazon RDS)](https://000005.awsfcaj.com/)
2. **Chi tiết thực hành:**
   - Tạo S3 Bucket, cấu hình Static Website Hosting, thiết lập Bucket Policy cho phép truy cập đọc công khai có kiểm soát và kiểm thử phân phối nội dung tĩnh.
   - Khởi tạo RDS MySQL/PostgreSQL instance đặt trong Private Subnet, cấu hình Security Group chỉ cho phép kết nối từ tầng EC2 Application Server ở port database.
3. **Bàn luận về Project cùng Mentor & Nhóm (Buổi chiều):**
   - Trình bày hai hướng đề tài Proposal: **GHN Logistics Analytics Platform** và **Module 03: Data Lakehouse & Apache Iceberg (Member 3)**.
   - Thảo luận về kiến trúc **Medallion Data Lake (Bronze / Silver / Gold)** trên Amazon S3 và cách lựa chọn dịch vụ thu thập dữ liệu (Kinesis / Lambda / EventBridge) sao cho tối ưu chi phí thực tập.
   - Nhận góp ý từ mentor: cần làm rõ bài toán kinh doanh (Business Problem), ước tính chi phí cụ thể bằng AWS Pricing Calculator và tách biệt rõ phần Proposal nhóm với bài Workshop thực hành.

### Kết quả
- Triển khai thành công static website trên S3 và kết nối EC2 với cơ sở dữ liệu RDS an toàn.
- Định hình rõ cấu trúc 7 phần của tài liệu Proposal và kiến trúc Data Lake trên S3.

### Vấn đề gặp phải
- Ban đầu EC2 không kết nối được vào RDS do Security Group của RDS chưa mở inbound rule cho Security Group ID của EC2 (Đã giải quyết tại văn phòng).

---

## Ngày 17/10/2026 (Thứ Bảy) & Ngày 18/10/2026 (Chủ Nhật)

**Thời gian:** Nghỉ cuối tuần  
**Địa điểm:** Nhà

- Nghỉ cuối tuần và đọc thêm tài liệu về Amazon CloudWatch Metrics, Logs và Alarms.

---

## Ngày 19/10/2026 (Thứ Hai)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Học và thực hành tự động co giãn hạ tầng và giám sát hệ thống:
   - [Automate Application Scaling with Amazon EC2 Autoscaling](https://000006.awsfcaj.com/)
   - [Create System Monitor with Amazon Cloudwatch](https://000008.awsfcaj.com/)
2. Cấu hình **Launch Template**, **Auto Scaling Group (ASG)** kết hợp với **Application Load Balancer (ALB)** để tự động tăng/giảm số lượng EC2 instance dựa trên tải CPU.
3. Thực hành tạo **CloudWatch Metrics**, **CloudWatch Alarms** và gửi cảnh báo qua **Amazon SNS** khi CPU vượt ngưỡng 70%.

### Kết quả
- Hiểu rõ cơ chế co giãn tự động (Dynamic Scaling) và cách CloudWatch thu thập metrics hệ thống.
- Nắm vững nền tảng của Amazon CloudWatch và SNS — hai thành phần cốt lõi trong bài Workshop *GHN Logistics Analytics Platform – Data Lakehouse & Apache Iceberg*.

---

## Ngày 20/10/2026 (Thứ Ba)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Học và thực hành quản lý DNS lai (Hybrid DNS) với Amazon Route 53:
   - [Set up an integrated hybrid DNS system between Local and Amazon VPC environments with Amazon Route53](https://000010.awsfcaj.com/)
2. Tìm hiểu về Route 53 Hosted Zones (Public/Private), Routing Policies (Simple, Weighted, Failover, Latency) và Route 53 Resolver (Inbound/Outbound Endpoints).
3. Vẽ bản nháp sơ đồ kiến trúc cho Proposal theo góp ý của mentor hôm 16/10.

### Kết quả
- Hiểu cách phân giải tên miền giữa môi trường On-premises và Amazon VPC thông qua Route 53 Resolver.
- Hoàn thành bản phác thảo kiến trúc tổng thể cho Proposal.

---

## Ngày 21/10/2026 (Thứ Tư) - Lên Văn Phòng AWS (Buổi 3)

**Thời gian:** 09:00 - 17:00  
**Địa điểm:** Văn phòng AWS - Bitexco Financial Tower, TP.HCM

### Công việc đã làm
1. **Học & Thực hành tại văn phòng (Buổi sáng):**
   - Hoàn thành bài tổng hợp của phần *Explore AWS Services*:
     - [Highly Available Web Application Workshop](https://000021.awsfcaj.com/)
   - Bắt đầu học phần **Migrate to AWS (Seamless Cloud Migration Strategies)**:
     - [Migrate virtual servers with AWS VM Import/Export](https://000014.awsfcaj.com/)
2. **Chi tiết thực hành:**
   - Kết hợp VPC đa AZ, NAT Gateway, ALB, EC2 Auto Scaling và RDS Multi-AZ để dựng một kiến trúc ứng dụng web có tính sẵn sàng cao (High Availability).
   - Tìm hiểu quy trình đóng gói máy ảo (OVA/VMDK) từ môi trường truyền thống đẩy lên S3 và dùng AWS CLI (`aws ec2 import-image`) chuyển đổi thành AMI trên AWS.
3. **Bàn luận về Project tại văn phòng (Buổi chiều):**
   - Thảo luận về việc sử dụng **Apache Iceberg & Athena v3 Lakehouse** trên EC2 để thu thập các metrics chi tiết của hệ điều hành (RAM, Disk I/O, Network, Processes) mà CloudWatch mặc định chưa thu thập sẵn.
   - Thống nhất kiến trúc bài Workshop: `EC2 (Apache Iceberg & Athena v3 Lakehouse) -> CloudWatch Metrics & Logs -> S3 (Data Lake lưu trữ dài hạn) + CloudWatch Alarms -> SNS Email Alerts`.

### Kết quả
- Hoàn thành trọn vẹn 16/16 bài lab của học phần **Explore AWS Services - Building Your AWS Foundation**.
- Nắm được kỹ thuật di chuyển máy chủ ảo lên AWS với VM Import/Export.
- Chốt được kiến trúc kỹ thuật cho bài **Workshop GHN Logistics Analytics Platform – Data Lakehouse & Apache Iceberg**.

---

## Tổng Kết Tuần 3

### Kết quả đạt được
- Lên văn phòng AWS đầy đủ 2 buổi (16/10 và 21/10).
- Hoàn thành các bài lab: S3 Static Website (`000057`), Amazon RDS (`000005`), EC2 Auto Scaling (`000006`), CloudWatch (`000008`), Route 53 Hybrid DNS (`000010`), Highly Available Web Application (`000021`) và VM Import/Export (`000014`).
- Chốt khung kiến trúc cho cả Proposal và bài Workshop Monitoring với mentor.

### Kế hoạch Tuần 4
- Lên văn phòng AWS vào ngày **23/10**.
- Học bài **Database Migration Service (DMS & SCT)** và chuyển sang học phần **Optimizing the System - Operate** (Lambda, CloudWatch & Grafana, Tag & Resource Groups, Systems Manager, CloudFormation).
- Soạn thảo chi tiết nội dung Proposal và viết bài Blog kỹ thuật đầu tiên đăng lên cộng đồng AWS.

---

## References

- [Hosting static website with Amazon S3](https://000057.awsfcaj.com/)
- [Create a database on Amazon RDS](https://000005.awsfcaj.com/)
- [Automate Application Scaling with Amazon EC2 Autoscaling](https://000006.awsfcaj.com/)
- [Create System Monitor with Amazon Cloudwatch](https://000008.awsfcaj.com/)
- [Set up an integrated hybrid DNS system with Amazon Route53](https://000010.awsfcaj.com/)
- [Highly Available Web Application Workshop](https://000021.awsfcaj.com/)
- [Migrate virtual servers with AWS VM Import/Export](https://000014.awsfcaj.com/)
