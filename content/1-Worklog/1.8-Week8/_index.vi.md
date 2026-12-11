---
title: "Week 8 - Container Services, Data & Analytics & Hoàn Thiện Workshop (Phần 2)"
menuTitle: "Tuần 8 (19/11 - 25/11)"
date: 2024-10-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

# Week 8 - Container Services, Data & Analytics & Hoàn Thiện Workshop (Phần 2)

## Thời Gian

19/11/2026 - 25/11/2026

---

## Mục Tiêu Tuần 8

- Hoàn thành toàn bộ 5 bài lab trong học phần **Container Services - Container Orchestration Mastery** (Lightsail Containers, Amazon EKS, AWS Fargate, CI/CD với CodePipeline & GitHub).
- Hoàn thiện 5 phần còn lại của bài **Workshop GHN Logistics Analytics Platform – Data Lakehouse & Apache Iceberg** (từ **Mục 5.7 đến Mục 5.11**: Dashboard, Terraform IaC, Testing, Cost Estimation, Clean-up).
- Lên văn phòng AWS ngày **25/11** để học chuyên đề trọng tâm **Data & Analytics** (Data Lake & Analytics Services trên AWS) và demo/review dự án cùng mentor.

---

## Ngày 19/11/2026 (Thứ Năm)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Bắt đầu học phần **Container Services - Container Orchestration Mastery**:
   - [Getting Started with Amazon Lightsail Containers (Amazon Lightsail)](https://000046.awsfcaj.com/vi/)
   - [Get started with Amazon EKS](https://000126.awsfcaj.com/vi/)
2. Thực hành triển khai nhanh container service trên **Amazon Lightsail Containers**.
3. Khởi tạo cụm Kubernetes quản lý trên **Amazon EKS** bằng `eksctl`, cấu hình `kubectl`, triển khai Deployment, Service và Ingress để phân phối lưu lượng vào các Pods.

### Kết quả
- Hiểu rõ kiến trúc Control Plane và Worker Nodes (Managed Node Groups) của Amazon EKS.

---

## Ngày 20/11/2026 (Thứ Sáu)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Hoàn thành 3 bài lab tiếp theo trong học phần **Container Services**:
   - [CI/CD with CodePipeline](https://000152.awsfcaj.com/vi/)
   - [Monolith to Microservices with Docker and AWS Fargate](https://000067.awsfcaj.com/vi/)
   - [CI/CD on EKS with CodePipeline and GitHub](https://000062.awsfcaj.com/vi/)
2. Thực hành tách ứng dụng Monolith sang các container chạy trên **AWS Fargate** (Serverless Container compute engine — không cần quản lý máy chủ EC2 bên dưới).
3. Tích hợp GitHub repository với **AWS CodePipeline** và **AWS CodeBuild** để tự động build Docker image, đẩy lên Amazon ECR và rolling-update lên cụm **Amazon EKS**.

### Kết quả
- Hoàn thành trọn vẹn 5/5 bài lab của học phần **Container Services**.
- Nắm vững sự khác biệt giữa việc chạy container trên EC2 Node Groups và chạy serverless trên AWS Fargate.

---

## Ngày 21/11/2026 (Thứ Bảy) & Ngày 22/11/2026 (Chủ Nhật)

**Thời gian:** Nghỉ cuối tuần  
**Địa điểm:** Nhà

- Nghỉ cuối tuần và chuẩn bị các kịch bản Terraform cho bài Workshop.

---

## Ngày 23/11/2026 (Thứ Hai)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. **Triển khai và biên soạn nội dung Workshop (Mục 5.7 – 5.8)** trong thư mục `content/5-Workshop/`:
   - [5.7 - Dashboard](../../5-Workshop/5.7-Dashboard/): Xây dựng **CloudWatch Dashboard** trực quan hóa theo thời gian thực các chỉ số CPU Usage, Memory Utilization, Disk Usage và Network Traffic do GHN Lakehouse (Apache Iceberg) thu thập.
   - [5.8 - IaC Terraform](../../5-Workshop/5.8-Terraform/): Viết bộ code **Terraform** (`main.tf`, `variables.tf`, `outputs.tf`) để tự động hóa 100% việc khởi tạo EC2, Security Group, IAM Role, S3 Bucket, SNS Topic và CloudWatch Alarms chỉ với `terraform apply`.

### Kết quả
- Thiết kế xong CloudWatch Dashboard dưới dạng JSON widget và hoàn thành bộ mã nguồn Terraform cho bài Workshop.

---

## Ngày 24/11/2026 (Thứ Ba)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. **Triển khai và biên soạn nội dung Workshop (Mục 5.9 – 5.11)** trong thư mục `content/5-Workshop/`:
   - [5.9 - Testing](../../5-Workshop/5.9-Testing/): Thực hiện kiểm thử tải giả lập (stress test CPU/Memory bằng công cụ `stress-ng`) để xác nhận CloudWatch Alarm chuyển sang trạng thái `IN ALARM` và gửi email cảnh báo qua SNS; tổng hợp các lỗi thường gặp (Troubleshooting).
   - [5.10 - Cost Estimation](../../5-Workshop/5.10-Cost/): Lập bảng ước tính chi phí chi tiết hàng tháng cho toàn bộ hệ thống (EC2, CloudWatch Metrics/Logs, S3, SNS) và các mẹo tối ưu chi phí.
   - [5.11 - Clean-up](../../5-Workshop/5.11-Cleanup/): Viết hướng dẫn dọn dẹp sạch tài nguyên qua AWS Console, AWS CLI và lệnh `terraform destroy` để tránh phát sinh chi phí ngoài ý muốn.

### Kết quả
- Hoàn thành bản thảo đầy đủ cả 11/11 mục của bài **Workshop: GHN Logistics Analytics Platform – Data Lakehouse & Apache Iceberg** để sẵn sàng mang lên văn phòng review vào ngày mai (25/11).

---

## Ngày 25/11/2026 (Thứ Tư) - Lên Văn Phòng AWS (Buổi 8)

**Thời gian:** 09:00 - 17:00  
**Địa điểm:** Văn phòng AWS - Bitexco Financial Tower, TP.HCM

### Công việc đã làm
1. **Học & Thực hành tại văn phòng (Buổi sáng):**
   - Bắt đầu học phần trọng tâm của chuyên ngành Data Engineering — **Data & Analytics (Modern Data Platform Engineering)**:
     - [Building Data lake on AWS](https://000035.awsfcaj.com/)
     - [Build Datalake with your data](https://000070.awsfcaj.com/)
     - [Data Analytics Services on AWS](https://000072.awsfcaj.com/)
2. **Chi tiết thực hành:**
   - Thực hành đưa tập dữ liệu riêng lên **Amazon S3 Data Lake**, phân chia các tầng dữ liệu (Raw / Processed / Curated) và chuẩn hóa định dạng lưu trữ cột (Apache Parquet).
   - Sử dụng **AWS Glue Studio / PySpark ETL Jobs** để làm sạch, biến đổi dữ liệu, cập nhật metadata vào **AWS Glue Data Catalog** và phân tích dữ liệu lớn bằng **Amazon Athena** và **Amazon EMR / Redshift**.
3. **Bàn luận & Review Project với Mentor tại văn phòng (Buổi chiều):**
   - Trình bày và demo toàn bộ 11 phần của bài **Workshop GHN Logistics Analytics Platform – Data Lakehouse & Apache Iceberg** cùng kiến trúc Data Pipeline của **Proposal** cho mentor xem.
   - Thảo luận cách kết nối dữ liệu metrics logs đã đẩy về S3 Data Lake (Mục 5.5 của Workshop) với **AWS Glue + Amazon Athena + Amazon QuickSight** để phân tích xu hướng hạ tầng dài hạn.
   - Nhận nhận xét từ mentor: cấu trúc 11 phần của Workshop rất đầy đủ, có cả Terraform IaC, Testing và Cost Estimation; cần rà soát kỹ lại song ngữ (VI/EN) và hoàn thiện thêm bài blog chia sẻ thứ 3.

### Kết quả
- Hoàn thành 3/4 bài lab cốt lõi của học phần **Data & Analytics**.
- Được mentor đánh giá tốt và thông qua nội dung kỹ thuật của bài Workshop & Proposal.

---

## Tổng Kết Tuần 8

### Kết quả đạt được
- Lên văn phòng AWS buổi thứ 8 (25/11/2026).
- Hoàn thành toàn bộ 5 bài lab của **Container Services** (`000046`, `000126`, `000152`, `000067`, `000062`) và 3 bài lab chính của **Data & Analytics** (`000035`, `000070`, `000072`).
- Hoàn thiện đủ 11/11 chương của bài **Workshop** và review thành công với mentor tại văn phòng.

### Kế hoạch Tuần 9
- Lên văn phòng AWS vào ngày **27/11**.
- Học bài lab cuối của *Data & Analytics*: **Amazon QuickSight** (`000073`) và học phần **AI/ML Service on AWS**: **Amazon SageMaker** (`000200`).
- Viết và đăng **Bài Blog 3** lên cộng đồng AWS để hoàn thành đủ 3/3 bài blog.

---

## References

- [Getting Started with Amazon Lightsail Containers](https://000046.awsfcaj.com/vi/)
- [Get started with Amazon EKS](https://000126.awsfcaj.com/vi/)
- [CI/CD with CodePipeline](https://000152.awsfcaj.com/vi/)
- [Monolith to Microservices with Docker and AWS Fargate](https://000067.awsfcaj.com/vi/)
- [CI/CD on EKS with CodePipeline and GitHub](https://000062.awsfcaj.com/vi/)
- [Building Data lake on AWS](https://000035.awsfcaj.com/)
- [Build Datalake with your data](https://000070.awsfcaj.com/)
- [Data Analytics Services on AWS](https://000072.awsfcaj.com/)
