---
title: "Week 6 - Performance, Cost Optimization, Khởi Tạo Lakehouse Local & Blog 2"
menuTitle: "Tuần 6 (05/11 - 11/11)"
date: 2024-10-01
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

# Week 6 - Performance, Cost Optimization, Khởi Tạo Lakehouse Local & Blog 2

## Thời Gian

05/11/2026 - 11/11/2026

---

## Mục Tiêu Tuần 6

- Hoàn thành toàn bộ 2 trụ cột cuối cùng của học phần **Optimizing the System**: **Performance** (8 bài lab) và **Optimizing Costs** (4 bài lab).
- Lên văn phòng AWS ngày **10/11** để học phân tích chi phí nâng cao bằng **AWS Glue & Amazon Athena**, đồng thời bàn luận với mentor về việc tối ưu chi phí cho hệ thống Workshop.
- Thử nghiệm (PoC) khởi tạo Local Docker Lakehouse (Trino 435 + MinIO + Iceberg REST) và chạy DDL Iceberg và đăng **Bài Blog 2** chia sẻ kiến thức lên cộng đồng AWS.

---

## Ngày 05/11/2026 (Thứ Năm)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Bắt đầu trụ cột **Performance** trong học phần **Optimizing the System**:
   - [Deploy Applications with Docker](https://000015.awsfcaj.com/)
   - [Deploy Applications to Amazon Elastic Container Service (Amazon ECS)](https://000016.awsfcaj.com/)
2. Thực hành đóng gói ứng dụng thành Docker container image, đẩy lên **Amazon ECR (Elastic Container Registry)** và triển khai Task Definition / Service trên **Amazon ECS**.

### Kết quả
- Nắm vững quy trình container hóa ứng dụng với Docker và vận hành cluster trên Amazon ECS.

---

## Ngày 06/11/2026 (Thứ Sáu)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Học và thực hành tự động hóa CI/CD và các giải pháp lưu trữ hiệu năng cao trong trụ cột **Performance**:
   - [Deploy Applications with AWS CodePipeline](https://000017.awsfcaj.com/)
   - [Automating Application Deployment AWS CodePipeline](https://000023.awsfcaj.com/)
   - [Store unlimited data on AWS with File Storage Gateway](https://000024.awsfcaj.com/)
   - [Implement Universal Repository for Windows using FSx](https://000025.awsfcaj.com/)
2. Kết nối Source (CodeCommit/GitHub), Build (CodeBuild) và Deploy (CodeDeploy/ECS) thành một pipeline tự động trên **AWS CodePipeline**.
3. Tìm hiểu kiến trúc lưu trữ lai (Hybrid Storage) với **AWS Storage Gateway** và hệ thống file chia sẻ hiệu năng cao với **Amazon FSx for Windows File Server**.

### Kết quả
- Xây dựng thành công luồng CI/CD tự động build và deploy khi có commit mới.
- Hiểu rõ cách kết nối hệ thống lưu trữ tại chỗ (on-premises) với S3 qua File Storage Gateway.

---

## Ngày 07/11/2026 (Thứ Bảy) & Ngày 08/11/2026 (Chủ Nhật)

**Thời gian:** Nghỉ cuối tuần  
**Địa điểm:** Nhà

- Nghỉ cuối tuần và đọc trước tài liệu về kiến trúc Data Lake trên AWS và cơ sở dữ liệu NoSQL Amazon DynamoDB.

---

## Ngày 09/11/2026 (Thứ Hai)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Hoàn thành 2 bài lab cuối của trụ cột **Performance** (rất sát với định hướng Data Engineering):
   - [Building Data lake on AWS](https://000035.awsfcaj.com/)
   - [Advanced Architecture with Amazon DynamoDB](https://000039.awsfcaj.com/)
2. Thực hành xây dựng kiến trúc **Data Lake** trên Amazon S3 kết hợp **AWS Glue Data Catalog**, **AWS Glue Crawler** và truy vấn dữ liệu bằng SQL qua **Amazon Athena**.
3. Tìm hiểu thiết kế bảng Single-Table Design, Partition Key / Sort Key, GSI/LSI, DynamoDB Streams và DAX (DynamoDB Accelerator) trên **Amazon DynamoDB**.

### Kết quả
- Hoàn thành trọn vẹn 8/8 bài lab của trụ cột **Performance**.
- Thực hành thành công luồng `S3 -> AWS Glue Crawler -> Glue Data Catalog -> Amazon Athena`, đây cũng chính là luồng cốt lõi dùng trong cả Proposal và phần S3 Data Lake của bài Workshop.

---

## Ngày 10/11/2026 (Thứ Ba) - Lên Văn Phòng AWS (Buổi 7)

**Thời gian:** 09:00 - 17:00  
**Địa điểm:** Văn phòng AWS - Bitexco Financial Tower, TP.HCM

### Công việc đã làm
1. **Học & Thực hành tại văn phòng (Buổi sáng):**
   - Học trọn vẹn 4 bài lab thuộc trụ cột **Optimizing Costs**:
     - [Optimize cost with Savings Plans, Reserved Instance, Reserved DB Instance](https://000042.awsfcaj.com/)
     - [Choose the right serving size for Amazon EC2 Resource Optimization](https://000032.awsfcaj.com/)
     - [Visualize Cost of Usage on AWS](https://000034.awsfcaj.com/)
     - [Advanced usage cost analysis with AWS Glue and Amazon Athena](https://000040.awsfcaj.com/)
2. **Chi tiết thực hành:**
   - Phân tích bài toán tối ưu chi phí dài hạn với **Compute/EC2 Savings Plans**, **Reserved Instances (RI)** và sử dụng **AWS Compute Optimizer** để chọn đúng kích thước máy chủ (**Right-sizing**).
   - Xuất báo cáo **AWS Cost and Usage Report (CUR)** vào S3, dùng **AWS Glue Crawler** đánh mục lục và chạy truy vấn SQL trên **Amazon Athena** để phân tích chi phí chi tiết đến từng tài nguyên và từng giờ.
3. **Bàn luận về Project & Thử nghiệm PoC tại văn phòng (Buổi chiều):**
   - Thực hiện bản thử nghiệm (Proof of Concept) cho Module 03 (Lakehouse) ngay tại văn phòng: chạy Docker Compose (Trino 435 + MinIO + Iceberg REST + LocalStack), khởi tạo bảng Apache Iceberg (`sql/06_create_local_lakehouse.sql`) và thử nghiệm `MERGE INTO` từ `bronze_staging` sang `silver.orders`.
   - Thảo luận với mentor về **ADR 005** (tối ưu chi phí Lakehouse): chọn **Amazon Athena v3 Serverless `MERGE INTO`** trên Apache Iceberg thay cho cụm AWS Glue PySpark định kỳ, giúp giảm chi phí compute từ `$30–$60/tháng` xuống **dưới `$2/tháng`**, kết hợp S3 Lifecycle Policy chuyển `S3 Raw` sang Glacier sau 30 ngày.

### Kết quả
- Hoàn thành toàn bộ học phần lớn **Optimizing the System - Mastering Cloud Excellence** (đủ cả 5 trụ cột: Operate, Security, Reliability, Performance, Optimizing Costs).
- Chạy thành công bản Lakehouse Local (Trino & Apache Iceberg) Agent đẩy metrics từ EC2 lên CloudWatch và nhận được các góp ý rất giá trị từ mentor để viết mục **5.10 - Cost Estimation** trong bài Workshop.

---

## Ngày 11/11/2026 (Thứ Tư)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Ghi chép lại toàn bộ các câu lệnh SQL DDL/DML (`sql/01`–`sql/04`) và script `init_lakehouse_local.py` đã thử nghiệm thành công tại văn phòng để chuẩn bị hoàn thiện Module 03.
2. **Viết và đăng Bài Blog 2 lên cộng đồng AWS:**
   - Biên soạn và đăng bài chia sẻ thứ 2 trong chuỗi bài ETL trên AWS: **"AWS Glue vs AWS Lambda - Chọn cái nào cho công việc ETL của bạn?"** lên cộng đồng AWS Study Group.
   - **Link bài đăng:** [AWS Glue vs AWS Lambda - Chọn cái nào cho công việc ETL của bạn?](https://www.facebook.com/share/p/1MEdvLQcVQ/)

### Kết quả
- Lưu trữ đầy đủ bộ cấu hình chuẩn của Apache Iceberg & Athena v3 Lakehouse và IAM Role cho bài Workshop.
- Đăng thành công **Bài Blog 2 (2/3)** lên cộng đồng AWS.

---

## Tổng Kết Tuần 6

### Kết quả đạt được
- Lên văn phòng AWS buổi thứ 7 (10/11/2026).
- Hoàn thành 12 bài lab thuộc 2 trụ cột **Performance** (`000015`, `000016`, `000017`, `000023`, `000024`, `000025`, `000035`, `000039`) và **Optimizing Costs** (`000042`, `000032`, `000034`, `000040`).
- Hoàn tất thử nghiệm PoC cho bài Workshop *GHN Logistics Analytics Platform – Data Lakehouse & Apache Iceberg* và đăng xong **Bài Blog 2/3**.

### Kế hoạch Tuần 7
- Học chuyên đề **Modernize the Application - Cloud-Native Application Transformation** (17 bài lab về Microservices, Step Functions và chuỗi Serverless với Lambda, API Gateway, SAM, Cognito, SQS/SNS, X-Ray, AppSync).
- Viết chi tiết và thực hành từng bước từ **Mục 5.1 đến Mục 5.6** của bài Workshop trên Hugo site.

---

## References

- [Deploy Applications with Docker](https://000015.awsfcaj.com/)
- [Deploy Applications to Amazon ECS](https://000016.awsfcaj.com/)
- [Deploy Applications with AWS CodePipeline](https://000017.awsfcaj.com/)
- [Automating Application Deployment AWS CodePipeline](https://000023.awsfcaj.com/)
- [Store unlimited data on AWS with File Storage Gateway](https://000024.awsfcaj.com/)
- [Implement Universal Repository for Windows using FSx](https://000025.awsfcaj.com/)
- [Building Data lake on AWS](https://000035.awsfcaj.com/)
- [Advanced Architecture with Amazon DynamoDB](https://000039.awsfcaj.com/)
- [Optimize cost with Savings Plans and Reserved Instances](https://000042.awsfcaj.com/)
- [Choose the right serving size for Amazon EC2 Resource Optimization](https://000032.awsfcaj.com/)
- [Visualize Cost of Usage on AWS](https://000034.awsfcaj.com/)
- [Advanced usage cost analysis with AWS Glue and Amazon Athena](https://000040.awsfcaj.com/)
- [Bài Blog 2 trên cộng đồng AWS](https://www.facebook.com/share/p/1MEdvLQcVQ/)
