---
title: "Week 5 - Security, Reliability & Chốt Đề Cương Proposal / Workshop"
menuTitle: "Tuần 5 (29/10 - 04/11)"
date: 2024-10-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

# Week 5 - Security, Reliability & Chốt Đề Cương Proposal / Workshop

## Thời Gian

29/10/2026 - 04/11/2026

---

## Mục Tiêu Tuần 5

- Hoàn thành trọn vẹn trụ cột **Security** (6 bài lab) và trụ cột **Reliability** (3 bài lab) trong học phần **Optimizing the System - Mastering Cloud Excellence**.
- Lên văn phòng AWS 2 buổi (**30/10** và **03/11**) để thực hành chuyên sâu về bảo mật, kết nối mạng đa VPC và thảo luận với mentor.
- Rà soát kiến trúc bảo mật, độ tin cậy và chốt đề cương chính thức cho **Proposal** cùng 11 phần của bài **Workshop GHN Logistics Analytics Platform – Data Lakehouse & Apache Iceberg**.

---

## Ngày 29/10/2026 (Thứ Năm)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Bắt đầu nghiên cứu trụ cột **Security** trong học phần **Optimizing the System**:
   - [Set Single Sign-On (Amazon SSO) for the Organization](https://000012.awsfcaj.com/)
   - [Limit User Permissions with IAM Permission Boundary](https://000030.awsfcaj.com/)
2. Tìm hiểu cách quản trị đa tài khoản với **AWS Organizations** và thiết lập đăng nhập một lần qua **AWS IAM Identity Center (Amazon SSO)**.
3. Thực hành tạo **IAM Permission Boundary** để đặt giới hạn quyền tối đa (maximum permissions) mà một IAM User hoặc Role có thể nhận được, ngăn chặn rủi ro leo thang đặc quyền khi phân quyền tạo role cho developer.

### Kết quả
- Hiểu rõ cơ chế giao nhau (intersection) giữa Identity-based Policy và Permission Boundary trong AWS IAM.
- Chuẩn bị sẵn môi trường tài khoản để thực hành các bài lab bảo mật nâng cao tại văn phòng vào ngày 30/10.

---

## Ngày 30/10/2026 (Thứ Sáu) - Lên Văn Phòng AWS (Buổi 5)

**Thời gian:** 09:00 - 17:00  
**Địa điểm:** Văn phòng AWS - Bitexco Financial Tower, TP.HCM

### Công việc đã làm
1. **Học & Thực hành tại văn phòng (Buổi sáng):**
   - Tiếp tục chuỗi bài lab thuộc trụ cột **Security**:
     - [Limiting Role Transfer by Condition](https://000044.awsfcaj.com/)
     - [Check security benchmarks with AWS Security Hub](https://000018.awsfcaj.com/)
     - [Securing Applications and APIs with Web Application Firewall (AWS WAF)](https://000026.awsfcaj.com/)
     - [Key Management with Key Management Service (AWS KMS)](https://000033.awsfcaj.com/)
2. **Chi tiết thực hành:**
   - Sử dụng `Condition` trong chính sách `iam:PassRole` để kiểm soát chặt chẽ dịch vụ và tài nguyên nào được phép nhận IAM Role.
   - Kích hoạt **AWS Security Hub** để tự động đánh giá mức độ tuân thủ bảo mật của tài khoản theo bộ tiêu chuẩn **CIS AWS Foundations Benchmark**.
   - Cấu hình **AWS WAF** Web ACL bảo vệ ứng dụng trước các cuộc tấn công phổ biến (SQL Injection, XSS, Rate-limiting) và sử dụng **AWS KMS** để tạo Customer Managed Key (CMK) mã hóa dữ liệu trên S3 và EBS.
3. **Bàn luận về Project tại văn phòng (Buổi chiều):**
   - Cùng mentor rà soát khía cạnh bảo mật cho Project Proposal và Workshop:
     - Áp dụng IAM Role với quyền tối thiểu (chỉ cho phép `cloudwatch:PutMetricData`, `logs:PutLogEvents` và `s3:PutObject` vào đúng prefix của bucket) cho Apache Iceberg & Athena v3 Lakehouse.
     - Bổ sung mã hóa Server-Side Encryption (SSE-S3 / SSE-KMS) và chặn toàn bộ Public Access trên S3 Data Lake.

### Kết quả
- Hoàn thành trọn vẹn 6/6 bài lab thuộc trụ cột **Security**.
- Chuẩn hóa thiết kế IAM Policy và bảo mật S3 cho cả Proposal và Workshop theo chuẩn Zero-trust & Least Privilege.

---

## Ngày 31/10/2026 (Thứ Bảy) & Ngày 01/11/2026 (Chủ Nhật)

**Thời gian:** Nghỉ cuối tuần  
**Địa điểm:** Nhà

- Nghỉ cuối tuần và đọc trước tài liệu về sao lưu dữ liệu (AWS Backup) và kết nối mạng liên VPC (VPC Peering, Transit Gateway).

---

## Ngày 02/11/2026 (Thứ Hai)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Bắt đầu trụ cột **Reliability** trong học phần **Optimizing the System**:
   - [Implement a system backup plan with AWS Backup](https://000013.awsfcaj.com/)
2. Thực hành thiết lập **Backup Plan** tự động theo lịch (Daily/Weekly), cấu hình **Backup Vault** và chính sách lưu giữ (Retention Period) cho các tài nguyên EC2, EBS và RDS.
3. Tìm hiểu các chỉ số **RTO (Recovery Time Objective)** và **RPO (Recovery Point Objective)** trong thiết kế hệ thống chịu lỗi.

### Kết quả
- Xây dựng thành công kế hoạch sao lưu tập trung tự động bằng AWS Backup.
- Áp dụng được khái niệm RTO/RPO vào phần đánh giá độ tin cậy của tài liệu Proposal.

---

## Ngày 03/11/2026 (Thứ Ba) - Lên Văn Phòng AWS (Buổi 6)

**Thời gian:** 09:00 - 17:00  
**Địa điểm:** Văn phòng AWS - Bitexco Financial Tower, TP.HCM

### Công việc đã làm
1. **Học & Thực hành tại văn phòng (Buổi sáng):**
   - Hoàn thành 2 bài lab còn lại của trụ cột **Reliability**:
     - [Linking Virtual Private Clouds (VPCs) with VPC Peering](https://000019.awsfcaj.com/)
     - [Centrally manage connections with AWS Transit Gateway](https://000020.awsfcaj.com/)
2. **Chi tiết thực hành:**
   - Thiết lập kết nối **VPC Peering** giữa 2 VPC có dải CIDR không trùng nhau và cập nhật Route Tables hai chiều để các EC2 instance giao tiếp qua IP nội bộ.
   - Khi số lượng VPC tăng lên (mô hình Hub-and-Spoke), triển khai **AWS Transit Gateway** để quản lý định tuyến tập trung thay vì phải tạo lưới kết nối phức tạp (full-mesh VPC Peering).
3. **Bàn luận về Project tại văn phòng (Buổi chiều):**
   - Hoàn thiện và chốt 2 bản tài liệu Proposal trong thư mục `content/2-Proposal/`:
     - [PROPOSAL: GHN Logistics Analytics Platform](../../2-Proposal/../2-Proposal/)
     - [PROPOSAL: Module 03: Data Lakehouse & Apache Iceberg (Member 3)](../../2-Proposal/../2-Proposal/)
   - Thống nhất với mentor cấu trúc 11 phần cho bài **Workshop: GHN Logistics Analytics Platform – Data Lakehouse & Apache Iceberg** (từ 5.1 Tổng quan đến 5.11 Clean-up).

### Kết quả
- Hoàn thành trọn vẹn 3/3 bài lab thuộc trụ cột **Reliability**.
- Chốt hoàn toàn nội dung Proposal và khung 11 mục của bài Workshop.

---

## Ngày 04/11/2026 (Thứ Tư)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Cập nhật các sơ đồ kiến trúc (`edge_architecture.jpeg`, `platform_architecture.jpeg`) và bảng tính chi phí chi tiết vào thư mục `content/2-Proposal/` và `static/images/2-Proposal/`.
2. Tạo cấu trúc thư mục cho 11 phần của bài Workshop trong `content/5-Workshop/` (cả bản tiếng Việt và tiếng Anh).

### Kết quả
- Hoàn thiện tài liệu Proposal trên Hugo repository.
- Dựng xong khung mục lục cho toàn bộ bài Workshop.

---

## Tổng Kết Tuần 5

### Kết quả đạt được
- Lên văn phòng AWS đầy đủ 2 buổi (30/10 và 03/11).
- Hoàn thành 9 bài lab thuộc 2 trụ cột **Security** (`000012`, `000030`, `000044`, `000018`, `000026`, `000033`) và **Reliability** (`000013`, `000019`, `000020`).
- Hoàn tất tài liệu Proposal và chốt đề cương 11 phần cho bài Workshop với mentor.

### Kế hoạch Tuần 6
- Lên văn phòng AWS vào ngày **10/11**.
- Hoàn thành 2 trụ cột cuối của *Optimizing the System*: **Performance** (Docker, ECS, CodePipeline, Storage Gateway, FSx, Data Lake, DynamoDB) và **Optimizing Costs** (Savings Plans/RI, EC2 Right-sizing, Cost Visualization, Glue & Athena Cost Analysis).
- Thử nghiệm thực tế Apache Iceberg & Athena v3 Lakehouse trên EC2 và viết **Bài Blog 2** chia sẻ lên cộng đồng AWS.

---

## References

- [Set Single Sign-On (Amazon SSO) for the Organization](https://000012.awsfcaj.com/)
- [Limit User Permissions with IAM Permission Boundary](https://000030.awsfcaj.com/)
- [Limiting Role Transfer by Condition](https://000044.awsfcaj.com/)
- [Check security benchmarks with AWS Security Hub](https://000018.awsfcaj.com/)
- [Securing Applications and APIs with AWS WAF](https://000026.awsfcaj.com/)
- [Key Management with AWS KMS](https://000033.awsfcaj.com/)
- [Implement a system backup plan with AWS Backup](https://000013.awsfcaj.com/)
- [Linking VPCs with VPC Peering](https://000019.awsfcaj.com/)
- [Centrally manage connections with AWS Transit Gateway](https://000020.awsfcaj.com/)
