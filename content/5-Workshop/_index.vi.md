---
title: "Workshop - GHN Logistics Analytics Platform (Data Lakehouse)"
menuTitle: "Workshop (GHN Lakehouse)"
date: 2024-10-01
weight: 6
chapter: false
pre: " <b> 5. </b> "
---

# Workshop: GHN Logistics Analytics Platform – Data Lakehouse & Apache Iceberg

- **Mã nguồn Workshop:** [https://github.com/nguyendinhtanloc-Org/aws-workshop/](https://github.com/nguyendinhtanloc-Org/aws-workshop/)
- **Vai trò trực tiếp thực hiện:** **Member 3 – Data Lakehouse & Athena Iceberg Engineer** *(Nguyễn Đình Tấn Lộc)*
- **Trạng thái triển khai:** Đã kiểm thử hoàn chỉnh trên môi trường **Local Docker (LocalStack + MinIO + Iceberg REST + Trino 435)** với **69/69 Unit Tests** & **6/6 Chaos Tests**; hạ tầng **AWS CDK (Python)** đã vượt qua `cdk synth` và đang trong quá trình triển khai lên AWS Staging.

---

## Tổng Quan Kiến Trúc 5 Modules

Hệ thống thu thập, xử lý thời gian thực và phân tích dữ liệu vận đơn **Giao Hàng Nhanh (GHN)** trên AWS theo kiến trúc **Webhook-first + SQS FIFO + DynamoDB + Serverless Apache Iceberg (Athena v3)**, được chia làm 5 module độc lập:

| Module | Phụ trách | Thành phần cốt lõi |
|--------|-----------|---------------------|
| **Module 01** | Member 1 *(Tech Lead & Webhook)* | Docker Compose Harness, API Gateway + HMAC-SHA256 Webhook Receiver, S3 Raw, SQS FIFO, Reconciliation Lambda |
| **Module 02** | Member 2 *(Serving & State Machine)* | Lambda Processor, Two-Level State Machine (`transformer.py`), DynamoDB Orders (`ddb_writer.py`, `< 15 ms`) |
| **Module 03 (Trọng tâm)** | **Member 3 – Nguyễn Đình Tấn Lộc** | **Medallion Data Lakehouse trên Apache Iceberg (Bronze → Staging → Silver → Gold), Trino/Athena v3 SQL `MERGE INTO`, `OPTIMIZE`/`VACUUM`, AWS CDK `AnalyticsStack` & Step Functions** |
| **Module 04** | Member 4 *(Security & Compliance)* | Luật 91/2025/QH15, KMS CMK, S3 Lifecycle, Masking View `orders_masked`, `redact_order.py` (`REDACTED`) |
| **Module 05** | Member 5 *(QA, Chaos & BI)* | Simulator 10.000 đơn, 6 kịch bản Chaos Test (`TC-01` → `TC-06`), Amazon QuickSight KPI Dashboard |

---

## Nội Dung 11 Chương Hướng Dẫn Thực Hành

1. [5.1 - Tổng Quan Kiến Trúc & ADR 005](./5.1-Workshop-overview/) — Kiến trúc 5 module & lý do chọn Athena v3 Serverless Iceberg thay Glue PySpark
2. [5.2 - Chuẩn Bị Môi Trường Local Docker](./5.2-Prerequisite/) — Cài đặt Python, Docker Compose (LocalStack, MinIO, Iceberg REST, Trino 435)
3. [5.3 - Khởi Tạo Lakehouse & Bảng Apache Iceberg (DDL)](./5.3-Telegraf-setup/) — Tạo schema `bronze_staging`, `ghn_analytics` và các bảng Iceberg phân vùng
4. [5.4 - Luồng Bronze & Bronze Staging Projection](./5.4-CloudWatch/) — Lưu JSON bất biến (`raw_uri`), cách ly dữ liệu lỗi (`quarantine_records`) & chiếu dữ liệu sang Staging
5. [5.5 - Tầng Silver & Two-Level State Machine (`MERGE INTO`)](./5.5-S3-Datalake/) — Xử lý `order_events` bất biến & `orders` chống clock-skew / stale out-of-order
6. [5.6 - Tầng Gold KPIs & Bảo Trì (`OPTIMIZE` / `VACUUM`)](./5.6-SNS-Alerts/) — Tổng hợp `delivery_kpis`, `shop_daily_kpis`, `route_kpis` và nén file `BIN_PACK`
7. [5.7 - Masking View (Luật 91/2025) & QuickSight BI](./5.7-Dashboard/) — Che mờ PII qua `orders_masked` và bộ 7 KPI BI không chứa PII
8. [5.8 - Hạ Tầng AWS CDK (Python) & Step Functions](./5.8-Terraform/) — Triển khai `AnalyticsStack`: Glue Catalog, Athena v3 Workgroup & 2 State Machines
9. [5.9 - Kiểm Thử Tự Động & Chaos Testing](./5.9-Testing/) — Chạy 69 Unit Tests, `validate_lakehouse.py`, `verify_webhook_replay.py` & 6 Chaos Tests
10. [5.10 - Ước Tính Chi Phí (~$40/tháng)](./5.10-Cost/) — Bảng chi phí chi tiết từng dịch vụ & tối ưu chi phí Lakehouse dưới $2/tháng
11. [5.11 - Dọn Dẹp Tài Nguyên (Clean-up)](./5.11-Cleanup/) — Tắt môi trường Docker local và thu hồi tài nguyên AWS CDK

---

## Luồng Dữ Liệu Tổng Thể

```text
GHN Webhook ──► API Gateway (HMAC-SHA256) ──► Webhook Receiver Lambda
                                                    │
                    ┌───────────────────────────────┼───────────────────────────────┐
                    ▼                               ▼                               ▼
             S3 Raw (30d→Glacier)          DynamoDB Watchlist                   SQS FIFO
                                                                                    │
                                                                                    ▼
                                                                            Lambda Processor
                                                                   ┌────────────────┴────────────────┐
                                                                   ▼                                 ▼
                                                           DynamoDB Orders               S3 Bronze JSON + Iceberg
                                                           (< 15ms lookup)               (iceberg.bronze_staging)
                                                                                                     │
                                                                                       Athena v3 / Trino MERGE INTO
                                                                                                     ▼
                                                                                      Silver: order_events & orders
                                                                                      (Two-Level State Machine)
                                                                                                     │
                                                                                                     ▼
                                                                                      Gold: delivery_kpis (0 PII)
                                                                                                     │
                                                                                                     ▼
                                                                                          Amazon QuickSight BI
```
