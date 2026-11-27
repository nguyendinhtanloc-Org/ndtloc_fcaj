---
title: "Proposal - Project Proposal"
menuTitle: "Project Proposal"
date: 2024-10-01
weight: 3
chapter: false
pre: " <b> 2. </b> "
---

# Proposal - Internship & Workshop Project Proposal

## 1. Project Overview

During the **AWS First Cloud AI Journey (FCAJ)** internship in the **Data Engineering** track, our team and I researched and designed cloud data analytics and infrastructure observability solutions on AWS:

1. **Primary Hands-on Workshop Project:** [Monitoring & Observability System with Telegraf on AWS](../5-Workshop/) — Building an end-to-end observability pipeline that collects granular OS/application metrics from EC2 instances using the Telegraf Agent, streams real-time metrics to **Amazon CloudWatch**, archives long-term logs into an **Amazon S3 Data Lake**, triggers automated alerts via **Amazon SNS**, and provisions 100% of the infrastructure using **Terraform (Infrastructure as Code)**.
2. **In-depth Data Platform Architecture Proposals:**
   - **Proposal 1:** **GHN Logistics Analytics Platform** — Ingesting, transforming, and analyzing delivery logistics data from GHN APIs using a Medallion Data Lakehouse architecture (Bronze / Silver / Gold) integrated with Machine Learning for delivery performance prediction.
   - **Proposal 2:** **Real-time Social Media Brand Intelligence Platform** — Real-time social media ingestion and sentiment analysis platform on AWS.

---

## 2. Project Objectives

### Technical Objectives
- **Automated Data & Metrics Ingestion:** Collect granular system metrics (CPU, Memory, Disk I/O, Network) and operational datasets continuously with low latency (< 60 seconds).
- **Tiered Data Lake Storage (Medallion Architecture):** Organize datasets on **Amazon S3** using time-based partitioning (`year/month/day`), columnar **Apache Parquet** compression, and **S3 Lifecycle Policies** for cost-effective long-term retention.
- **Proactive Monitoring & Alerting:** Visualize operational health on **CloudWatch Dashboards / Amazon QuickSight** and dispatch automated threshold alerts via **Amazon SNS**.
- **Infrastructure as Code (IaC):** Automate 100% of resource provisioning and teardown using **Terraform** for reproducibility and zero configuration drift.

### Business & Operational Objectives
- Reduce Mean Time to Detect (MTTD) infrastructure bottlenecks and data anomalies from hours to under **1–2 minutes**.
- Maintain strict cloud cost governance through serverless/managed services and **AWS Budgets** threshold alerts.

---

## 3. Project Scope

| Category | In-Scope | Out-of-Scope |
|----------|----------|--------------|
| **Networking & Security** | Amazon VPC, Public/Private Subnets, Security Groups, IAM Roles (Least Privilege) | Physical on-premises AWS Direct Connect circuits |
| **Ingestion & Observability** | EC2, Telegraf Agent, CloudWatch Custom Metrics, CloudWatch Logs, CloudWatch Alarms, Amazon SNS | Paid third-party commercial APM SaaS (Datadog, New Relic) |
| **Storage & Analytics** | Amazon S3 Data Lake (Bronze/Silver/Gold), S3 Lifecycle, AWS Glue Data Catalog, Amazon Athena, QuickSight | Legacy on-premises Data Warehouse appliances |
| **Automation (IaC)** | Terraform scripts (`main.tf`, `variables.tf`, `outputs.tf`) for automated deployment and cleanup | Multi-cloud deployments (GCP/Azure) |

---

## 4. System Architecture

### 4.1 Data & Analytics Platform Architecture
![Platform Architecture](/images/2-Proposal/platform_architecture.jpeg)

![Edge & Ingestion Architecture](/images/2-Proposal/edge_architecture.jpeg)

### 4.2 Workshop Architecture: Monitoring & Observability with Telegraf on AWS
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

## 5. Implementation Timeline (12 Weeks)

| Phase | Timeline | Key Activities | Status |
|-------|----------|----------------|--------|
| **Phase 1: Foundations & Discovery** | Week 1 – Week 3 | Completed AWS Foundation labs (Budgets, IAM, VPC, EC2, S3, RDS, CloudWatch); researched business problems and discussed concepts with mentors at the AWS office | ✅ Completed |
| **Phase 2: Architecture Design & Proposal** | Week 4 – Week 5 | Studied Migration, Operate, Security, Reliability pillars; finalized architecture diagrams, cost estimates, and the 11-chapter Workshop outline | ✅ Completed |
| **Phase 3: PoC & Workshop Development** | Week 6 – Week 8 | Studied Performance, Cost Optimization, Application Modernization, Containers, Data & Analytics; built Telegraf PoC, authored Terraform scripts, and wrote all 11 Workshop chapters | ✅ Completed |
| **Phase 4: E2E Verification & Wrap-up** | Week 9 – Week 12 | Studied QuickSight & SageMaker; executed End-to-End testing, Well-Architected review, bilingual synchronization, and final report submission | ✅ Completed |

---

## 6. Estimated Cost

Monthly cost estimation in **ap-southeast-1 (Singapore)** for the PoC / Workshop environment:

| AWS Service | Configuration | Estimated Monthly Cost (USD) | Notes |
|-------------|---------------|------------------------------|-------|
| **Amazon EC2** | 1 x `t2.micro` / `t3.micro` (Linux) | $0.00 – $8.50 | Free up to 750 hours/month under AWS Free Tier |
| **Amazon CloudWatch Metrics** | ~10 Custom Metrics from Telegraf (`interval = 60s`) | ~$3.00 | $0.30 / custom metric / month |
| **Amazon CloudWatch Logs & Dashboards** | < 5 GB logs ingested, 1 Dashboard (≤ 50 metrics) | $0.00 – $1.50 | Covered by AWS Free Tier (5 GB logs + 3 Dashboards) |
| **Amazon S3 (Data Lake)** | < 5 GB metric/log storage + Lifecycle transition to Glacier | ~$0.12 | $0.023 / GB (S3 Standard) |
| **Amazon SNS** | Email notifications (< 1,000 emails/month) | $0.00 | First 1,000 email notifications are free |
| **AWS Glue & Amazon Athena** | Ad-hoc analytical SQL queries over S3 Data Lake | ~$1.00 – $2.50 | $5.00 / TB scanned (minimized via Parquet compression) |
| **Total Estimated Cost** | | **~$4.12 – $15.62 / month** | Well within student internship budget |

---

## 7. Risks and Mitigation

| Risk | Severity | Root Cause | Mitigation Strategy |
|------|----------|------------|---------------------|
| **Unexpected CloudWatch Custom Metric charges** | Medium | High-frequency collection (`10s`) or unfiltered OS metrics from Telegraf | Configure `interval = "60s"`, use `fieldpass` to whitelist essential metrics, and enforce **AWS Budgets** alerts at 50%, 80%, and 100% thresholds |
| **Permission errors pushing data to CloudWatch / S3** | Medium | Missing IAM permissions or misconfigured static credentials | Attach a Least-Privilege **IAM Role & Instance Profile** directly to EC2 instead of hard-coding Access Keys |
| **Orphaned resources left running after practice** | High | Manual console provisioning without tracking | Provision and tear down all resources via **Terraform** (`terraform destroy`) and audit regularly with AWS Cost Explorer |

---

## References

- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
- [Telegraf Documentation](https://docs.influxdata.com/telegraf/)
- [Amazon CloudWatch Pricing](https://aws.amazon.com/cloudwatch/pricing/)
- [AWS Pricing Calculator](https://calculator.aws/)
