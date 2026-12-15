---
title: "Week 7 - Modernize the Application (Microservices & Serverless) & Xây Dựng Workshop (Phần 1)"
menuTitle: "Tuần 7 (12/11 - 18/11)"
date: 2024-10-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

# Week 7 - Modernize the Application (Microservices & Serverless) & Xây Dựng Workshop (Phần 1)

## Thời Gian

12/11/2026 - 18/11/2026

---

## Mục Tiêu Tuần 7

- Hoàn thành toàn bộ 17 bài lab trong học phần **Modernize the Application - Cloud-Native Application Transformation** (chuyển đổi Monolith sang Microservices, Event-Driven Architecture, AWS Step Functions và chuỗi bài thực hành chuyên sâu về Serverless).
- Triển khai thực tế và biên soạn tài liệu song ngữ cho nửa đầu của bài **Workshop GHN Logistics Analytics Platform – Data Lakehouse & Apache Iceberg** (từ **Mục 5.1 đến Mục 5.6**).

---

## Ngày 12/11/2026 (Thứ Năm)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Bắt đầu học phần **Modernize the Application** với nhóm bài chuyển đổi ứng dụng nguyên khối (Monolith) sang Microservices:
   - [Application Migrate Monolith](https://000050.awsfcaj.com/)
   - [Auto-release apps](https://000051.awsfcaj.com/)
   - [Create a Microservice](https://000052.awsfcaj.com/)
2. Tìm hiểu quy trình phân rã một ứng dụng Java Spring Boot nguyên khối thành các microservices độc lập theo từng miền nghiệp vụ (Bounded Contexts) và tự động hóa quy trình phát hành ứng dụng.

### Kết quả
- Nắm vững tư duy thiết kế Microservices và quy trình chuyển đổi từng bước (Strangler Fig Pattern) từ Monolith lên Cloud-Native.

---

## Ngày 13/11/2026 (Thứ Sáu)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Học tiếp chuỗi bài tái cấu trúc dữ liệu, giao tiếp bất đồng bộ (Event-Driven) và tích hợp AI trong học phần **Modernize the Application**:
   - [Data and workflow restructuring](https://000053.awsfcaj.com/)
   - [Microservices Messaging and Eventing](https://000054.awsfcaj.com/)
   - [Create and authenticate Single Page Application](https://000055.awsfcaj.com/)
   - [Experience AI services on AWS](https://000056.awsfcaj.com/)
2. Tìm hiểu cách tách cơ sở dữ liệu dùng chung thành Database-per-Service, kết nối các microservices thông qua hàng đợi tin nhắn / event bus và tích hợp các dịch vụ AI có sẵn của AWS (Rekognition, Polly, Translate, Comprehend).

### Kết quả
- Hiểu rõ kiến trúc hướng sự kiện (Event-Driven Architecture) giúp giảm sự phụ thuộc chặt (tight coupling) giữa các dịch vụ và ứng dụng ngay vào thiết kế luồng thu thập dữ liệu của Project Proposal.

---

## Ngày 14/11/2026 (Thứ Bảy) & Ngày 15/11/2026 (Chủ Nhật)

**Thời gian:** Nghỉ cuối tuần  
**Địa điểm:** Nhà

- Nghỉ cuối tuần và đọc trước tài liệu về AWS Step Functions và AWS Serverless Application Model (AWS SAM).

---

## Ngày 16/11/2026 (Thứ Hai)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Học và thực hành điều phối workflow với Step Functions và bắt đầu chuỗi bài **Serverless**:
   - [Getting Started with AWS Step Functions](https://000047.awsfcaj.com/)
   - [Serverless - Lambda interacting with S3 and DynamoDB](https://000078.awsfcaj.com/)
   - [Serverless - Build Frontend to call API Gateway](https://000079.awsfcaj.com/)
   - [Serverless - Deploying applications with SAM](https://000080.awsfcaj.com/)
2. Thiết kế State Machine trên **AWS Step Functions** để điều phối luồng xử lý đa bước có xử lý lỗi (Retry/Catch).
3. Thực hành viết hàm **AWS Lambda** đọc/ghi dữ liệu trên **S3** và **DynamoDB**, kết nối với Frontend qua **Amazon API Gateway** và đóng gói triển khai nhanh bằng **AWS SAM (Serverless Application Model)**.

### Kết quả
- Thành thạo mô hình ứng dụng Serverless (API Gateway + Lambda + DynamoDB + S3) và công cụ triển khai IaC chuyên dụng cho Serverless là AWS SAM.

---

## Ngày 17/11/2026 (Thứ Ba)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Hoàn thành 6 bài lab cuối trong chuỗi **Serverless** nâng cao:
   - [Serverless - Authentication with Amazon Cognito](https://000081.awsfcaj.com/)
   - [Serverless - Setting up SSL for your serverless app](https://000082.awsfcaj.com/)
   - [Serverless - Processing orders with SQS and SNS](https://000083.awsfcaj.com/)
   - [Serverless - CI/CD with AWS CodePipeline](https://000084.awsfcaj.com/)
   - [Serverless - Monitoring Serverless app with CloudWatch and X-Ray](https://000085.awsfcaj.com/)
   - [Serverless - Introduction to AWS AppSync](https://000086.awsfcaj.com/)
2. Tìm hiểu cách xác thực người dùng với **Amazon Cognito User Pools**, cấu hình chứng chỉ SSL/TLS qua **AWS Certificate Manager (ACM)**, xử lý đơn hàng bất đồng bộ với **Amazon SQS & SNS**, theo vết phân tán (distributed tracing) với **AWS X-Ray** và xây dựng GraphQL API thời gian thực với **AWS AppSync**.

### Kết quả
- Hoàn thành trọn vẹn 17/17 bài lab của học phần **Modernize the Application**.
- Đặc biệt bài lab `000083` (SQS & SNS) và `000085` (Monitoring với CloudWatch & X-Ray) bổ trợ trực tiếp cho việc thiết kế hệ thống Observability & Alerting trong bài Workshop.

---

## Ngày 18/11/2026 (Thứ Tư)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. **Triển khai và biên soạn nội dung Workshop (Mục 5.1 – 5.6)** trong thư mục `content/5-Workshop/`:
   - [5.1 - Tổng quan Workshop](../../5-Workshop/5.1-Workshop-overview/): Mô tả kiến trúc, use-case và lợi ích của Apache Iceberg & Athena v3 Lakehouse trên AWS.
   - [5.2 - Chuẩn bị (Prerequisite)](../../5-Workshop/5.2-Prerequisite/): Hướng dẫn chi tiết tạo VPC, Security Group, IAM Role (`GHN Lakehouse (Apache Iceberg)CloudWatchS3Role`) và khởi tạo EC2 instance.
   - [5.3 - Khởi Tạo Lakehouse & Bảng Apache Iceberg (DDL)](../../5-Workshop/5.3-Iceberg-DDL/): Tạo schema `bronze_staging`, `ghn_analytics` và các bảng Iceberg phân vùng (`days(created_date)`, `bucket(order_code, 16)`).
   - [5.4 - Luồng Bronze & Bronze Staging Projection](../../5-Workshop/5.4-Bronze-Staging/): Lưu JSON bất biến (`raw_uri`), cách ly dữ liệu lỗi (`quarantine_records`) và chiếu dữ liệu Parquet sang Staging.
   - [5.5 - Tầng Silver & Two-Level State Machine (`MERGE INTO`)](../../5-Workshop/5.5-Silver-Merge/): Viết SQL `MERGE INTO` chống trùng lặp cho `order_events` và Pre-dedup `ROW_NUMBER()` chống clock-skew / stale out-of-order cho `orders`.
   - [5.6 - Gold KPIs & Bảo trì Iceberg](../../5-Workshop/5.6-Gold-Maintenance/): Viết SQL tổng hợp tầng Gold (`delivery_kpis`, `shop_daily_kpis`, `route_kpis`) không chứa PII và script bảo trì `OPTIMIZE BIN_PACK` + `VACUUM`.

### Kết quả
- Hoàn thành triển khai thực tế và viết xong tài liệu song ngữ (VI & EN) cho 6/11 phần đầu tiên của bài Workshop.

---

## Tổng Kết Tuần 7

### Kết quả đạt được
- Hoàn thành toàn bộ 17 bài lab trong học phần **Modernize the Application** (`000047`, `000050`–`000056`, `000078`–`000086`).
- Hoàn thiện 6 phần đầu (`5.1` đến `5.6`) của bài **Workshop: GHN Logistics Analytics Platform – Data Lakehouse & Apache Iceberg**.

### Kế hoạch Tuần 8
- Học học phần **Container Services** (Lightsail Containers, Amazon EKS, Fargate, CI/CD trên EKS).
- Hoàn thiện 5 phần còn lại của bài Workshop (`5.7` Masking View & BI, `5.8` AWS CDK `AnalyticsStack`, `5.9` Unit & Chaos Testing, `5.10` Cost Estimation, `5.11` Clean-up).
- Lên văn phòng AWS vào ngày **25/11** để học chuyên đề **Data & Analytics** và báo cáo/demo bản nháp Workshop với mentor.

---

## References

- [Application Migrate Monolith](https://000050.awsfcaj.com/)
- [Auto-release apps](https://000051.awsfcaj.com/)
- [Create a Microservice](https://000052.awsfcaj.com/)
- [Data and workflow restructuring](https://000053.awsfcaj.com/)
- [Microservices Messaging and Eventing](https://000054.awsfcaj.com/)
- [Create and authenticate Single Page Application](https://000055.awsfcaj.com/)
- [Experience AI services on AWS](https://000056.awsfcaj.com/)
- [Getting Started with AWS Step Functions](https://000047.awsfcaj.com/)
- [Serverless Series (000078 - 000086)](https://000078.awsfcaj.com/)
