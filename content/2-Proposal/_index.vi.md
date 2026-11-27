---
title: "Proposal - Đề Xuất Dự Án"
menuTitle: "Proposal (Đề Xuất)"
date: 2024-10-01
weight: 3
chapter: false
pre: " <b> 2. </b> "
---

# Proposal - Đề Xuất Dự Án Thực Tập & Workshop

## 1. Tổng Quan Đề Tài

Trong kỳ thực tập **AWS First Cloud AI Journey (FCAJ)** chuyên ngành **Data Engineering**, nhóm và cá nhân đã nghiên cứu, khảo sát và xây dựng các đề xuất giải pháp kiến trúc dữ liệu & giám sát hạ tầng trên nền tảng AWS:

1. **Đề tài Workshop thực hành chính:** [Hệ thống Monitoring & Observability với Telegraf trên AWS](../5-Workshop/) — Xây dựng pipeline thu thập metrics hệ thống chi tiết từ máy chủ EC2 bằng Telegraf Agent, đẩy dữ liệu thời gian thực lên **Amazon CloudWatch**, lưu trữ dài hạn tại **Amazon S3 Data Lake**, cảnh báo tự động qua **Amazon SNS** và triển khai 100% bằng **Terraform (Infrastructure as Code)**.
2. **Tài liệu Proposal kiến trúc Data Platform chuyên sâu:**
   - **Đề xuất 1:** **GHN Logistics Analytics Platform** — Hệ thống thu thập, xử lý và phân tích dữ liệu vận chuyển từ GHN API theo kiến trúc Medallion Data Lakehouse (Bronze / Silver / Gold) kết hợp Machine Learning dự báo hiệu suất giao hàng.
   - **Đề xuất 2:** **Real-time Social Media Brand Intelligence Platform** — Nền tảng thu thập và phân tích cảm xúc (Sentiment Analysis) dữ liệu mạng xã hội theo thời gian thực trên AWS.

---

## 2. Mục Tiêu Dự Án

### Mục tiêu kỹ thuật (Technical Objectives)
- **Tự động hóa thu thập dữ liệu (Data & Metrics Ingestion):** Thu thập tự động metrics hệ thống (CPU, RAM, Disk I/O, Network) và dữ liệu nghiệp vụ theo thời gian thực với độ trễ thấp (< 60 giây).
- **Lưu trữ phân tầng tối ưu (Medallion Data Lake):** Tổ chức dữ liệu trên **Amazon S3** theo phân vùng thời gian (`year/month/day`), định dạng nén cột **Apache Parquet** và áp dụng **S3 Lifecycle Policy** để tối ưu chi phí lưu trữ dài hạn.
- **Giám sát & Cảnh báo chủ động (Proactive Monitoring & Alerting):** Trực quan hóa dữ liệu trên **CloudWatch Dashboard / Amazon QuickSight** và tự động gửi cảnh báo qua **Amazon SNS** ngay khi vượt ngưỡng.
- **Infrastructure as Code (IaC):** Tự động hóa 100% việc khởi tạo và hủy hạ tầng bằng **Terraform** nhằm đảm bảo tính nhất quán và khả năng tái lập.

### Mục tiêu kinh doanh & vận hành (Business Objectives)
- Giảm thời gian phát hiện sự cố hạ tầng và bất thường dữ liệu (MTTD) từ hàng giờ xuống dưới **1–2 phút**.
- Kiểm soát chặt chẽ chi phí vận hành đám mây nhờ kiến trúc Serverless / Managed Services và cơ chế cảnh báo ngân sách (**AWS Budgets**).

---

## 3. Phạm Vi Dự Án (Scope)

| Hạng mục | Trong phạm vi (In-Scope) | Ngoài phạm vi (Out-of-Scope) |
|----------|--------------------------|------------------------------|
| **Hạ tầng & Mạng** | Amazon VPC, Public/Private Subnets, Security Groups, IAM Roles (Least Privilege) | Kết nối phần cứng Direct Connect vật lý tại Data Center |
| **Thu thập & Giám sát** | EC2, Telegraf Agent, CloudWatch Custom Metrics, CloudWatch Logs, CloudWatch Alarms, Amazon SNS | Các công cụ APM thương mại trả phí bên thứ ba (Datadog, New Relic) |
| **Lưu trữ & Phân tích** | Amazon S3 Data Lake (Bronze/Silver/Gold), S3 Lifecycle, AWS Glue Data Catalog, Amazon Athena, QuickSight | Hệ thống Data Warehouse on-premises truyền thống |
| **Tự động hóa (IaC)** | Terraform scripts (`main.tf`, `variables.tf`, `outputs.tf`) tự động dựng và dọn dẹp tài nguyên | Đa đám mây (Multi-cloud GCP/Azure) |

---

## 4. Kiến Trúc Hệ Thống

### 4.1 Kiến trúc Tổng thể Data & Analytics Platform
![Platform Architecture](/images/2-Proposal/platform_architecture.jpeg)

![Edge & Ingestion Architecture](/images/2-Proposal/edge_architecture.jpeg)

### 4.2 Kiến trúc Workshop Monitoring & Observability với Telegraf trên AWS
```
┌─────────────────────────────────────────────────────────────────┐
│                        AWS Cloud (ap-southeast-1)               │
│                                                                 │
│  ┌─────────────┐      ┌──────────────┐      ┌─────────────┐    │
│  │   EC2       │      │  CloudWatch  │      │     SNS     │    │
│  │  (Telegraf) │─────►│   Metrics    │─────►│   Alerts    │    │
│  └──────┬──────┘      └──────┬───────┘      └──────┬──────┘    │
│         │                    │                     │            │
│         │             ┌──────┴───────┐             │            │
│         ▼             ▼              ▼             ▼            │
│  ┌─────────────┐  ┌──────────┐  ┌──────────┐ ┌───────────┐     │
│  │  Amazon S3  │◄─│CloudWatch│  │CloudWatch│ │   Email   │     │
│  │ (Data Lake) │  │   Logs   │  │Dashboard │ │   Alert   │     │
│  └─────────────┘  └──────────┘  └──────────┘ └───────────┘     │
└─────────────────────────────────────────────────────────────────┘
```

---

## 5. Lộ Trình Thực Hiện (Timeline 12 Tuần)

| Giai đoạn | Thời gian | Nội dung thực hiện | Trạng thái |
|-----------|-----------|--------------------|------------|
| **Giai đoạn 1: Nền tảng & Khảo sát** | Tuần 1 – Tuần 3 | Học nền tảng AWS (Budgets, IAM, VPC, EC2, S3, RDS, CloudWatch); khảo sát bài toán và thảo luận ý tưởng với mentor tại văn phòng | ✅ Hoàn thành |
| **Giai đoạn 2: Thiết kế & Chốt Proposal** | Tuần 4 – Tuần 5 | Học Migration, Operate, Security, Reliability; hoàn thiện sơ đồ kiến trúc, ước tính chi phí và chốt đề cương 11 phần của Workshop | ✅ Hoàn thành |
| **Giai đoạn 3: Thử nghiệm PoC & Xây dựng Workshop** | Tuần 6 – Tuần 8 | Học Performance, Cost Optimization, Modernize App, Containers, Data & Analytics; dựng PoC Telegraf, viết code Terraform và hoàn thành 11 chương Workshop | ✅ Hoàn thành |
| **Giai đoạn 4: Kiểm thử E2E & Tổng kết** | Tuần 9 – Tuần 12 | Học QuickSight & SageMaker; kiểm thử End-to-End, đánh giá Well-Architected, đồng bộ song ngữ và hoàn tất báo cáo thực tập | ✅ Hoàn thành |

---

## 6. Ước Tính Chi Phí (Cost Estimation)

Chi phí ước tính hàng tháng tại region **ap-southeast-1 (Singapore)** cho môi trường thực hành / PoC:

| Dịch vụ AWS | Cấu hình sử dụng | Chi phí ước tính / tháng (USD) | Ghi chú |
|-------------|------------------|--------------------------------|---------|
| **Amazon EC2** | 1 x `t2.micro` / `t3.micro` (Linux) | $0.00 – $8.50 | Miễn phí 750 giờ/tháng trong AWS Free Tier |
| **Amazon CloudWatch Metrics** | ~10 Custom Metrics từ Telegraf (`interval = 60s`) | ~$3.00 | $0.30 / custom metric / tháng |
| **Amazon CloudWatch Logs & Dashboards** | < 5 GB logs ingested, 1 Dashboard (≤ 50 metrics) | $0.00 – $1.50 | Nằm trong hạn mức Free Tier (5 GB logs + 3 Dashboards) |
| **Amazon S3 (Data Lake)** | < 5 GB lưu trữ metrics & logs + Lifecycle sang Glacier | ~$0.12 | $0.023 / GB (S3 Standard) |
| **Amazon SNS** | Email notifications (< 1,000 emails/tháng) | $0.00 | Miễn phí 1,000 email notifications đầu tiên |
| **AWS Glue & Amazon Athena** | Truy vấn phân tích dữ liệu trên S3 Data Lake | ~$1.00 – $2.50 | $5.00 / TB dữ liệu quét (tối ưu nhờ nén Parquet) |
| **Tổng cộng** | | **~$4.12 – $15.62 / tháng** | Tối ưu trong ngân sách sinh viên thực tập |

---

## 7. Rủi Ro & Giải Pháp Giảm Thiểu (Risks & Mitigation)

| Rủi ro | Mức độ | Nguyên nhân | Giải pháp giảm thiểu |
|--------|--------|-------------|----------------------|
| **Phát sinh chi phí CloudWatch Custom Metrics cao** | Trung bình | Cấu hình Telegraf gửi quá nhiều metrics không cần thiết hoặc chu kỳ gửi quá dày (`10s`) | Đặt `interval = "60s"`, dùng `fieldpass` chỉ giữ lại metrics quan trọng và cài đặt **AWS Budgets** cảnh báo ở ngưỡng 50%, 80%, 100% |
| **Lỗi phân quyền khi đẩy dữ liệu lên CloudWatch / S3** | Trung bình | EC2 thiếu quyền hoặc cấu hình sai Access Key | Sử dụng **IAM Role & Instance Profile** gắn trực tiếp vào EC2 theo nguyên tắc Least Privilege, không hard-code Access Key |
| **Quên tắt tài nguyên sau khi thực hành lab** | Cao | Khởi tạo thủ công nhiều dịch vụ trên Console rồi bỏ sót | Quản lý hạ tầng bằng **Terraform** (`terraform destroy`) và kiểm tra định kỳ bằng AWS Cost Explorer / Tag Editor |

---

## References

- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
- [Telegraf Documentation](https://docs.influxdata.com/telegraf/)
- [Amazon CloudWatch Pricing](https://aws.amazon.com/cloudwatch/pricing/)
- [AWS Pricing Calculator](https://calculator.aws/)
