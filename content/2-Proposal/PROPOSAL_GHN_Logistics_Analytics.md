---
title: "Proposal: GHN Logistics Analytics Platform"
menuTitle: "GHN Logistics Analytics"
date: 2024-10-01
weight: 1
chapter: false
pre: " <b> 2.1. </b> "
---

# PROPOSAL: GHN Logistics Analytics Platform

---

## TÊN ĐỀ TÀI

**GHN Logistics Analytics Platform** - Xây dựng hệ thống phân tích dữ liệu logistics từ GHN API

---

## 1. VẤN ĐỀ

### 1.1 Mô tả vấn đề

GHN là đơn vị logistics lớn nhất Việt Nam, xử lý hàng triệu đơn hàng mỗi ngày. Tuy nhiên, việc theo dõi và phân tích dữ liệu logistics gặp nhiều thách thức:

| Vấn đề | Mô tả | Tác động |
|---------|--------|----------|
| **Thiếu visibility** | Không có dashboard tổng quan tình trạng đơn hàng | Operations team khó quản lý |
| **Khó phát hiện bất thường** | Không có cơ chế alert khi có vấn đề | SLA breach không được phát hiện kịp thời |
| **Dữ liệu rời rạc** | Dữ liệu từ GHN API không được tổng hợp | Không thể phân tích xu hướng |
| **Khó tối ưu** | Thiếu insights để cải thiện delivery | Chi phí logistics cao hơn mức cần thiết |

### 1.2 Đối tượng bị ảnh hưởng

| Đối tượng | Vấn đề hiện tại | Giải pháp |
|------------|------------------|-----------|
| Operations Team | Theo dõi thủ công từng đơn hàng | Dashboard real-time |
| Analytics Team | Không có dữ liệu để phân tích | Data pipeline tự động |
| Management | Thiếu KPI tổng quan | QuickSight dashboard |
| Customer Service | Khó track đơn hàng | Query real-time |

---

## 2. DỮ LIỆU

### 2.1 Nguồn dữ liệu

| Nguồn | Loại dữ liệu | Tần suất |
|--------|--------------|----------|
| GHN API - Master Data | Provinces, Districts, Wards | 1 lần/ngày |
| GHN API - Orders | Order list, Order details | 5 phút/lần |
| GHN API - Shipping Status | Status history, Lead times | 5 phút/lần |

### 2.2 Cấu trúc dữ liệu

```
ORDERS
├── order_id (PK)
├── order_code
├── from_province_id
├── from_district_id
├── to_province_id
├── to_district_id
├── weight
├── status (pending, picked, in_transit, delivered, failed, returned)
├── created_at
├── delivered_at
├── lead_time_hours
├── shipping_fee
└── cod_amount

MASTER_DATA
├── Provinces (province_id, province_name)
├── Districts (district_id, province_id, district_name)
└── Wards (ward_code, district_id, ward_name)
```

### 2.3 Ước tính dữ liệu

| Chỉ số | Ước tính |
|---------|----------|
| Số đơn hàng/ngày | 10,000 - 50,000 |
| Dung lượng/ngày | 5 - 20 MB |
| Dung lượng/tháng | 150 - 600 MB |
| Retention | 30 ngày (raw), 90 ngày (processed) |

---

## 3. GIẢI PHÁP

### 3.1 Kiến trúc hệ thống

```
                    GHN API
                       |
        +--------------+--------------+
        |              |              |
        v              v              v
   +---------+   +---------+   +---------+
   | Master  |   | Orders  |   | Status  |
   | Data    |   |         |   |         |
   +----+----+   +----+----+   +----+----+
        |              |              |
        +--------------+--------------+
                       |
                       v
               +---------------+
               | Lambda        |
               | Ingestor      |
               +-------+-------+
                       |
         +-------------+-------------+
         |                           |
         v                           v
   +-----------+             +---------------+
   | S3 Raw    |             | Kinesis       |
   | Backup    |             | Firehose      |
   | (Durable) |             |               |
   +-----------+             +-------+-------+
                                     |
                                     v
                             +---------------+
                             | Lambda        |
                             | Processor     |
                             +-------+-------+
                                     |
         +-------------+-------------+
         |             |             |
         v             v             v
   +-----------+ +-----------+ +-----------+
   | S3 Curated | | DynamoDB  | | SQS DLQ   |
   | (Analytics)| | (Real-time)| | (Failed)  |
   +-----------+ +-----------+ +-----------+
         |             |             |
         +-------------+-------------+
                       |
                       v
               +---------------+
               | Glue ETL      |
               +-------+-------+
                       |
                       v
               +---------------+
               | Athena        |
               | QuickSight    |
               +---------------+
```

### 3.2 Các thành phần chính

| Thành phần | Công nghệ | Chức năng |
|------------|------------|------------|
| Ingestion | Lambda + EventBridge | Fetch GHN API mỗi 5 phút |
| Streaming | Kinesis Firehose | Buffer và delivery data |
| Processing | Lambda | Validate, transform, deduplicate |
| Storage | S3 + DynamoDB | Data lake + real-time query |
| Catalog | AWS Glue | Data catalog và partitioning |
| Analytics | Athena + Glue ETL | Ad-hoc queries, aggregations |
| Visualization | QuickSight | Dashboard cho business users |
| Orchestration | Step Functions | Workflow với retry/error handling |
| Monitoring | CloudWatch + SNS | Metrics, logs, alerts |

### 3.3 Data Flow

```
GHN API
    |
    v
Lambda Ingestor --> S3 Raw Backup (Durability - SoT)
    |
    v
Kinesis Firehose --> S3 Curated (Analytics - SoT)
    |
    v
Lambda Processor --> DynamoDB (Real-time - SoT)
    |
    v
SQS DLQ (Failed Data - SoT)
    |
    v
Glue ETL --> Athena --> QuickSight Dashboard
```

---

## 4. CÁC PHÁT HIỆN CÓ THỂ TỪ DỮ LIỆU

### 4.1 Delivery Performance

| Phát hiện | Mô tả | Cách đo lường |
|-----------|--------|----------------|
| Delivery Success Rate | Tỷ lệ đơn hàng được giao thành công | (delivered / total) * 100 |
| Average Lead Time | Thời gian giao hàng trung bình | AVG(delivered_at - created_at) |
| Failed Delivery Rate | Tỷ lệ giao thất bại | (failed / total) * 100 |
| COD Collection Rate | Tỷ lệ thu tiền COD thành công | (COD collected / COD total) * 100 |

### 4.2 Regional Analysis

| Phát hiện | Mô tả | Cách đo lường |
|-----------|--------|----------------|
| Province Performance | So sánh delivery rate theo tỉnh | GROUP BY to_province_id |
| District Hotspots | Các quận có nhiều đơn hàng | COUNT by district |
| Route Efficiency | So sánh hiệu quả theo tuyến | AVG(lead_time) by route |

### 4.3 Anomaly Detection

| Phát hiện | Mô tả | Ngưỡng cảnh báo |
|-----------|--------|-----------------|
| Lead time spike | Thời gian giao tăng đột ngột | > avg * 2 |
| Success rate drop | Tỷ lệ thành công giảm | < 90% |
| Volume spike | Số đơn tăng bất thường | > daily_avg * 3 |
| Failed rate spike | Tỷ lệ thất bại tăng | > 10% |

### 4.4 Operational Insights

| Phát hiện | Mô tả | Cách đo lường |
|-----------|--------|----------------|
| Peak Hours | Giờ cao điểm order | COUNT by hour |
| Weight Distribution | Phân bố trọng lượng đơn hàng | AVG, MAX by district |
| Shipping Fee Analysis | Phân tích phí ship theo khu vực | AVG(shipping_fee) by district |

---

## 5. CÁCH XÁC MINH KẾT QUẢ

### 5.1 Technical Validation

| Test Case | Phương pháp | Success Criteria |
|-----------|-------------|------------------|
| Data Durability | Kill Lambda khi đang xử lý | S3 backup vẫn có data |
| Idempotency | Gửi same order 10 lần | Chỉ 1 record trong DynamoDB |
| Validation | Gửi invalid data | DLQ capture + SNS alert |
| Replay | Query data 7 ngày trước | Athena trả đúng data |
| Load Test | 1000 orders/phút | Error rate < 1% |

### 5.2 Business Validation

| KPI | Target | Cách đo |
|-----|--------|----------|
| Order coverage | >= 80% GHN orders | So sánh với GHN report |
| Data freshness | < 5 phút lag | CloudWatch metrics |
| Dashboard accuracy | 100% match với source | Random sampling |
| Alert accuracy | < 1% false positive | Review alerts |

---

## 5B. SOURCE OF TRUTH

### 5B.1 Định nghĩa Source of Truth cho mỗi Layer

**Nguyên tắc:** Mỗi layer có một vai trò SoT khác nhau. Không phải tất cả đều là SoT.

| Layer | Storage | Source of Truth cho | Retention | Lý do |
|-------|---------|-------------------|----------|-------|
| RAW | GHN API | Không (external source) | - | GHN không lưu cho chúng ta |
| INGESTED | S3 Raw Backup | **Durability (sao lưu)** | 90 ngày | Đây là bản backup của tất cả API responses |
| PROCESSED | S3 Curated | **Analytics (phân tích)** | 30 ngày | Đây là data đã validated, deduplicated |
| REAL-TIME | DynamoDB | **Current Status (trạng thái hiện tại)** | TTL 30 ngày | Đây là nơi query real-time |
| FAILED | S3 DLQ + SQS | **Failed Records (bản ghi lỗi)** | 7 ngày | Đây là nơi lưu data bị reject |

### 5B.2 Data Lifecycle

```
GHN API (External Source)
    |
    v
[1] INGESTED Layer (S3 Raw Backup)
    - Mục đích: Sao lưu durable cho tất cả API responses
    - SoT cho: Durability, Audit trail, Replay capability
    - Retention: 90 ngày
    - Ai dùng: Team ops khi cần replay
    |
    v
[2] PROCESSED Layer (S3 Curated)
    - Mục đích: Data đã validate, transform, deduplicate
    - SoT cho: Analytics, Reporting, Business insights
    - Retention: 30 ngày
    - Ai dùng: Analytics team, Management
    |
    v
[3] REAL-TIME Layer (DynamoDB)
    - Mục đích: Query nhanh trạng thái hiện tại
    - SoT cho: Current order status, Latest metrics
    - Retention: TTL 30 ngày
    - Ai dùng: Operations team, Customer service
    |
    v
[4] FAILED Layer (S3 DLQ + SQS)
    - Mục đích: Lưu data bị reject
    - SoT cho: Failed records, Quality issues
    - Retention: 7 ngày
    - Ai dùng: Data engineering team
```

### 5B.3 Phân biệt SoT và Non-SoT

```
┌─────────────────────────────────────────────────────────────────────┐
│                         LAYER HIERARCHY                            │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│   [GHN API] ────────── Non-SoT (External, không control)          │
│         │                                                           │
│         v                                                           │
│   [S3 Raw Backup] ──── SoT #1 (Durability)                        │
│         │                                                           │
│         v                                                           │
│   [S3 Curated] ────── SoT #2 (Analytics)                          │
│         │                                                           │
│         v                                                           │
│   [DynamoDB] ──────── SoT #3 (Real-time)                          │
│         │                                                           │
│         v                                                           │
│   [DLQ] ───────────── SoT #4 (Failed Data)                         │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 5C. FAILURE SCENARIOS

### 5C.1 ACK & Recovery (Theo yêu cầu của Mentor)

**Câu hỏi:** "GHN API response nhưng Lambda die trước khi lưu vào hệ thống → recover bằng cách nào?"

#### Lambda Ingestor Failure Scenarios

| Scenario | Điều gì xảy ra | Data có mất không | Recovery | Evidence |
|---------|-----------------|-------------------|---------|----------|
| GHN API response thành công → Lambda die TRƯỚC khi ghi S3 | Response mất | **CÓ** | Re-run từ GHN API (API có endpoint lấy lại) | CloudWatch logs, số lần retry |
| GHN API response thành công → Lambda die SAU khi ghi S3 | Response an toàn | **KHÔNG** | Continue từ S3 | S3 file count |
| Lambda timeout khi gọi GHN API | Request fail | **KHÔNG** | Retry 3 lần với exponential backoff | Lambda retry metrics |

#### Chiến lược Durability (Giải pháp)

```
THỨ TỰ THỰC HIỆN TRONG LAMBDA INGESTOR:

1. Gọi GHN API
   |
   v
2. LƯU VÀO S3 RAW BACKUP TRƯỚC (durability first)
   |
   v
3. GỬI VÀO KINESIS FIREHOSE
   |
   v
4. Chỉ return success KHI cả 2 đã thành công

→ Nếu Lambda die sau bước 2: Data an toàn trong S3
→ Nếu Lambda die sau bước 3: Data an toàn trong S3 + có thể replay
```

#### Số liệu cần thu thập

| Metric | Cách đo |
|--------|----------|
| Lambda restart count | CloudWatch Lambda Metrics |
| S3 files created | S3 inventory hoặc CloudWatch |
| Retry count per invocation | Lambda CloudWatch logs |
| API response time | Lambda duration metrics |

### 5C.2 Backpressure (Theo yêu cầu của Mentor)

**Câu hỏi:** "Khi downstream (Kinesis/Lambda) chậm hơn upstream → buffer đầy → xử lý thế nào?"

#### Buffer Overflow Scenarios

| Scenario | Điều gì xảy ra | Data có mất không | Recovery | Mitigation |
|---------|-----------------|-------------------|---------|------------|
| Kinesis Firehose buffer đầy (60s) | Firehose flush to S3 | **KHÔNG** | Auto-delivery to S3 | Tăng buffer size |
| Kinesis Firehose buffer đầy (1MB) | Firehose flush to S3 | **KHÔNG** | Auto-delivery to S3 | Tăng buffer size |
| Lambda Processor chậm hơn Kinesis | Messages tích lũy trong shard | **CÓ** (sau 24h) | Kinesis auto-retry | Scale Lambda concurrency |
| DynamoDB write throttling | Lambda retry | **KHÔNG** | Auto-retry với backoff | DynamoDB on-demand mode |

#### Kinesis Firehose Buffer Behavior

```
┌─────────────────────────────────────────────────────────────┐
│              KINESIS FIREHOSE BUFFER LOGIC                │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Buffer Settings:                                            │
│  - 60 seconds HOẶC                                         │
│  - 1MB (whichever comes first)                            │
│                                                             │
│  Khi buffer đầy:                                           │
│  → Firehose TỰ ĐỘNG flush data sang S3                    │
│  → KHÔNG có message loss                                   │
│  → KHÔNG có DROP như Telegraf                             │
│                                                             │
│  Khác với Telegraf:                                        │
│  → Telegraf: Buffer đầy → DROP message                     │
│  → Firehose: Buffer đầy → FLUSH to S3                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

#### Lambda Processor Backpressure

```
┌─────────────────────────────────────────────────────────────┐
│              LAMBDA PROCESSOR BACKPRESSURE                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Kinesis Event Source Mapping:                              │
│  → Lambda được trigger khi có records trong Kinesis        │
│  → Batch size: 100 records (configurable)                   │
│  → Batch window: 0-300 seconds (configurable)              │
│                                                             │
│  Khi Lambda chậm:                                          │
│  → Kinesis tiếp tục buffer trong shard                    │
│  → Shard iterator vẫn mở                                 │
│  → KHÔNG mất data cho đến khi shard expired (24h)        │
│                                                             │
│  Khi Lambda fail hoàn toàn:                                │
│  → Kinesis retry 3 lần mặc định                           │
│  → Sau đó gửi vào DLQ (nếu configured)                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5C.3 Crash Recovery Matrix

| Component Die | Impact | Data Loss | Recovery Time | Procedure |
|--------------|--------|----------|--------------|-----------|
| Lambda Ingestor | Medium | Có thể có (nếu chưa ghi S3) | < 1 phút (auto-restart) | EventBridge trigger lại |
| Lambda Processor | Medium | Không (Kinesis buffer) | < 1 phút (auto-restart) | Kinesis retry |
| Kinesis Firehose | Low | Không (buffer to S3) | < 5 phút (AWS managed) | AWS auto-recovery |
| DynamoDB | High | Không (AWS durability) | < 1 phút (AWS managed) | Auto-failover |

### 5C.4 Test Matrix cho Failure Scenarios

| Test | Method | Expected Result | Evidence |
|------|--------|---------------|----------|
| Lambda die khi đang xử lý | Kill Lambda mid-execution | S3 backup có data | S3 file count |
| Lambda timeout | GHN API slow response > 30s | Retry 3 lần | Lambda logs |
| Kinesis throttling | Rapid data burst | Auto-flush to S3 | S3 delivery confirmation |
| DynamoDB throttling | High write volume | Retry with backoff | CloudWatch metrics |
| GHN API failure | GHN server down | DLQ capture | SQS DLQ count |
| Full pipeline restart | Kill all Lambda functions | Zero data loss (from S3) | S3 + DynamoDB verification |

---

## 6. TÍNH THIẾT THỰC

### 6.1 Dữ liệu

| Yếu tố | Đánh giá | Chi tiết |
|---------|----------|----------|
| Có dữ liệu | **CÓ** | GHN API đã có sẵn, token đã có |
| Dữ liệu đầy đủ | **CÓ** | Order, Master Data, Status đều có |
| Dữ liệu ổn định | **CÓ** | GHN là platform lớn, API stable |
| Dữ liệu thực tế | **CÓ** | Data từ production, không mock |

### 6.2 Kỹ thuật

| Yếu tố | Đánh giá | Chi tiết |
|---------|----------|----------|
| Công nghệ phù hợp | **CÓ** | AWS services phổ biến, team có kinh nghiệm |
| Budget đủ | **CÓ** | $200 credits, ước tính $65/tháng |
| Timeline hợp lý | **CÓ** | 12 tuần, 4 người |
| Có reference | **CÓ** | Nhiều tutorial về AWS data pipeline |

### 6.3 Nhân lực

| Yếu tố | Đánh giá | Chi tiết |
|---------|----------|----------|
| Team size | **ĐỦ** | 4 người |
| Skill phù hợp | **CÓ** | Python, AWS, Data Engineering |
| Có mentor hướng dẫn | **CÓ** | Đã có feedback từ mentor |

---

## 7. TÍNH KHẢ THI

### 7.1 Kỹ thuật

| Thành phần | Độ khó | Giải pháp |
|------------|--------|------------|
| GHN API integration | Trung bình | REST API, đã có documentation |
| Lambda functions | Thấp | Python, quen thuộc |
| Kinesis Firehose | Thấp | Managed service, dễ setup |
| DynamoDB | Trung bình | Cần thiết kế partition key |
| Glue ETL | Trung bình | Cần viết SQL transformations |
| QuickSight | Thấp | Drag-drop, dễ học |

### 7.2 Rủi ro kỹ thuật

| Rủi ro | Xác suất | Tác động | Mitigation |
|---------|----------|----------|------------|
| GHN API rate limit | Cao | Trung bình | Exponential backoff, caching |
| Lambda timeout | Trung bình | Cao | Increase timeout, async processing |
| Data quality issues | Trung bình | Trung bình | Strict validation, DLQ |
| Cost overrun | Thấp | Cao | Budget alerts, monitoring |

---

## 8. KHẢ NĂNG ỨNG DỤNG

### 8.1 Trong nội bộ dự án

| Ứng dụng | Mô tả |
|----------|--------|
| Operations dashboard | Real-time view của tất cả đơn hàng |
| Performance report | Báo cáo delivery rate theo ngày/tuần |
| Alert system | Thông báo khi có anomaly |
| Query interface | Truy vấn ad-hoc bằng Athena |

### 8.2 Mở rộng trong tương lai

| Hướng mở rộng | Mô tả |
|----------------|--------|
| Machine Learning | Dự đoán delivery time, phát hiện fraud |
| Real-time streaming | Kinesis Data Analytics cho real-time KPI |
| Data warehouse | Chuyển sang Redshift cho complex analytics |
| Multi-source | Thêm GHN Express, GHTK, VNPost |

### 8.3 Kiến thức có thể áp dụng

| Kỹ năng | Áp dụng |
|----------|--------|
| AWS Data Pipeline | ETL/ELT pipelines khác |
| Data Quality | Bất kỳ data project nào |
| CI/CD | DevOps practices |
| IaC (CDK) | Infrastructure management |
| Monitoring | Production systems |

---

## 9. ĐIỂM MỚI/KHÁC BIỆT

### 9.1 So với các dự án thông thường

| Aspek | Dự án thông thường | Dự án này |
|-------|---------------------|-----------|
| **CI/CD** | Thường không có | GitHub Actions automated |
| **IaC** | Click manual | AWS CDK code |
| **Testing** | Ít hoặc không có | 13 test cases với evidence |
| **Durability** | Quên backup | S3 raw backup là SoT |
| **DLQ** | Bỏ qua | DLQ + manual review + replay |

### 9.2 Điểm mới

| Điểm mới | Giá trị |
|-----------|--------|
| **DevOps culture** | Team học được CI/CD, IaC |
| **Evidence-based** | Không chỉ design, phải test |
| **Durability-first** | S3 backup là câu trả lời cho "what if Lambda dies?" |
| **Production-ready** | Gần với cách doanh nghiệp thực sự làm |

---

## 10. KHÓ KHĂN/RỦI RO DỰ KIẾN

### 10.1 Technical Risks

| Rủi ro | Xác suất | Tác động | Mitigation |
|---------|----------|----------|------------|
| GHN API changes | Trung bình | Cao | Monitor API updates, schema versioning |
| API token expiry | Thấp | Cao | Monitor expiration, auto-renewal |
| Cost overrun | Trung bình | Trung bình | Set billing alerts, monthly review |
| Team skill gap | Trung bình | Trung bình | Pair programming, documentation |

### 10.2 Operational Risks

| Rủi ro | Xác suất | Tác động | Mitigation |
|---------|----------|----------|------------|
| Timeline slip | Trung bình | Trung bình | Weekly check-ins, scope control |
| Scope creep | Cao | Cao | Stick to proposal, defer extras |
| Documentation poor | Trung bình | Trung bình | Doc-as-you-go approach |
| Demo failure | Thấp | Cao | Test thoroughly, backup plan |

### 10.3 Mitigation Plan

```
RISK: GHN API rate limit
├── Probability: High
├── Impact: Medium
└── Mitigation:
    ├── Implement exponential backoff
    ├── Add caching for master data
    └── Queue requests if approaching limit

RISK: Timeline slip
├── Probability: Medium
├── Impact: Medium
└── Mitigation:
    ├── Weekly progress tracking
    ├── Daily standups
    └── Scope reduction plan ready
```

---

## 11. TIMELINE VÀ MILESTONES

### 11.1 Chi tiết 12 tuần

| Tuần | Giai đoạn | Công việc chính | Deliverable |
|------|-----------|-----------------|-------------|
| 1 | Setup | AWS account, IAM, GitHub repo, CDK bootstrap | Infrastructure ready |
| 2 | Architecture | Review architecture, design schema, CDK stacks | CDK code ready |
| 3-4 | Ingestion | Lambda Ingestor, S3 backup, CI/CD pipeline | Data in S3, CI/CD working |
| 5-6 | Processing | Lambda Processor, DynamoDB, DLQ | Orders in DynamoDB |
| 7-8 | Quality | Glue Catalog, Data Quality, SNS alerts | Quality framework ready |
| 9-10 | Analytics | Glue ETL, Athena, QuickSight | Dashboard live |
| 11 | Testing | Run all test cases, document results | 13 tests passed |
| 12 | Final | Documentation, demo, handoff | Complete |

### 11.2 Milestones

| Milestone | Week | Success Criteria |
|-----------|------|------------------|
| M1: CDK Infrastructure | Week 2 | All resources via code |
| M2: CI/CD Working | Week 3 | Auto-deploy on commit |
| M3: Ingestion Ready | Week 4 | GHN data in S3 |
| M4: Processing Ready | Week 6 | Orders queryable in DynamoDB |
| M5: Quality Ready | Week 8 | Alerts working |
| M6: Dashboard Live | Week 10 | QuickSight accessible |
| M7: Testing Complete | Week 11 | All evidence documented |
| M8: Final Delivery | Week 12 | Demo + docs |

---

## 12. PHÂN CHIA TASK

### 12.1 Theo người

| Người | Phần chính | % Công việc |
|-------|------------|-------------|
| Người 1 | Ingestion + CI/CD + IaC | 25% |
| Người 2 | Processing + Quality | 25% |
| Người 3 | Quality + Storage | 25% |
| Người 4 | Analytics + Visualization | 25% |

### 12.2 Theo công nghệ

| AWS Service | Người phụ trách |
|-------------|------------------|
| Lambda + EventBridge | Người 1 |
| S3 + CDK | Người 1 |
| GitHub Actions | Người 1 |
| DynamoDB + SQS | Người 2 |
| Glue + SNS | Người 3 |
| Athena + QuickSight | Người 4 |

---

## 13. CHI PHÍ

### 13.1 Ước tính hàng tháng

| Service | Chi phí/tháng |
|---------|----------------|
| Lambda | ~$0.15 |
| Kinesis Firehose | ~$0.87 |
| S3 | ~$0.23 |
| DynamoDB | ~$3.00 |
| Glue | ~$26.40 |
| Athena | ~$0.025 |
| QuickSight | ~$20.00 |
| CloudWatch | ~$4.00 |
| SNS | ~$0.05 |
| Step Functions | ~$0.25 |
| **Tổng** | **~$65** |

### 13.2 Với $200 credits

| Scenario | Thời gian |
|----------|------------|
| Sử dụng full | ~3 tháng |
| Khuyến nghị | Tối ưu query, cleanup định kỳ |

---

## 14. SUCCESS CRITERIA

### 14.1 Technical

| Metric | Target |
|--------|--------|
| Pipeline uptime | >= 99% |
| Data latency | < 5 phút |
| Error rate | < 1% |
| Message loss | 0 |
| All tests pass | 13/13 |

### 14.2 Business

| Metric | Target |
|--------|--------|
| Order coverage | >= 80% |
| Dashboard accessible | 4 users |
| Alert accuracy | > 99% |
| Demo success | 100% |

---

## 15. DELIVERABLES

### 15.1 Technical

| Deliverable | Due |
|-------------|-----|
| CDK Infrastructure | Week 2 |
| CI/CD Pipeline | Week 3 |
| Working Pipeline | Week 6 |
| QuickSight Dashboard | Week 10 |
| Test Results (13 cases) | Week 11 |
| Workshop Documentation | Week 12 |

### 15.2 Non-technical

| Deliverable | Due |
|-------------|-----|
| Architecture Diagram | Week 1 |
| User Guide | Week 12 |
| Operations Runbook | Week 12 |
| Final Presentation | Week 12 |

---

## PHỤ LỤC

### A. GHN API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| /api/v1/apiv3/getProvinces | GET | Get all provinces |
| /api/v1/apiv3/getDistricts | GET | Get districts by province |
| /api/v1/apiv3/getWard | GET | Get wards by district |
| /api/v1/apiv3/getOrder | GET | Get order details |
| /api/v1/apiv3/getTransportCost | GET | Get shipping rates |

### B. Reference Documentation

| Resource | Link |
|----------|------|
| GHN API Docs | https://developer.ghn.dev/ |
| AWS CDK | https://docs.aws.amazon.com/cdk/ |
| AWS Kinesis | https://docs.aws.amazon.com/kinesis/ |
| AWS Lambda | https://docs.aws.amazon.com/lambda/ |
| GitHub Actions | https://docs.github.com/actions |

### C. Team Information

| Thông tin | Chi tiết |
|-----------|----------|
| Nhóm | 4 thành viên Data Engineering |
| Timeline | 12 tuần |
| Budget | $200 AWS credits |
| Mentor | Đã có feedback |

---

**Đánh giá tổng quan:**

- **Tính thiết thực**: CÓ - Dữ liệu có sẵn từ GHN API
- **Tính khả thi**: CÓ - Công nghệ phù hợp, budget đủ
- **Khả năng ứng dụng**: CAO - Insights có thể sử dụng ngay
- **Điểm mới**: CI/CD + IaC + Testing
- **Rủi ro**: Có kế hoạch mitigation rõ ràng
