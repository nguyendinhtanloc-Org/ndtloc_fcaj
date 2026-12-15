---
title: "Week 4 - Database Migration, Cloud Operations (Operate), Proposal & Blog 1"
menuTitle: "Tuần 4 (22/10 - 28/10)"
date: 2024-10-01
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

# Week 4 - Database Migration, Cloud Operations (Operate), Proposal & Blog 1

## Thời Gian

22/10/2026 - 28/10/2026

---

## Mục Tiêu Tuần 4

- Hoàn thành học phần **Migrate to AWS** với bài lab di chuyển cơ sở dữ liệu qua **AWS DMS** và **AWS SCT**.
- Hoàn thành trọn vẹn trụ cột **Operate (Operational Excellence)** trong học phần **Optimizing the System**: AWS Lambda automation, CloudWatch & Grafana, Tag & Resource Groups, AWS Systems Manager (SSM) và AWS CloudFormation.
- Lên văn phòng AWS ngày **23/10** để học tập và thảo luận kế hoạch triển khai Project/Workshop.
- Soạn thảo tài liệu **Proposal** và đăng **Bài Blog 1** lên cộng đồng AWS.

---

## Ngày 22/10/2026 (Thứ Năm)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Học và thực hành di chuyển cơ sở dữ liệu lên đám mây trong học phần **Migrate to AWS**:
   - [Database Migration with AWS Database Migration Service (DMS) and Schema Conversion Tool (SCT)](https://000043.awsfcaj.com/)
2. Tìm hiểu quy trình đánh giá và chuyển đổi schema cơ sở dữ liệu không đồng nhất (Heterogeneous Database Migration, ví dụ từ Oracle/SQL Server sang Amazon RDS/Aurora PostgreSQL) bằng **AWS Schema Conversion Tool (SCT)**.
3. Cấu hình **DMS Replication Instance**, Source Endpoint, Target Endpoint và Database Migration Task (Full Load + CDC - Change Data Capture) để di chuyển dữ liệu với thời gian gián đoạn tối thiểu (minimal downtime).

### Kết quả
- Hoàn thành toàn bộ học phần **Migrate to AWS** (2/2 bài lab: `000014` và `000043`).
- Hiểu rõ cơ chế đồng bộ dữ liệu liên tục (CDC) của AWS DMS và ứng dụng của nó trong việc thu thập dữ liệu từ DB giao dịch vào Data Lake.

---

## Ngày 23/10/2026 (Thứ Sáu) - Lên Văn Phòng AWS (Buổi 4)

**Thời gian:** 09:00 - 17:00  
**Địa điểm:** Văn phòng AWS - Bitexco Financial Tower, TP.HCM

### Công việc đã làm
1. **Học & Thực hành tại văn phòng (Buổi sáng):**
   - Bắt đầu học phần **Optimizing the System (Mastering Cloud Excellence) - Trụ cột Operate**:
     - [Automated server shutdown and Slack messaging with AWS Lambda](https://000022.awsfcaj.com/)
     - [Create System Monitor with Amazon Cloudwatch and Grafana](https://000029.awsfcaj.com/)
     - [Manage resources in groups with Tag and Resource Groups](https://000027.awsfcaj.com/)
     - [Manage EC2 service access with Tag through IAM](https://000028.awsfcaj.com/)
2. **Chi tiết thực hành:**
   - Viết hàm **AWS Lambda** kích hoạt theo lịch của Amazon EventBridge để tự động tắt các máy chủ EC2 ngoài giờ làm việc và gửi thông báo qua Webhook lên kênh Slack.
   - Tích hợp **Amazon CloudWatch** làm data source cho **Grafana** để trực quan hóa metrics hệ thống trên dashboard chuyên nghiệp.
   - Áp dụng chiến lược gắn thẻ (**Tagging Strategy**: `Environment`, `Project`, `Owner`), gom nhóm tài nguyên với **AWS Resource Groups** và áp dụng **ABAC (Attribute-Based Access Control)** trong IAM để chỉ cho phép user thao tác trên EC2 có tag tương ứng.
3. **Bàn luận về Project tại văn phòng (Buổi chiều):**
   - Trao đổi với mentor về cách áp dụng kiến thức bài lab `000029` (CloudWatch & Monitoring) và chiến lược gắn Tag (`000027`) vào bài **Workshop GHN Logistics Analytics Platform – Data Lakehouse & Apache Iceberg**.
   - Thảo luận chi tiết về luồng xử lý dữ liệu và cấu trúc lưu trữ Parquet/Partitioning trên S3 cho bản **Proposal (GHN Logistics Analytics Platform (Webhook-first + SQS FIFO + Apache Iceberg))**.

### Kết quả
- Nắm vững cách tự động hóa vận hành bằng AWS Lambda, quản trị tài nguyên theo Tag/ABAC và xây dựng hệ thống giám sát với CloudWatch + Grafana.
- Chốt phương án chuẩn hóa Tag (`Environment = Dev/Prod`, `Service = Monitoring`) cho các tài nguyên trong bài Workshop.

---

## Ngày 24/10/2026 (Thứ Bảy) & Ngày 25/10/2026 (Chủ Nhật)

**Thời gian:** Nghỉ cuối tuần  
**Địa điểm:** Nhà

- Nghỉ cuối tuần và ôn tập các khái niệm về AWS Systems Manager và Infrastructure as Code.

---

## Ngày 26/10/2026 (Thứ Hai)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Học và thực hành quản trị đội máy chủ tập trung và truy cập an toàn không cần mở port SSH:
   - [Service management and task automation using AWS System Manager](https://000031.awsfcaj.com/)
   - [Working with AWS System Manager - Session Manager](https://000058.awsfcaj.com/)
2. Cấu hình IAM Role `AmazonSSMManagedInstanceCore` cho EC2 để kết nối vào máy chủ thông qua **SSM Session Manager** ngay trên trình duyệt mà không cần mở port 22 hay quản lý SSH key pair.
3. Thực hành chạy lệnh hàng loạt trên nhiều EC2 instance bằng **SSM Run Command** và tự động vá lỗi hệ điều hành với **Patch Manager**.

### Kết quả
- Hiểu cách loại bỏ rủi ro lộ port SSH và Bastion Host bằng AWS Systems Manager Session Manager.
- Biết cách dùng SSM Run Command để cài đặt agent (như GHN Lakehouse (Apache Iceberg) hoặc CloudWatch Agent) đồng loạt lên nhiều máy chủ.

---

## Ngày 27/10/2026 (Thứ Ba)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Hoàn thành bài cuối trong trụ cột **Operate** — tự động hóa hạ tầng với Infrastructure as Code (IaC):
   - [Initialize Infrastructure as Code with AWS CloudFormation](https://000037.awsfcaj.com/)
2. Tìm hiểu cấu trúc template YAML/JSON của **AWS CloudFormation** (`Parameters`, `Resources`, `Outputs`), cách khởi tạo Stack, cập nhật Change Sets và tự động rollback khi gặp lỗi.
3. So sánh cách tiếp cận giữa AWS CloudFormation YAML và **AWS CDK (Python)** để chuẩn bị viết hạ tầng `AnalyticsStack` (Mục 5.8) cho dự án GHN Lakehouse.

### Kết quả
- Hoàn thành trọn vẹn 7/7 bài lab thuộc trụ cột **Operate** trong học phần *Optimizing the System*.
- Hiểu rõ tư duy khai báo hạ tầng bằng mã nguồn (IaC) giúp tái tạo môi trường nhanh chóng và đồng nhất.

---

## Ngày 28/10/2026 (Thứ Tư)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. **Soạn thảo tài liệu Proposal:**
   - Viết chi tiết các phần: Mô tả vấn đề, Mục tiêu kinh doanh & kỹ thuật, Kiến trúc tổng thể và Luồng dữ liệu cho tài liệu Proposal trong thư mục `content/2-Proposal/`.
2. **Viết và đăng Bài Blog 1 lên cộng đồng AWS:**
   - Biên soạn và đăng bài chia sẻ chuyên đề Data Engineering: **"AWS Glue - ETL dành cho người mới bắt đầu"** lên cộng đồng AWS Study Group.
   - **Link bài đăng:** [AWS Glue - ETL dành cho người mới bắt đầu](https://www.facebook.com/share/p/1CkAXpZ1RC/)

### Kết quả
- Hoàn thành bản thảo chi tiết của Proposal.
- Đăng thành công **Bài Blog 1 (1/3)** lên cộng đồng AWS.

---

## Tổng Kết Tuần 4

### Kết quả đạt được
- Lên văn phòng AWS buổi thứ 4 (23/10/2026).
- Hoàn thành bài lab Database Migration (`000043`) và toàn bộ 7 bài lab của trụ cột **Operate** (`000022`, `000029`, `000027`, `000028`, `000031`, `000058`, `000037`).
- Soạn thảo xong bản nháp chi tiết của Proposal và hoàn thành **Bài Blog 1/3** trên cộng đồng AWS.

### Kế hoạch Tuần 5
- Lên văn phòng AWS 2 buổi vào ngày **30/10** và **03/11**.
- Học trọn vẹn 2 trụ cột **Security** (SSO, IAM Permission Boundary, Role Condition, Security Hub, WAF, KMS) và **Reliability** (AWS Backup, VPC Peering, Transit Gateway).
- Review và chốt toàn bộ Proposal + đề cương Workshop với mentor tại văn phòng.

---

## References

- [Database Migration with AWS DMS and SCT](https://000043.awsfcaj.com/)
- [Automated server shutdown and Slack messaging with AWS Lambda](https://000022.awsfcaj.com/)
- [Create System Monitor with Amazon Cloudwatch and Grafana](https://000029.awsfcaj.com/)
- [Manage resources in groups with Tag and Resource Groups](https://000027.awsfcaj.com/)
- [Manage EC2 service access with Tag through IAM](https://000028.awsfcaj.com/)
- [Service management and task automation using AWS System Manager](https://000031.awsfcaj.com/)
- [Working with AWS System Manager - Session Manager](https://000058.awsfcaj.com/)
- [Initialize Infrastructure as Code with AWS CloudFormation](https://000037.awsfcaj.com/)
- [Bài Blog 1 trên cộng đồng AWS](https://www.facebook.com/share/p/1CkAXpZ1RC/)
