---
title: "Week 10 - Buổi Học Văn Phòng Cuối, Tổng Ôn FCJ Workforce & Kiểm Thử End-to-End Project"
menuTitle: "Tuần 10 (03/12 - 09/12)"
date: 2024-10-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

# Week 10 - Buổi Học Văn Phòng Cuối, Tổng Ôn FCJ Workforce & Kiểm Thử End-to-End Project

## Thời Gian

03/12/2026 - 09/12/2026

---

## Mục Tiêu Tuần 10

- Tham gia **buổi lên văn phòng AWS thứ 10** (dự kiến đăng ký lịch trong tuần 10) để tổng ôn toàn bộ lộ trình **FCJ Workforce Program** và báo cáo tổng duyệt Project Proposal & Workshop với mentor.
- Thực hiện kiểm thử End-to-End (E2E) toàn bộ bài **Workshop GHN Logistics Analytics Platform – Data Lakehouse & Apache Iceberg** trên tài khoản AWS sạch để kiểm chứng tính chính xác của từng bước hướng dẫn.
- Chỉnh sửa và bổ sung các chi tiết kỹ thuật theo góp ý tổng duyệt của mentor.

---

## Ngày 03/12/2026 (Thứ Năm)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Hệ thống hóa lại toàn bộ kiến thức đã học qua 7 chuyên đề lớn của chương trình **First Cloud Journey (FCJ Workforce)**:
   - **Basic Track - AWS Foundation:** Quản lý tài khoản, AWS Budgets, IAM, VPC, EC2, S3, RDS, CloudWatch, Route 53, AWS CLI, Auto Scaling.
   - **Migrate to AWS:** VM Import/Export, AWS DMS & SCT.
   - **Optimizing the System:** 5 trụ cột Well-Architected (Operate, Security, Reliability, Performance, Cost Optimization).
   - **Modernize the Application:** Microservices, Step Functions, chuỗi Serverless (Lambda, API Gateway, SAM, Cognito, SQS/SNS, CodePipeline, X-Ray, AppSync).
   - **Container Services:** Lightsail Containers, ECS, EKS, Fargate.
   - **Data & Analytics Track:** S3 Data Lake, AWS Glue, Amazon Athena, Amazon QuickSight.
   - **AI/ML Track:** Amazon SageMaker.
2. Chuẩn bị tài liệu tổng kết Project để mang lên văn phòng báo cáo với mentor.

### Kết quả
- Tổng hợp được bức tranh toàn cảnh về hệ sinh thái dịch vụ AWS và cách kết nối chúng trong bài toán Data Engineering thực tế.

---

## Ngày 04/12/2026 (Thứ Sáu) - Lên Văn Phòng AWS (Buổi 10 - Dự kiến đăng ký trong tuần)

**Thời gian:** 09:00 - 17:00 *(Lưu ý: Ngày cụ thể trong tuần 10 sẽ chốt theo lịch đăng ký văn phòng)*  
**Địa điểm:** Văn phòng AWS - Bitexco Financial Tower, TP.HCM

### Công việc đã làm
1. **Tổng kết lộ trình học tập FCJ Workforce tại văn phòng (Buổi sáng):**
   - Cùng mentor và các bạn thực tập sinh nhìn lại các yêu cầu năng lực của chương trình **FCJ Workforce** (từ mức Junior/Middle: Serverless, CI/CD, Monitoring với custom metrics & alerts, 100% IaC với khả năng rollback, bảo mật theo CIS Benchmark).
   - Trao đổi về lộ trình phát triển nghề nghiệp sau kỳ thực tập: hoàn thiện portfolio dự án, định hướng thi chứng chỉ AWS (SAA-C03 / DEA-C01) và cơ hội tham gia cộng đồng **AWS Study Group / AWS Community Builder**.
2. **Bàn luận & Tổng duyệt Project / Workshop với Mentor (Buổi chiều):**
   - Trình bày bản hoàn chỉnh của **Proposal** và **Workshop: GHN Logistics Analytics Platform – Data Lakehouse & Apache Iceberg** (đã đáp ứng đầy đủ các tiêu chí của Junior/Middle Project: Monitoring system với custom metrics & alerts, S3 Data Lake, và 100% Infrastructure as Code bằng AWS CDK (Python)).
   - Nhận góp ý chi tiết từ mentor cho bước hoàn thiện cuối cùng trước khi đóng gói báo cáo thực tập.

### Kết quả
- Hoàn thành buổi học thứ 10 tại văn phòng AWS.
- Nhận được đánh giá tổng duyệt từ mentor cho toàn bộ phần Project Proposal và Workshop.

---

## Ngày 05/12/2026 (Thứ Bảy) & Ngày 06/12/2026 (Chủ Nhật)

**Thời gian:** Nghỉ cuối tuần  
**Địa điểm:** Nhà

- Nghỉ cuối tuần.

---

## Ngày 07/12/2026 (Thứ Hai)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Thực hiện **Kiểm thử End-to-End (Phần 1 - Triển khai hạ tầng & GHN Lakehouse (Apache Iceberg))**:
   - Chạy kiểm chứng toàn bộ luồng Local Docker (`init_local_env.py` → `init_lakehouse_local.py` → `smoke_local_pipeline.py` → `project_bronze_to_staging.py` → `run_lakehouse_local.py --gold`) và tổng hợp template AWS CDK (`cdk synth`) chuẩn bị deploy AWS Staging.
   - Kiểm tra toàn vẹn luồng dữ liệu trên môi trường Local Docker (`validate_lakehouse.py`, `run_chaos_suite.py`, `reconcile_pipeline.py`) và chạy `cdk synth --app "python cdk/app.py"` chuẩn bị triển khai lên AWS Staging.
   - Xác nhận custom metrics xuất hiện đầy đủ trên CloudWatch Metrics và raw logs được đẩy định kỳ vào đúng phân vùng trên S3 Data Lake.

### Kết quả
- Quy trình khởi tạo hạ tầng bằng AWS CDK (Python) và thu thập dữ liệu qua GHN Lakehouse (Apache Iceberg) hoạt động mượt mà, không phát sinh lỗi cấu hình.

---

## Ngày 08/12/2026 (Thứ Ba)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Thực hiện **Kiểm thử End-to-End (Phần 2 - Alerting, Dashboard & Clean-up)**:
   - Chạy `verify_bi_kpis.py` và `scan_pii.py` để xác nhận đủ 7 KPI BI và 0 rò rỉ PII trên các bảng Gold / `orders_masked` (Mục `5.7-Masking-BI`).
   - Chạy bài test giả lập tải cao (Mục `5.9-Testing`) để kiểm chứng thời gian phản hồi của CloudWatch Alarm và email cảnh báo từ Amazon SNS.
   - Thực hiện quy trình dọn dẹp tài nguyên bằng `docker compose down -v` và quy trình `cdk destroy --all` (Mục `5.11-Cleanup`) và kiểm tra lại trên AWS Billing Console để đảm bảo không còn tài nguyên ngầm nào chạy sót.

### Kết quả
- Toàn bộ 11 bước trong bài Workshop đều đã được kiểm chứng thực tế từ lúc khởi tạo đến lúc xóa sạch tài nguyên.

---

## Ngày 09/12/2026 (Thứ Tư)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Cập nhật các ghi chú troubleshooting nhỏ rút ra từ đợt kiểm thử End-to-End vào mục `5.9-Testing` của bài Workshop.
2. Kiểm tra lại định dạng Markdown và bảng biểu trong các tuần Worklog từ Tuần 1 đến Tuần 10.

### Kết quả
- Hoàn thành trọn vẹn kế hoạch Tuần 10.

---

## Tổng Kết Tuần 10

### Kết quả đạt được
- Hoàn thành buổi học thứ 10 tại văn phòng AWS và tổng kết lộ trình **FCJ Workforce Program**.
- Kiểm thử End-to-End thành công toàn bộ hệ thống **Workshop GHN Logistics Analytics Platform – Data Lakehouse & Apache Iceberg**.

### Kế hoạch Tuần 11
- Đánh giá lại kiến trúc Project & Workshop theo bộ tiêu chuẩn **AWS Well-Architected Framework**.
- Rà soát đồng bộ song ngữ (Tiếng Việt & Tiếng Anh) cho toàn bộ trang báo cáo và chuẩn bị tài liệu tổng kết cuối kỳ.

---

## References

- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [GHN Logistics Analytics Platform (aws-workshop)](https://github.com/nguyendinhtanloc-Org/aws-workshop/)
- [Apache Iceberg Documentation](https://iceberg.apache.org/docs/latest/)
- [AWS CDK Python Documentation](https://docs.aws.amazon.com/cdk/api/v2/python/)
