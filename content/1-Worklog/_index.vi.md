---
title: "Nhật Ký Công Việc (Worklog)"
menuTitle: "Worklog (12 Tuần)"
date: 2024-10-01
weight: 2
chapter: false
pre: " <b> 1. </b> "
---

# Nhật Ký Công Việc (Worklog)

## Tổng Quan

Phần này ghi lại chi tiết các công việc, bài thực hành lab trên AWS, các buổi lên văn phòng học tập và thảo luận dự án cùng mentor trong suốt kỳ thực tập 3 tháng (**01/10/2026 - 23/12/2026**) tại chương trình **AWS First Cloud AI Journey (FCAJ)**.

- **Sự kiện trước kỳ thực tập:** Tham gia ngày sự kiện AWS (`24/09/2026`).
- **Lịch lên văn phòng AWS (Bitexco Financial Tower, TP.HCM):**
  - **Tháng 10/2026:** `06/10`, `16/10`, `21/10`, `23/10`, `30/10`
  - **Tháng 11/2026:** `03/11`, `10/11`, `25/11`, `27/11`
  - **Tháng 12/2026:** `Tuần 10` (Buổi học và tổng duyệt cuối tại văn phòng)

---

## Bảng Tổng Hợp Lộ Trình 12 Tuần

| Tuần | Thời gian | Ngày lên Văn phòng | Nội dung học tập (FCJ Curriculum) | Tiến độ Project / Workshop / Blog |
|------|-----------|--------------------|-----------------------------------|-----------------------------------|
| **[Tuần 1](./1.1-Week1/)** | 01/10 - 07/10/2026 | **06/10** (Buổi 1) | Định hướng FCJ Workforce, Tạo AWS Account (`000001`), AWS Budgets (`000007`), AWS Support (`000009`), Mở đầu IAM (`000002`) | Thảo luận định hướng đề tài Data Engineering với mentor |
| **[Tuần 2](./1.2-Week2/)** | 08/10 - 14/10/2026 | — | IAM & IAM Role (`000002`, `000048`), VPC (`000003`), EC2 (`000004`), Cloud9 (`000049`), AWS CLI (`000011`), Lightsail (`000045`) | Khảo sát bài toán GHN Logistics, Apache Iceberg Lakehouse (Member 3) & GHN Data Lakehouse (Apache Iceberg) |
| **[Tuần 3](./1.3-Week3/)** | 15/10 - 21/10/2026 | **16/10** (Buổi 2)<br>**21/10** (Buổi 3) | S3 Static Web (`000057`), RDS (`000005`), Auto Scaling (`000006`), CloudWatch (`000008`), Route 53 (`000010`), HA Web App (`000021`), VM Import/Export (`000014`) | Trình bày ý tưởng Proposal với mentor; chốt kiến trúc Workshop GHN Logistics Analytics Platform (Apache Iceberg Lakehouse) |
| **[Tuần 4](./1.4-Week4/)** | 22/10 - 28/10/2026 | **23/10** (Buổi 4) | AWS DMS & SCT (`000043`); **Optimizing - Operate:** Lambda & Slack (`000022`), CloudWatch & Grafana (`000029`), Tags & ABAC (`000027`, `000028`), SSM (`000031`, `000058`), CloudFormation (`000037`) | Soạn thảo bản nháp Proposal; Đăng **[Bài Blog 1](https://www.facebook.com/share/p/1CkAXpZ1RC/)** |
| **[Tuần 5](./1.5-Week5/)** | 29/10 - 04/11/2026 | **30/10** (Buổi 5)<br>**03/11** (Buổi 6) | **Optimizing - Security:** SSO (`000012`), Permission Boundary (`000030`), Role Condition (`000044`), Security Hub (`000018`), WAF (`000026`), KMS (`000033`); **Reliability:** Backup (`000013`), VPC Peering (`000019`), Transit Gateway (`000020`) | Review bảo mật IAM/KMS với mentor; Chốt tài liệu Proposal & đề cương 11 chương Workshop |
| **[Tuần 6](./1.6-Week6/)** | 05/11 - 11/11/2026 | **10/11** (Buổi 7) | **Optimizing - Performance:** Docker (`000015`), ECS (`000016`), CodePipeline (`000017`, `000023`), Storage Gateway (`000024`), FSx (`000025`), Data Lake (`000035`), DynamoDB (`000039`); **Costs:** Savings Plans/RI (`000042`), Right-sizing (`000032`), Cost Viz (`000034`), Glue & Athena Cost (`000040`) | Chạy thử nghiệm Lakehouse Local (Trino + MinIO + Iceberg REST) & SQL MERGE INTO; Đăng **[Bài Blog 2](https://www.facebook.com/share/p/1MEdvLQcVQ/)** |
| **[Tuần 7](./1.7-Week7/)** | 12/11 - 18/11/2026 | — | **Modernize the Application:** Monolith to Microservices (`000050`–`000056`), Step Functions (`000047`), Serverless Series (`000078`–`000086`) | Triển khai & viết tài liệu **Workshop Phần 1 (Mục 5.1 – 5.6)** |
| **[Tuần 8](./1.8-Week8/)** | 19/11 - 25/11/2026 | **25/11** (Buổi 8) | **Container Services:** Lightsail Containers (`000046`), EKS (`000126`), CodePipeline (`000152`), Fargate (`000067`), EKS CI/CD (`000062`); **Data & Analytics:** Data Lake (`000035`, `000070`), Analytics Services (`000072`) | Hoàn thiện **Workshop Phần 2 (Mục 5.7 – 5.11)** (BI Masking, AWS CDK, Chaos Testing, Cost, Cleanup) & Demo với mentor |
| **[Tuần 9](./1.9-Week9/)** | 26/11 - 02/12/2026 | **27/11** (Buổi 9) | **Data & Analytics:** Amazon QuickSight (`000073`); **AI/ML Service:** Amazon SageMaker (`000200`) | Đăng **[Bài Blog 3](https://www.facebook.com/share/p/1K4y4j7XvK/)**; Review tiến độ báo cáo thực tập tại văn phòng |
| **[Tuần 10](./1.10-Week10/)** | 03/12 - 09/12/2026 | **Buổi 10** (Trong tuần 10) | Tổng ôn lộ trình **FCJ Workforce Program** (Basic, Data & Analytics, DevOps, Security, Serverless, AI/ML) | Báo cáo tổng duyệt Project & Workshop với mentor; Kiểm thử End-to-End (E2E) |
| **[Tuần 11](./1.11-Week11/)** | 10/12 - 16/12/2026 | — | Đánh giá kiến trúc theo 5 trụ cột **AWS Well-Architected Framework** | Đồng bộ 100% nội dung song ngữ (VI & EN); Chuẩn bị kịch bản thuyết trình |
| **[Tuần 12](./1.12-Week12/)** | 17/12 - 23/12/2026 | — | Kiểm tra bảo mật & dọn dẹp tài nguyên tài khoản AWS cuối kỳ | Hoàn thiện Self-evaluation, Feedback, kiểm tra build Hugo & nộp báo cáo |

---

## Danh Sách Chi Tiết Từng Tuần

- **Tuần 1:** [01/10/2026 - 07/10/2026 - Làm Quen, Thiết Lập Tài Khoản & Quản Lý Chi Phí AWS](./1.1-Week1/)
- **Tuần 2:** [08/10/2026 - 14/10/2026 - Nền Tảng AWS: IAM, VPC, EC2 & Khảo Sát Đề Tài Project](./1.2-Week2/)
- **Tuần 3:** [15/10/2026 - 21/10/2026 - Storage, Database, High Availability & Thảo Luận Kiến Trúc Project](./1.3-Week3/)
- **Tuần 4:** [22/10/2026 - 28/10/2026 - Database Migration, Cloud Operations (Operate), Proposal & Blog 1](./1.4-Week4/)
- **Tuần 5:** [29/10/2026 - 04/11/2026 - Security, Reliability & Chốt Đề Cương Proposal / Workshop](./1.5-Week5/)
- **Tuần 6:** [05/11/2026 - 11/11/2026 - Performance, Cost Optimization, Khởi Tạo Lakehouse Local & Blog 2](./1.6-Week6/)
- **Tuần 7:** [12/11/2026 - 18/11/2026 - Modernize the Application (Microservices & Serverless) & Xây Dựng Workshop (Phần 1)](./1.7-Week7/)
- **Tuần 8:** [19/11/2026 - 25/11/2026 - Container Services, Data & Analytics & Hoàn Thiện Workshop (Phần 2)](./1.8-Week8/)
- **Tuần 9:** [26/11/2026 - 02/12/2026 - Amazon QuickSight, AI/ML (SageMaker), Blog 3 & Review Báo Cáo](./1.9-Week9/)
- **Tuần 10:** [03/12/2026 - 09/12/2026 - Buổi Học Văn Phòng Cuối, Tổng Ôn FCJ Workforce & Kiểm Thử End-to-End Project](./1.10-Week10/)
- **Tuần 11:** [10/12/2026 - 16/12/2026 - Đánh Giá Well-Architected, Đồng Bộ Song Ngữ & Chuẩn Bị Thuyết Trình](./1.11-Week11/)
- **Tuần 12:** [17/12/2026 - 23/12/2026 - Hoàn Thiện Tự Đánh Giá, Phản Hồi & Tổng Kết Kỳ Thực Tập FCAJ](./1.12-Week12/)

---

## References

- [The First Cloud Journey (AWS Study Group)](https://cloudjourney.awsstudygroup.com/)
- [AWS Documentation](https://docs.aws.amazon.com/)
- [Hugo Documentation](https://gohugo.io/documentation/)
