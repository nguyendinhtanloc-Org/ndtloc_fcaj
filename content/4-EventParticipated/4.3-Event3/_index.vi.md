---
title: "FCJ Workforce Project Review & Data/Observability Sharing"
menuTitle: "FCJ Project & Data Review"
date: 2024-10-01
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# FCJ Workforce Project Review & Data/Observability Sharing

## Thông Tin Sự Kiện

| Thông tin | Chi tiết |
|-----------|----------|
| **Tên sự kiện** | FCJ Workforce Project Review & Data/Observability Technical Sharing |
| **Địa điểm** | Văn phòng AWS - Bitexco Financial Tower, số 02 Hải Triều, Quận 1, TP.HCM |
| **Thời gian** | Tháng 11 – Tháng 12/2026 (Các buổi tại văn phòng: 03/11, 10/11, 25/11, 27/11 & Tuần 10) |
| **Vai trò** | Thực tập sinh trình bày Project / PoC & Thảo luận kỹ thuật |

---

## Mục Đích Của Chuỗi Buổi Họp & Chia Sẻ Kỹ Thuật

- Đi sâu vào các chuyên đề nâng cao của chương trình: **Optimizing the System (Reliability, Performance, Cost Optimization)**, **Modernize the Application**, **Container Services**, **Data & Analytics** và **AI/ML (SageMaker)**.
- Thực hiện thử nghiệm PoC, demo trực tiếp và nhận đánh giá tổng duyệt từ mentor cho tài liệu **Proposal** và bài **Workshop 11 chương**.

---

## Nội Dung Nổi Bật

1. **Kiến trúc Data Lakehouse & Phân tích Chi phí Nâng cao:**
   - Thực hành xây dựng pipeline `Amazon S3 Data Lake -> AWS Glue Crawler & ETL -> Amazon Athena -> Amazon QuickSight` và kết nối dữ liệu huấn luyện với `Amazon SageMaker`.
2. **Thử nghiệm PoC & Demo Hệ thống Monitoring với Telegraf Agent:**
   - Demo luồng thu thập custom metrics (RAM, Disk I/O, Network, CPU) từ EC2 bằng Telegraf đẩy lên CloudWatch Metrics, lưu trữ logs dài hạn trên S3 Data Lake và cảnh báo qua SNS.
   - Áp dụng **Terraform** để tự động hóa 100% việc khởi tạo và thu hồi hạ tầng.
3. **Đánh giá theo tiêu chuẩn FCJ Workforce & AWS Well-Architected:**
   - Thảo luận cách tối ưu tần suất gửi metrics (`interval = 60s`), lọc chỉ số (`fieldpass`) và áp dụng S3 Lifecycle Policy để giảm thiểu chi phí vận hành.

---

## Những Gì Học Được

- Biết cách kết hợp tư duy của một **Data Engineer** (tổ chức phân vùng S3 Data Lake, nén Parquet, truy vấn Athena) với tư duy **DevOps/SRE** (Monitoring, Alerting, Terraform IaC).
- Nắm vững tiêu chuẩn hoàn thiện một dự án thực tế trong chương trình FCJ Workforce: có thiết kế kiến trúc rõ ràng, triển khai hoàn chỉnh, tài liệu hóa song ngữ, kiểm thử và chia sẻ qua blog cộng đồng.

---

## References

- [Building Data Lake on AWS](https://000035.awsfcaj.com/)
- [Get started with Amazon QuickSight](https://000073.awsfcaj.com/)
- [Get started with Amazon SageMaker](https://000200.awsfcaj.com/)
