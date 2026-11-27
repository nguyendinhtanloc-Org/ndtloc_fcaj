---
title: "Proposal: Real-time Social Media Brand Intelligence Platform"
menuTitle: "Social Media Analytics"
date: 2024-10-01
weight: 2
chapter: false
pre: " <b> 2.2. </b> "
---

# PROPOSAL: Real-time Social Media Brand Intelligence Platform

---

## TÊN ĐỀ TÀI

**Real-time Social Media Brand Intelligence Platform** - Xây dựng hệ thống phân tích dữ liệu mạng xã hội real-time

---

## 1. VẤN ĐỀ

### 1.1 Mô tả vấn đề

Trong thời đại số, thương hiệu cần theo dõi và phản ứng nhanh với những gì được nói trên mạng xã hội. Tuy nhiên, việc quản lý brand reputation gặp nhiều thách thức:

| Vấn đề | Mô tả | Tác động |
|---------|--------|----------|
| **Thiếu visibility** | Không biết khách hàng nói gì về brand | Mất cơ hội phản hồi |
| **Phản ứng muộn** | Phát hiện vấn đề sau vài giờ/ngày | Crisis escalation |
| **Đa nền tảng** | Brand có mặt trên nhiều mạng xã hội | Khó tổng hợp |
| **Volume lớn** | Hàng triệu posts mỗi ngày | Không thể manually monitor |
| **Competitive gap** | Không biết đối thủ được nhắc đến như thế nào | Mất lợi thế cạnh tranh |

### 1.2 Đối tượng bị ảnh hưởng

| Đối tượng | Vấn đề hiện tại | Giải pháp |
|------------|------------------|-----------|
| Marketing Team | Không có dashboard brand | Real-time monitoring dashboard |
| PR Team | Phát hiện crisis muộn | Alert system |
| Customer Service | Không biết khách hàng than phiền ở đâu | Unified inbox |
| Management | Thiếu KPI về brand health | Executive dashboard |

---

## 2. DỮ LIỆU

### 2.1 Nguồn dữ liệu

| Platform | API | Streaming | Free Tier | Độ khó | Status |
|----------|-----|-----------|-----------|--------|--------|
| Bluesky | AT Protocol | WebSocket | Miễn phí | Thấp | Đã test |
| Hacker News | Official API | Polling | Miễn phí | Thấp | Đã test |
| Mastodon | ActivityPub | WebSocket | Miễn phí | Trung bình | Đã test |

### 2.2 Chi tiết từng nguồn

**Bluesky:**
- Protocol: AT Protocol (open, decentralized)
- Data: Posts, likes, reposts, follows
- Rate limit: Không giới hạn
- Authentication: App password

**Hacker News:**
- Endpoint: https://hacker-news.firebaseio.com/v0/
- Data: Stories, comments, polls
- Real-time: Firebase push notifications
- Authentication: Không cần

**Mastodon:**
- Protocol: ActivityPub
- Data: Toots, boosts, favorites, follows
- Rate limit: Tùy instance
- Authentication: OAuth2

### 2.3 Cấu trúc dữ liệu

```json
// Social Post (Normalized)
{
  "post_id": "string",
  "platform": "string (bluesky, hn, mastodon)",
  "author_id": "string",
  "author_name": "string",
  "author_followers": "integer",
  "content": "string",
  "language": "string",
  "sentiment": "string (positive, negative, neutral)",
  "sentiment_score": "float (-1 to 1)",
  "hashtags": ["array"],
  "mentions": ["array"],
  "urls": ["array"],
  "media_type": "string (text, image, video, none)",
  "engagement": {
    "likes": "integer",
    "shares": "integer",
    "comments": "integer",
    "views": "integer"
  },
  "location": "string (optional)",
  "topic": "string (tech, news, general)",
  "timestamp": "ISO8601",
  "collected_at": "ISO8601"
}

// Brand Mention
{
  "mention_id": "string",
  "brand_name": "string",
  "post_id": "string",
  "context": "string",
  "sentiment": "string",
  "reach": "integer",
  "is_verified": "boolean",
  "is_influencer": "boolean",
  "timestamp": "ISO8601"
}
```

### 2.4 Ước tính dữ liệu

| Chỉ số | Ước tính |
|---------|----------|
| Posts/ngày (Bluesky) | 10,000 - 50,000 |
| Posts/ngày (Hacker News) | 1,000 - 5,000 |
| Posts/ngày (Mastodon) | 5,000 - 20,000 |
| Dung lượng/ngày | 100 - 500 MB |
| Retention | 90 ngày |

---

## 3. GIẢI PHÁP

### 3.1 Kiến trúc hệ thống

```
+-------------------------------------------------------------------------+
|              SOCIAL MEDIA BRAND INTELLIGENCE PLATFORM                      |
+-------------------------------------------------------------------------+

+-------------------------------------------------------------------------+
|                              DATA SOURCES                                |
|  +-------------+  +-------------+  +-------------+
|  |  Bluesky   |  |  Hacker    |  |  Mastodon   |
|  |  AT Proto  |  |  News API  |  |  ActivityPub|
|  +------+------+  +------+------+  +------+------+
|         |                |                |
+---------+----------------+----------------+--------------------------------+
                          |
                          v
+-------------------------------------------------------------------------+
|                         INGESTION LAYER                                   |
|  +-------------------------------------------------------------------+ |
|  |                   TWITTER-LIKE STREAM PROCESSOR                     | |
|  |   - WebSocket connection (Bluesky, Mastodon)                     | |
|  |   - Polling (Hacker News)                                         | |
|  |   - Parse and normalize posts                                     | |
|  |   - Enrich with author info                                        | |
|  +-------------------------------------------------------------------+ |
|                                    |                                      |
|  +-------------------------------------------------------------------+ |
|  |                   KINESIS DATA STREAMS                              | |
|  |   Stream: social-raw                                               | |
|  |   Partitioned by: platform, brand                                  | |
|  +-------------------------------------------------------------------+ |
|                                    |                                      |
+------------------------------------+--------------------------------------+
                                     |
                                     v
+-------------------------------------------------------------------------+
|                      PROCESSING LAYER (TRUE STREAMING)                   |
|  +-------------------+  +-------------------+  +-------------------------+
|  |  Stream          |  |  Sentiment       |  |  Entity               |
|  |  Processor       |  |  Analyzer        |  |  Extractor            |
|  |  (Kinesis        |  |  (NLP)          |  |  (Brand, Product)    |
|  |   Data Analytics)|  |                  |  |                       |
|  +-------------------+  +-------------------+  +-------------------------+
|                                    |                                      |
+------------------------------------+--------------------------------------+
                                     |
         +-------------+-------------+-------------+
         |             |             |             |
         v             v             v             v
+-------------------------------------------------------------------------+
|                           STORAGE LAYER                                |
|  +-------------------+  +-------------------+  +-------------------------+
|  |  DynamoDB        |  |  S3              |  |  Elasticsearch         |
|  |  (Real-time)     |  |  (Data Lake)    |  |  (Search)             |
|  |                   |  |                   |  |                        |
|  |  Latest posts    |  |  Raw data        |  |  Full-text search     |
|  |  Brand metrics   |  |  Parquet         |  |  Trend analysis       |
|  |  Alert flags     |  |  Partitioned     |  |                        |
|  +-------------------+  +-------------------+  +-------------------------+
|                                    |                                      |
+------------------------------------+--------------------------------------+
                                     |
                                     v
+-------------------------------------------------------------------------+
|                          ANALYTICS LAYER                               |
|  +---------------------------------------------------------------------+ |
|  |                        GLUE ETL / ATHENA                              | |
|  |   - Daily aggregation                                               | |
|  |   - Brand comparison                                                | |
|  |   - Historical trends                                               | |
|  +---------------------------------------------------------------------+ |
|                                    |                                      |
+------------------------------------+--------------------------------------+
                                     |
                                     v
+-------------------------------------------------------------------------+
|                      VISUALIZATION & ALERTING                          |
|  +-------------------+  +-------------------+  +-------------------------+
|  |  QuickSight       |  |  SNS Alerts       |  |  CloudWatch           |
|  |  Dashboard        |  |  (Real-time)      |  |  Monitoring           |
|  |                   |  |                   |  |                        |
|  |  - Brand Health   |  |  - Negative posts |  |  - Pipeline health   |
|  |  - Sentiment     |  |  - Viral posts    |  |  - Latency           |
|  |  - Engagement     |  |  - Crisis alert  |  |  - Error rate        |
|  |  - Trends        |  |  - Competitor     |  |                        |
|  +-------------------+  +-------------------+  +-------------------------+
|                                                                          |
+-------------------------------------------------------------------------+

+-------------------------------------------------------------------------+
|                      ORCHESTRATION & DEVOPS                            |
|  +---------------------------------------------------------------------+ |
|  |                    STEP FUNCTIONS + GITHUB ACTIONS                      | |
|  |   - Workflow orchestration                                             | |
|  |   - CI/CD pipeline                                                    | |
|  |   - Automated deployments                                             | |
|  +---------------------------------------------------------------------+ |
|                                    |                                      |
|  +---------------------------------------------------------------------+ |
|  |                         AWS CDK (IaC)                                  | |
|  |   - Infrastructure as Code                                           | |
|  |   - Reproducible deployments                                          | |
|  +---------------------------------------------------------------------+ |
+-------------------------------------------------------------------------+
```

### 3.2 Data Flow (True Streaming)

```
Social Post Published
        |
        v
Bluesky/Mastodon/Hacker News API
        |
        v
Kinesis Data Streams: social-raw
        |
        v
Stream Processor (Kinesis Data Analytics)
        |
        +--> Sentiment Analysis (NLP - EN/VI)
        +--> Entity Extraction (Brand, Product)
        +--> Engagement Calculation
        +--> Deduplication (by post_id)
        |
        v
Kinesis Data Streams: social-processed
        |
        +--> DynamoDB (latest metrics)
        +--> S3 (historical - Parquet)
        +--> Elasticsearch (search)
        |
        v
Alert Engine
        |
        +--> SNS (if negative sentiment spike)
        +--> DynamoDB (alert flag)
        |
        v
QuickSight Dashboard
```

### 3.3 Các thành phần chính

| Thành phần | Công nghệ | Chức năng |
|------------|------------|------------|
| API Integration | Bluesky, HN, Mastodon APIs | Thu thập data từ 3 platforms |
| Stream Broker | Kinesis Data Streams | Real-time message queue |
| Stream Processing | Kinesis Data Analytics | Xử lý real-time |
| NLP/Sentiment | AWS Comprehend (EN) + Vietnamese NLP | Phân tích sentiment |
| Storage | DynamoDB, S3, Elasticsearch | Multi-model storage |
| Analytics | Glue, Athena | Batch analytics |
| Visualization | QuickSight, Kibana | Dashboard |
| Monitoring | CloudWatch, SNS | Alerts |
| CI/CD | GitHub Actions | Automated deployment |
| IaC | AWS CDK | Infrastructure as Code |

---

## 4. CÁC PHÁT HIỆN

### 4.1 Brand Health Metrics

| Phát hiện | Mô tả | Cách đo lường |
|-----------|--------|----------------|
| Brand Mention Volume | Số lần brand được nhắc đến | COUNT by brand/hour/day |
| Sentiment Score | Tỷ lệ positive/negative/neutral | AVG(sentiment_score) |
| Engagement Rate | Mức độ tương tác | AVG(likes + shares + comments) |
| Share of Voice | Brand chiếm bao nhiêu % trong ngành | brand_mentions / total_mentions |
| Platform Distribution | Brand được nhắc trên platform nào nhiều nhất | COUNT by platform |

### 4.2 Alert Conditions

| Alert | Điều kiện | Ngưỡng |
|-------|------------|--------|
| **Crisis Alert** | Negative sentiment spike | > 50% increase in 1 hour |
| **Viral Alert** | Post with high engagement | > 10K likes in 1 hour |
| **Competitor Alert** | Competitor mentioned | Any mention |
| **Influencer Alert** | Account with high followers posts | > 10K followers |
| **Trend Alert** | Hashtag trending | Trending status |

### 4.3 Competitive Intelligence

| Phát hiện | Mô tả |
|-----------|--------|
| Competitive Mention | Đối thủ được nhắc đến bao nhiêu |
| Competitive Sentiment | Đối thủ có sentiment tốt hơn không |
| Competitive Engagement | Đối thủ có engagement cao hơn không |

### 4.4 Trend Analysis

| Phát hiện | Mô tả |
|-----------|--------|
| Trending Topics | Hashtags/keywords đang trending |
| Emerging Keywords | Từ khóa mới xuất hiện |
| Peak Hours | Giờ cao điểm mention |
| Geographic Distribution | Mention theo location |

---

## 5. CÁCH XÁC MINH KẾT QUẢ

### 5.1 Technical Validation

| Test Case | Phương pháp | Success Criteria |
|-----------|-------------|------------------|
| Stream Latency | Send test post, measure time to appear in dashboard | < 60 seconds |
| Throughput | Load test with 100 posts/sec | No lag |
| Sentiment Accuracy | Compare with manual labeling | > 80% accuracy |
| Alert Trigger | Create negative post, verify alert sent | Alert in < 5 minutes |
| Data Completeness | Compare with platform native analytics | > 90% coverage |

### 5.2 Business Validation

| Test | Phương pháp | Success Criteria |
|------|-------------|------------------|
| Dashboard accuracy | Random sampling 100 posts | 95% correct sentiment |
| Alert relevance | Review 50 alerts | < 20% false positive |
| Use case coverage | Demo với stakeholders | All requirements met |

---

## 5B. SOURCE OF TRUTH

### 5B.1 Định nghĩa Source of Truth cho mỗi Layer

| Layer | Storage | Source of Truth cho | Retention | Lý do |
|-------|---------|-------------------|----------|-------|
| RAW | Platform APIs | Không (external source) | - | Không control được platform |
| INGESTED | Kinesis Data Streams | **Real-time buffer** | 24 giờ | Buffer cho consumers |
| PROCESSED | S3 Curated | **Analytics (phân tích)** | 90 ngày | Data đã validated, deduplicated |
| REAL-TIME | DynamoDB | **Current status (trạng thái hiện tại)** | TTL 30 ngày | Query real-time nhanh |
| FAILED | S3 DLQ + SQS | **Failed Records (bản ghi lỗi)** | 7 ngày | Lưu data bị reject |

### 5B.2 Data Lifecycle

```
Platform APIs (External Source)
    |
    v
[1] INGESTED Layer (Kinesis Data Streams)
    - Mục đích: Real-time buffer cho stream processing
    - SoT cho: Real-time ordering, buffering
    - Retention: 24 giờ
    - Ai dùng: Stream processor

    v
[2] PROCESSED Layer (S3 Curated)
    - Mục đích: Data đã validate, transform, deduplicate
    - SoT cho: Analytics, Reporting, Business insights
    - Retention: 90 ngày
    - Ai dùng: Analytics team, Management

    v
[3] REAL-TIME Layer (DynamoDB)
    - Mục đích: Query nhanh trạng thái hiện tại
    - SoT cho: Current post status, Latest metrics
    - Retention: TTL 30 ngày
    - Ai dùng: Operations team, Customer service

    v
[4] FAILED Layer (S3 DLQ + SQS)
    - Mục đích: Lưu data bị reject
    - SoT cho: Failed records, Quality issues
    - Retention: 7 ngày
    - Ai dùng: Data engineering team
```

---

## 5C. FAILURE SCENARIOS

### 5C.1 ACK & Recovery

**Câu hỏi:** "Post nhận được nhưng stream processor die → recover bằng cách nào?"

#### Stream Processor Failure Scenarios

| Scenario | Điều gì xảy ra | Data có mất không | Recovery | Evidence |
|---------|-----------------|-------------------|---------|----------|
| API nhận post → Processor die | Post trong Kinesis buffer | **KHÔNG** | Continue từ Kinesis offset | Kinesis metrics |
| Processor slow → Lag tăng | Posts tích lũy trong shard | **KHÔNG** | Scale consumer | Consumer lag metrics |
| Processor die hoàn toàn | Kinesis retry | **KHÔNG** | Auto-restart, continue from offset | CloudWatch logs |

#### Chiến lược Durability

```
THỨ TỰ XỬ LÝ TRONG STREAM:

1. API nhận post
   |
   v
2. GỬI VÀO KINESIS DATA STREAMS (immutable log)
   |
   v
3. Stream processor đọc từ Kinesis
   |
   v
4. GỬI VÀO S3 RAW BACKUP (backup for replay)
   |
   v
5. PROCESS + GHI VÀO DYNAMODB + S3 CURATED

→ Nếu Processor die: Continue từ Kinesis offset
→ Nếu Kinesis die: Data an toàn trong S3 backup
```

### 5C.2 Backpressure

**Câu hỏi:** "Stream processor chậm hơn API → lag tăng → xử lý thế nào?"

#### Kinesis Data Streams Backpressure

| Scenario | Điều gì xảy ra | Data có mất không | Recovery | Mitigation |
|---------|-----------------|-------------------|---------|------------|
| Consumer slow → Lag tăng | Posts tích lũy trong shard | **KHÔNG** | Auto-continue khi ready | Scale consumer |
| Shard full | Kinesis tự scale | **KHÔNG** | Auto-partition | - |
| Consumer die | Kinesis retry | **KHÔNG** | Restart consumer | Auto-restart Lambda |
| Kinesis throttling | API calls bị reject | **CÓ** | Retry với backoff | Implement retry logic |

#### Kinesis Consumer Configuration

```
Kinesis Data Analytics:
- Parallelism: Tùy shard count
- Auto-scaling: Enabled
- Checkpointing: Every 60 seconds

Lambda (consumer fallback):
- Batch size: 100 records
- Batch window: 60 seconds
- Max concurrency: 10
```

### 5C.3 API Failure Scenarios

| Platform | Scenario | Điều gì xảy ra | Recovery |
|----------|----------|-----------------|---------|
| Bluesky | WebSocket disconnect | Mất real-time stream | Auto-reconnect với checkpoint |
| Bluesky | Rate limit | Không nhận posts | Exponential backoff, cache |
| Hacker News | API down | Không fetch được | Polling fallback, retry |
| Mastodon | Instance down | Không nhận posts | Multi-instance support |
| All | Network partition | Partial data | Cache + retry |

### 5C.4 Test Matrix cho Failure

| Test | Phương pháp | Expected Result | Evidence |
|------|-------------|---------------|----------|
| Stream processor die mid-execution | Kill Lambda | Continue from Kinesis offset | DynamoDB count |
| API rate limit | Send burst > limit | Retry với backoff | CloudWatch logs |
| Kinesis throttling | Rapid data burst | Retry với exponential backoff | S3 delivery |
| Network partition | Disable network | Cache + retry when restore | Data completeness |
| Full pipeline restart | Kill all components | Zero data loss | S3 + DynamoDB verify |

---

## 6. TÍNH THIẾT THỰC

### 6.1 Dữ liệu

| Yếu tố | Đánh giá | Chi tiết |
|---------|----------|----------|
| Có dữ liệu | **CÓ** | 3 APIs đã test thành công |
| Dữ liệu đầy đủ | **CÓ** | Posts, engagement, sentiment |
| Dữ liệu ổn định | **CÓ** | APIs stable, well-documented |
| Dữ liệu thực tế | **CÓ** | Real-time từ social platforms |

### 6.2 Kỹ thuật

| Yếu tố | Đánh giá | Chi tiết |
|---------|----------|----------|
| Công nghệ | **Phổ biến** | Kinesis, Lambda, NLP - nhiều tutorials |
| Budget | **Phù hợp** | ~$30-40/tháng |
| Timeline | **Hợp lý** | 12 tuần, 4 người |
| Team skill | **Có** | Python, streaming, NLP concepts |

### 6.3 Nhân lực

| Yếu tố | Đánh giá | Chi tiết |
|---------|----------|----------|
| Team size | **ĐỦ** | 4 người |
| Streaming experience | **Học được** | Từ Kinesis Data Streams |
| NLP/Sentiment | **Có solutions** | AWS Comprehend (EN), Vietnamese NLP |

---

## 7. TÍNH KHẢ THI

### 7.1 Kỹ thuật

| Thành phần | Độ khó | Giải pháp |
|------------|--------|------------|
| Bluesky API integration | Thấp | AT Protocol, WebSocket |
| Hacker News API | Thấp | REST API, Firebase |
| Mastodon API | Trung bình | ActivityPub, OAuth2 |
| Kinesis Data Streams | Trung bình | AWS managed service |
| Kinesis Data Analytics | Trung bình | Managed Flink/SQL |
| Sentiment Analysis | Trung bình | AWS Comprehend (EN) |
| Vietnamese NLP | Trung bình | underthesea/vinai/phobert |

### 7.2 Rủi ro kỹ thuật

| Rủi ro | Xác suất | Tác động | Mitigation |
|---------|----------|----------|------------|
| API rate limit | Cao | Trung bình | Exponential backoff, caching |
| Sentiment accuracy | Trung bình | Trung bình | Use AWS Comprehend + Vietnamese NLP |
| Platform API changes | Thấp | Cao | Version control, monitor changes |
| Multi-source complexity | Trung bình | Trung bình | Normalize schema early |
| Cost overrun | Trung bình | Trung bình | Budget alerts, optimize queries |

---

## 8. KHẢ NĂNG ỨNG DỤNG

### 8.1 Trong nội bộ dự án

| Ứng dụng | Mô tả |
|----------|--------|
| Brand monitoring dashboard | Real-time view của brand health |
| Crisis alerting | Phát hiện và alert crisis sớm |
| Competitive intelligence | So sánh với đối thủ |
| Influencer identification | Tìm kiếm influencers |
| Campaign analytics | Đo lường campaign performance |

### 8.2 Mở rộng trong tương lai

| Hướng mở rộng | Mô tả |
|----------------|--------|
| Machine Learning | Predict viral posts, churn prediction |
| Multi-language | Hỗ trợ tiếng Việt, tiếng Anh |
| Customer Service | Tích hợp với CRM |
| E-commerce | Product mentions tracking |

### 8.3 Kiến thức có thể áp dụng

| Kỹ năng | Áp dụng |
|----------|--------|
| Real-time streaming | Mọi streaming use case |
| NLP/Sentiment | Customer feedback, reviews |
| Multi-platform integration | API integrations khác |
| Social media analytics | Marketing careers |

---

## 9. ĐIỂM MỚI/KHÁC BIỆT

### 9.1 So với Đề tài 1 (GHN Logistics)

| Aspect | GHN Logistics | Social Media Analytics |
|--------|----------------|----------------------|
| **Domain** | Logistics | Marketing/Brand |
| **Data Source** | GHN REST API | Bluesky, HN, Mastodon APIs |
| **Content Type** | Structured | Unstructured text |
| **Processing** | Batch (5 min) | **True Streaming** |
| **Latency** | 5-10 phút | **< 60 giây** |
| **NLP** | Không | **Có (Sentiment EN + VI)** |
| **Stream Tech** | Kinesis Firehose | **Kinesis Data Streams** |
| **Stream Processor** | Lambda | **Kinesis Data Analytics** |
| **Multi-source** | 1 source | **3 sources** |

### 9.2 Điểm mới

| Điểm mới | Giá trị |
|-----------|--------|
| **True streaming** | Kinesis Data Streams thay vì Firehose |
| **NLP/Sentiment** | Phân tích text EN + VI, không chỉ structured data |
| **Multi-source** | 3 platforms: Bluesky + HN + Mastodon |
| **Crisis detection** | Real-time alerting cho brand crisis |
| **Competitive intelligence** | So sánh với đối thủ |

---

## 10. KHÓ KHĂN/RỦI RO DỰ KIẾN

### 10.1 Technical Risks

| Rủi ro | Xác suất | Tác động | Mitigation |
|---------|----------|----------|------------|
| API rate limit | Cao | Trung bình | Exponential backoff, caching |
| Sentiment accuracy | Trung bình | Trung bình | Use AWS Comprehend + Vietnamese NLP |
| Platform API changes | Thấp | Cao | Version control, monitor changelogs |
| Multi-source complexity | Trung bình | Trung bình | Normalize schema early |
| Data quality issues | Trung bình | Trung bình | Strict validation, DLQ for bad data |

### 10.2 Operational Risks

| Rủi ro | Xác suất | Tác động | Mitigation |
|---------|----------|----------|------------|
| Cost overrun | Trung bình | Trung bình | Budget alerts, monthly review |
| API access issues | Trung bình | Cao | Monitor API status, multi-source fallback |
| Team skill gap | Trung bình | Trung bình | Pair programming, documentation |

### 10.3 Mitigation Plan

```
RISK: API rate limit
├── Probability: High
├── Impact: Medium
└── Mitigation:
    ├── Implement exponential backoff
    ├── Cache frequent queries
    └── Multi-source fallback

RISK: Sentiment accuracy (tiếng Việt)
├── Probability: Medium
├── Impact: Medium
└── Mitigation:
    ├── Use AWS Comprehend for EN
    ├── Add Vietnamese NLP (underthesea) for VI
    └── Manual review sample

RISK: Multi-source complexity
├── Probability: Medium
├── Impact: Medium
└── Mitigation:
    ├── Normalize schema early
    ├── Unified data model
    └── Platform-specific adapters
```

---

## 11. TIMELINE VÀ MILESTONES

### 11.1 Chi tiết 12 tuần

| Tuần | Giai đoạn | Công việc chính | Deliverable |
|------|-----------|-----------------|-------------|
| 1 | Setup | Kinesis, CDK, GitHub repo, API access | Infrastructure ready |
| 2 | Architecture | Review architecture, data schema, CDK stacks | Infrastructure code ready |
| 3-4 | Ingestion | Bluesky/HN/Mastodon consumers, Kinesis setup | Data flowing into Kinesis |
| 5-6 | Processing | Stream processor, sentiment analysis, entity extraction | Processed data available |
| 7-8 | Storage | DynamoDB, S3, Elasticsearch setup | Queryable data |
| 9-10 | Analytics & Alerts | Glue ETL, SNS alerts, QuickSight | Dashboard live |
| 11 | Testing | Run all test cases, document results | All evidence |
| 12 | Final | Documentation, demo, handoff | Complete |

### 11.2 Milestones

| Milestone | Week | Success Criteria |
|-----------|------|------------------|
| M1: Infrastructure | Week 2 | All resources via CDK |
| M2: CI/CD Working | Week 2 | Auto-deploy on commit |
| M3: Ingestion Ready | Week 4 | 3 sources flowing into Kinesis |
| M4: Processing Ready | Week 6 | Sentiment + entity extraction working |
| M5: Storage Ready | Week 8 | Data queryable in DynamoDB/ES |
| M6: Dashboard Live | Week 10 | QuickSight accessible |
| M7: Testing Complete | Week 11 | All evidence documented |
| M8: Final Delivery | Week 12 | Demo + docs |

---

## 12. PHÂN CHIA TASK

### 12.1 Theo người

| Người | Phần chính | % Công việc |
|-------|------------|-------------|
| Người 1 | Ingestion + CI/CD + IaC | 25% |
| Người 2 | Stream Processing + NLP | 25% |
| Người 3 | Storage + Analytics | 25% |
| Người 4 | Dashboard + Alerts + Testing | 25% |

### 12.2 Theo công nghệ

| AWS Service | Người phụ trách |
|-------------|------------------|
| Kinesis Data Streams | Người 1 |
| Kinesis Data Analytics | Người 2 |
| API Integration (Bluesky/HN/Mastodon) | Người 1 |
| AWS Comprehend + Vietnamese NLP | Người 2 |
| DynamoDB + S3 + Elasticsearch | Người 3 |
| Glue + Athena | Người 3 |
| QuickSight + SNS + CloudWatch | Người 4 |
| GitHub Actions + CDK | Người 1 |

---

## 13. CHI PHÍ

### 13.1 Ước tính hàng tháng

| Service | Chi phí/tháng |
|---------|----------------|
| Kinesis Data Streams | ~$15 |
| Kinesis Data Analytics | ~$30 |
| DynamoDB | ~$5 |
| S3 | ~$5 |
| Elasticsearch | ~$30 (optional) |
| QuickSight | ~$20 |
| CloudWatch | ~$5 |
| SNS | ~$1 |
| **Tổng (không ES)** | **~$80** |
| **Tổng (có ES)** | **~$110** |

### 13.2 Tối ưu chi phí

| Option | Setup | Chi phí/tháng |
|--------|-------|----------------|
| **A. Full** | Kinesis Streams + Analytics + ES | ~$110 |
| **B. Light (Recommended)** | Kinesis Streams + Analytics, no ES | ~$80 |
| **C. Minimal** | Kinesis Firehose + Lambda | ~$20 |

### 13.3 Recommendation

**Với $200 credits: Chọn Option B (Light)**

```
Kinesis Data Streams = ~$15/tháng
Kinesis Data Analytics = ~$30/tháng
DynamoDB = ~$5/tháng
S3 = ~$5/tháng
QuickSight = ~$20/tháng
CloudWatch = ~$5/tháng

Tổng: ~$80/tháng (~2.5 tháng với $200)
```

---

## 14. SUCCESS CRITERIA

### 14.1 Technical

| Metric | Target |
|--------|--------|
| Stream latency | < 60 seconds |
| Data throughput | 100 posts/second |
| Sentiment accuracy (EN) | > 80% |
| Sentiment accuracy (VI) | > 70% |
| Alert accuracy | > 80% |
| Pipeline uptime | > 99% |
| All tests pass | 100% |

### 14.2 Business

| Metric | Target |
|--------|--------|
| Dashboard accessible | 4 users |
| Real-time updates | < 60 seconds |
| Crisis detection | < 5 minutes |
| False positive rate | < 20% |
| Data coverage | > 80% của platform |

---

## 15. DELIVERABLES

### 15.1 Technical

| Deliverable | Due |
|-------------|-----|
| CDK Infrastructure | Week 2 |
| CI/CD Pipeline | Week 2 |
| Working streaming pipeline | Week 4 |
| Sentiment analysis (EN + VI) | Week 6 |
| Dashboard + Alerts | Week 10 |
| Test Results | Week 11 |
| Workshop Documentation | Week 12 |

### 15.2 Non-technical

| Deliverable | Due |
|-------------|-----|
| API Setup Guide | Week 1 |
| Architecture Diagram | Week 1 |
| User Guide | Week 12 |
| Operations Runbook | Week 12 |
| Final Presentation | Week 12 |

---

## 16. API DOCUMENTATION

### 16.1 Bluesky (AT Protocol)

**Endpoint:** WebSocket wss://bsky.network/xrpc/com.atproto.ws

**Data:** Posts, likes, reposts

**Authentication:** App password

**Rate Limit:** Không giới hạn

### 16.2 Hacker News (Firebase)

**Endpoint:** https://hacker-news.firebaseio.com/v0/

**Data:** Stories, comments, polls

**Authentication:** Không cần

**Rate Limit:** Không giới hạn

### 16.3 Mastodon (ActivityPub)

**Endpoint:** https://{instance}/api/v1/

**Data:** Toots, boosts, favorites

**Authentication:** OAuth2

**Rate Limit:** Tùy instance (thường 300 requests/5 phút)

---

## 17. SENTIMENT ANALYSIS STRATEGY

### 17.1 Tiếng Anh

| Solution | Mô tả | Pros |
|----------|--------|------|
| AWS Comprehend | Managed NLP service | Easy, scalable, cheap |
| VADER | Rule-based sentiment | Fast, free |
| TextBlob | NLP library | Flexible |

**Recommendation:** AWS Comprehend for EN

### 17.2 Tiếng Việt

| Solution | Mô tả | Pros |
|----------|--------|------|
| underthesea | Vietnamese NLP library | Free, open-source |
| vinai/phobert | Vietnamese BERT | Accurate |
| pysentimiento | Multi-language sentiment | Easy integration |

**Recommendation:** underthesea + phobert for VI

### 17.3 Implementation

```python
# Sentiment Analysis Strategy
def analyze_sentiment(text, language):
    if language == "en":
        return comprehend.detect_sentiment(text)
    elif language == "vi":
        return vietnamese_nlp.analyze(text)  # underthesea/phobert
    else:
        return {"sentiment": "neutral", "score": 0}
```

---

## 18. SO SÁNH VỚI ĐỀ TÀI 1

| Aspect | Đề tài 1 (GHN) | Đề tài 2 (Social Media) |
|--------|-----------------|------------------------|
| Domain | Logistics | Marketing/Brand |
| Data Source | GHN REST API | Bluesky, HN, Mastodon |
| Content Type | Structured | Unstructured text |
| Processing | Batch (5 min) | **True Streaming** |
| Latency | 5-10 min | **< 60 sec** |
| NLP | Không | **Có (EN + VI)** |
| Stream Tech | Kinesis Firehose | **Kinesis Data Streams** |
| Processor | Lambda | **Kinesis Data Analytics** |
| Sources | 1 | **3** |

---

## PHỤ LỤC

### A. API Reference

| Platform | Documentation |
|----------|---------------|
| Bluesky AT Protocol | https://atproto.com/ |
| Hacker News API | https://github.com/HackerNews/API |
| Mastodon API | https://docs.joinmastodon.org/api/ |
| AWS Kinesis | https://docs.aws.amazon.com/kinesis/ |
| AWS Comprehend | https://docs.aws.amazon.com/comprehend/ |
| underthesea | https://github.com/v-nlp/underthesea |

### B. Similar Projects

| Project | Description |
|---------|-------------|
| Brandwatch | Enterprise social listening |
| Sprout Social | Social media management |
| Hootsuite | Social media dashboard |

---

**Đánh giá tổng quan:**

- **Tính thiết thực**: CÓ - 3 APIs đã test thành công
- **Tính khả thi**: CÓ - Công nghệ phù hợp
- **Khả năng ứng dụng**: CAO - Mọi doanh nghiệp cần
- **Điểm mới**: True streaming + NLP EN/VI + Multi-source
- **Khác biệt với Đề tài 1**: Streaming vs Batch, NLP vs Structured, Multi-source vs Single-source
