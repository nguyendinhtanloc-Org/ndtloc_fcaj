---
title: "Week 11 - Đánh Giá Well-Architected, Đồng Bộ Song Ngữ & Chuẩn Bị Thuyết Trình"
menuTitle: "Tuần 11 (10/12 - 16/12)"
date: 2024-10-01
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

# Week 11 - Đánh Giá Well-Architected, Đồng Bộ Song Ngữ & Chuẩn Bị Thuyết Trình

## Thời Gian

10/12/2026 - 16/12/2026

---

## Mục Tiêu Tuần 11

- Rà soát kiến trúc của **Proposal** và **Workshop** theo 5 trụ cột của **AWS Well-Architected Framework** đã học trong chương trình.
- Kiểm tra và đồng bộ hóa 100% nội dung song ngữ Tiếng Việt (`_index.vi.md`) và Tiếng Anh (`_index.md`) trên toàn bộ repository Hugo.
- Chuẩn bị tài liệu tóm tắt (Slide / Demo checklist) phục vụ báo cáo tổng kết kỳ thực tập.

---

## Ngày 10/12/2026 (Thứ Năm)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Đối chiếu thiết kế của bài **Workshop GHN Logistics Analytics Platform – Data Lakehouse & Apache Iceberg** với 3 trụ cột đầu của **AWS Well-Architected Framework**:
   - **Operational Excellence:** Tự động hóa 100% hạ tầng bằng **AWS CDK Python** (`AnalyticsStack` + Step Functions), chuẩn hóa Runbook vận hành (`docs/runbook.md`) và kiểm thử tự động 69 Unit Tests + 6 Chaos Tests.
   - **Security:** Sử dụng IAM Role gắn vào EC2 Instance Profile thay vì hard-code Access Key, giới hạn quyền theo nguyên tắc Least Privilege, mã hóa S3 Data Lake và khóa chặt Security Group.
   - **Reliability:** Lưu trữ bền vững dữ liệu metrics dài hạn trên Amazon S3 (độ bền `99.999999999%`) kết hợp cảnh báo tự động theo thời gian thực qua CloudWatch Alarms & Amazon SNS.

### Kết quả
- Bổ sung các ghi chú Best Practices về vận hành, bảo mật và độ tin cậy vào phần tổng quan và kiến trúc của Workshop.

---

## Ngày 11/12/2026 (Thứ Sáu)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Đối chiếu thiết kế của **Proposal** và **Workshop** với 2 trụ cột còn lại của **AWS Well-Architected Framework**:
   - **Performance Efficiency:** Lựa chọn Apache Iceberg & Athena v3 Lakehouse viết bằng Go có mức tiêu thụ CPU/RAM cực thấp trên EC2, sử dụng định dạng lưu trữ cột Parquet và phân vùng (partitioning) theo `year/month/day` trên S3 để tăng tốc truy vấn Athena.
   - **Cost Optimization:** Áp dụng **ADR 005** (Athena v3 Serverless Iceberg `< $2/tháng` thay Glue PySpark), giới hạn `bytes_scanned_cutoff = 10 GB`, bỏ NAT Gateway và áp dụng S3 Lifecycle chuyển `S3 Raw` sang Glacier sau 30 ngày.

### Kết quả
- Hoàn thiện phần phân tích tối ưu hiệu năng và chi phí trong cả Proposal và Mục `5.10-Cost` của bài Workshop.

---

## Ngày 12/12/2026 (Thứ Bảy) & Ngày 13/12/2026 (Chủ Nhật)

**Thời gian:** Nghỉ cuối tuần  
**Địa điểm:** Nhà

- Nghỉ cuối tuần.

---

## Ngày 14/12/2026 (Thứ Hai)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Rà soát đồng bộ song ngữ (VI ↔ EN) cho các mục:
   - Trang chủ (`content/_index.vi.md` & `content/_index.md`)
   - Nhật ký công việc 12 tuần (`content/1-Worklog/`)
   - Đề xuất dự án (`content/2-Proposal/`)
2. Kiểm tra toàn bộ liên kết nội bộ (internal links) và liên kết tài liệu tham khảo (external references) để đảm bảo không có link lỗi (broken links).

### Kết quả
- Các trang thuộc phần 1 và phần 2 hiển thị đồng nhất khi chuyển đổi ngôn ngữ giữa Tiếng Việt và Tiếng Anh trên giao diện Hugo.

---

## Ngày 15/12/2026 (Thứ Ba)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Rà soát đồng bộ song ngữ (VI ↔ EN) cho các mục tiếp theo:
   - Các bài Blog đã đăng (`content/3-BlogsPosted/`)
   - Sự kiện đã tham gia (`content/4-EventParticipated/`)
   - Toàn bộ 11 chương của bài Workshop (`content/5-Workshop/`)
2. Kiểm tra hiển thị hình ảnh minh họa trong `static/images/` trên trình duyệt ở chế độ local server (`hugo server -D`).

### Kết quả
- Hoàn tất đồng bộ song ngữ cho các mục 3, 4 và 5 của báo cáo.

---

## Ngày 16/12/2026 (Thứ Tư)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Soạn thảo đề cương thuyết trình tổng kết thực tập và kịch bản demo nhanh hệ thống Data Lakehouse & Analytics (giải thích lý do chọn đề tài, kiến trúc, demo Local Docker Lakehouse (Trino 435 + Iceberg), `MERGE INTO`, Chaos Tests & AWS CDK `AnalyticsStack`, phân tích chi phí và bài học kinh nghiệm).

### Kết quả
- Hoàn thành kịch bản trình bày dự án cuối kỳ, sẵn sàng cho tuần tổng kết và bàn giao.

---

## Tổng Kết Tuần 11

### Kết quả đạt được
- Hoàn thành đánh giá và chuẩn hóa Project Proposal & Workshop theo 5 trụ cột của **AWS Well-Architected Framework**.
- Đồng bộ xong nội dung song ngữ Tiếng Việt và Tiếng Anh cho các phần chính của trang báo cáo Hugo.
- Chuẩn bị xong kịch bản thuyết trình và demo dự án.

### Kế hoạch Tuần 12
- Hoàn thiện phần **6. Self-evaluation (Tự đánh giá)** và **7. Feedback (Phản hồi & Chia sẻ)**.
- Kiểm tra build production của Hugo, đẩy toàn bộ mã nguồn hoàn chỉnh lên GitHub và hoàn tất kỳ thực tập 3 tháng.

---

## References

- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [Hugo Multilingual Mode Documentation](https://gohugo.io/content-management/multilingual/)
