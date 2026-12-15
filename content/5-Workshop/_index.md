---
title: "Workshop - GHN Logistics Analytics Platform (Data Lakehouse)"
menuTitle: "Workshop (GHN Lakehouse)"
date: 2024-10-01
weight: 6
chapter: false
pre: " <b> 5. </b> "
---

# Workshop: GHN Logistics Analytics Platform – Data Lakehouse & Apache Iceberg

- **Workshop Repository:** [https://github.com/nguyendinhtanloc-Org/aws-workshop/](https://github.com/nguyendinhtanloc-Org/aws-workshop/)
- **Personal Role:** **Member 3 – Data Lakehouse & Athena Iceberg Engineer** *(Nguyen Dinh Tan Loc)*
- **Deployment Status:** End-to-end verified on **Local Docker Harness (LocalStack + MinIO + Iceberg REST + Trino 435)** with **69/69 Unit Tests** & **6/6 Chaos Tests** passing; **AWS CDK (Python)** stacks pass `cdk synth` and are currently being deployed to AWS Staging.

---

## 5-Module Architecture Overview

The platform ingests, processes in real time, and analyzes **Giao Hang Nhanh (GHN)** logistics events on AWS using a **Webhook-first + SQS FIFO + DynamoDB + Serverless Apache Iceberg (Athena v3)** architecture divided into 5 independent modules:

| Module | Owner | Core Responsibilities |
|--------|-------|-----------------------|
| **Module 01** | Member 1 *(Tech Lead & Webhook)* | Docker Compose Harness, API Gateway + HMAC-SHA256 Webhook Receiver, S3 Raw, SQS FIFO, Reconciliation Lambda |
| **Module 02** | Member 2 *(Serving & State Machine)* | Lambda Processor, Two-Level State Machine (`transformer.py`), DynamoDB Orders (`ddb_writer.py`, `< 15 ms`) |
| **Module 03 (Core Focus)** | **Member 3 – Nguyen Dinh Tan Loc** | **Apache Iceberg Medallion Lakehouse (Bronze → Staging → Silver → Gold), Trino/Athena v3 SQL `MERGE INTO`, `OPTIMIZE`/`VACUUM`, AWS CDK `AnalyticsStack` & Step Functions** |
| **Module 04** | Member 4 *(Security & Compliance)* | Law 91/2025/QH15 compliance, KMS CMK, S3 Lifecycle, `orders_masked` View, `redact_order.py` (`REDACTED`) |
| **Module 05** | Member 5 *(QA, Chaos & BI)* | 10,000-order Simulator, 6 Chaos Test Scenarios (`TC-01` → `TC-06`), Amazon QuickSight KPI Dashboard |

---

## 11 Hands-On Chapters

1. [5.1 - Architecture Overview & ADR 005](./5.1-Workshop-overview/) — 5-module architecture & why Athena v3 Serverless Iceberg replaces Glue PySpark
2. [5.2 - Local Docker Environment Setup](./5.2-Prerequisite/) — Python setup & Docker Compose (LocalStack, MinIO, Iceberg REST, Trino 435)
3. [5.3 - Lakehouse Initialization & Apache Iceberg DDL](./5.3-Iceberg-DDL/) — Creating `bronze_staging`, `ghn_analytics`, and partitioned Iceberg tables
4. [5.4 - Bronze Ingestion & Staging Projection](./5.4-Bronze-Staging/) — Immutable raw JSON (`raw_uri`), `quarantine_records`, and idempotent Staging projection
5. [5.5 - Silver Layer & Two-Level State Machine (`MERGE INTO`)](./5.5-Silver-Merge/) — Append-only `order_events` and clock-skew-resistant `orders` upsert
6. [5.6 - Gold KPIs & Maintenance (`OPTIMIZE` / `VACUUM`)](./5.6-Gold-Maintenance/) — Daily KPI aggregation (`delivery_kpis`, `shop_daily_kpis`, `route_kpis`) and `BIN_PACK` compaction
7. [5.7 - Masking Views (Law 91/2025) & QuickSight BI](./5.7-Masking-BI/) — PII masking via `orders_masked` and 7 zero-PII BI KPIs
8. [5.8 - AWS CDK (Python) & Step Functions (`AnalyticsStack`)](./5.8-AWS-CDK/) — Glue Data Catalog, Athena v3 Workgroup, and 2 non-overlapping Step Functions
9. [5.9 - Automated Unit & Chaos Testing](./5.9-Testing/) — Running 69 Unit Tests, `validate_lakehouse.py`, `verify_webhook_replay.py` & 6 Chaos Tests
10. [5.10 - Cost Estimation (~$40/month)](./5.10-Cost/) — Full cost breakdown & keeping Lakehouse compute under $2/month
11. [5.11 - Resource Clean-up](./5.11-Cleanup/) — Stopping local Docker containers and tearing down AWS CDK stacks

---

## System & Lakehouse Architecture

![GHN Logistics Analytics Platform Architecture](/images/2-Proposal/ghn_platform_architecture.svg)

![Module 03 Apache Iceberg Medallion Lakehouse Architecture](/images/2-Proposal/ghn_lakehouse_medallion.svg)
