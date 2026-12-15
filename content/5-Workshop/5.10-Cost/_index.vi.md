---
title: "Ước Tính Chi Phí Hệ Thống (~$40/tháng)"
menuTitle: "Chi Phí (~$40/tháng)"
date: 2024-10-01
weight: 10
chapter: false
pre: " <b> 5.10. </b> "
---

# Ước Tính Chi Phí Hệ Thống (`ap-southeast-1`)

## 1. Bảng Chi Phí Dự Kiến Hàng Tháng (Tải 30.000 Đơn/Ngày)

| Dịch vụ AWS | Quy cách & Tải dự kiến | Chi phí / tháng (USD) |
|-------------|------------------------|-----------------------|
| **API Gateway + Lambda** | Webhook Receiver (~100k req/tháng) + Processor + Reconciler | ~$1.20 |
| **SQS FIFO + DLQ** | Hàng đợi đảm bảo thứ tự theo `order_code` | ~$0.40 |
| **Amazon S3** | 10 GB Raw (chuyển Glacier sau 30 ngày) + 20 GB Silver/Gold Iceberg | ~$1.20 |
| **Amazon DynamoDB** | On-demand (~1 triệu write + 2 triệu read/tháng) | ~$2.50 |
| **Amazon Athena v3 Serverless (Lakehouse)** | `MERGE INTO` 24 lần/ngày (~50 MB scan/lần) + truy vấn BI | **~$1.50** |
| **Amazon QuickSight** | 1 Author + Reader sessions | ~$29.00 |
| **KMS, CloudWatch, Secrets Manager** | Key rotation, log retention 14 ngày, AWS Budgets alert | ~$4.50 |
| **Tổng cộng** | **Toàn bộ nền tảng End-to-End có Dashboard BI** | **~$40.30 / tháng** |

---

## 2. Năm Kỹ Thuật Tối Ưu Chi Phí Đã Áp Dụng

1. **Athena v3 Serverless thay Glue PySpark (ADR 005):** Giảm chi phí compute tầng Lakehouse từ `$30–$60/tháng` xuống **~$1.50/tháng** (tiết kiệm > 90%).
2. **Rolling Partition Pruning (`14 ngày`) & Workgroup Cutoff (`10 GB`):** Đảm bảo mỗi lần `MERGE INTO` chỉ quét dữ liệu trong cửa sổ 14 ngày (~50 MB) và chặn truy vấn quét nhầm toàn bộ bảng.
3. **Không dùng NAT Gateway hay Firehose:** Thiết kế Serverless hoàn toàn, triển khai không tốn phí cố định theo giờ của NAT Gateway (`~$32/tháng`).
4. **S3 Lifecycle Policy:** Chuyển `S3 Raw` sang Glacier sau 30 ngày và tự động xóa sau 365 ngày; cắt buffer `bronze_staging` sau 7 ngày.
5. **AWS Budgets Alert ở ngưỡng 80%:** Bảo vệ hoàn toàn hạn mức `$200` credit cho 3 tháng thực tập.

---

## 3. Bảng Dự Toán Từ AWS Pricing Calculator

- **Đường dẫn chia sẻ AWS Pricing Calculator:** `[TODO: Dán link Share từ https://calculator.aws/ vào đây]`

<!-- ![Bảng dự toán chi phí AWS Pricing Calculator](/images/5-Workshop/aws-pricing-calculator.png) -->
*TODO: Thêm ảnh chụp `static/images/5-Workshop/aws-pricing-calculator.png` từ công cụ [AWS Pricing Calculator](https://calculator.aws/).*
