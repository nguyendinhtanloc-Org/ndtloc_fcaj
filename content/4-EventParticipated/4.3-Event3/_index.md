---
title: "FCJ Workforce Project Review & Data/Observability Sharing"
menuTitle: "FCJ Project & Data Review"
date: 2024-10-01
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# FCJ Workforce Project Review & Data/Observability Sharing

## Event Information

| Field | Details |
|-------|---------|
| **Event Name** | FCJ Workforce Project Review & Data/Observability Technical Sharing |
| **Location** | AWS Office - Bitexco Financial Tower, 2 Hai Trieu Street, District 1, HCMC |
| **Date** | November – December 2026 (On-site office sessions: 03/11, 10/11, 25/11, 27/11 & Week 10) |
| **Role** | Project Presenter / PoC Demonstrator & Technical Contributor |

---

## Event Purpose

- Master advanced curriculum tracks: **Optimizing the System (Reliability, Performance, Cost Optimization)**, **Modernize the Application**, **Container Services**, **Data & Analytics**, and **AI/ML (SageMaker)**.
- Execute live PoC validations, demonstrate project deliverables, and receive mentor sign-off on the **Proposal** and the **11-chapter Workshop**.

---

## Key Highlights

1. **Modern Data Lakehouse & Advanced Cost Analytics:**
   - Built end-to-end analytics pipelines (`Amazon S3 Data Lake -> AWS Glue Crawler & ETL -> Amazon Athena -> Amazon QuickSight`) and connected curated datasets to `Amazon SageMaker`.
2. **Live PoC & Demo of the Telegraf Monitoring System on AWS:**
   - Demonstrated custom OS metric collection (Memory, Disk I/O, Network, CPU) from EC2 via Telegraf to CloudWatch Metrics, long-term archival to S3 Data Lake, and automated SNS alerting.
   - Showcased 100% automated infrastructure provisioning and teardown using **Terraform**.
3. **FCJ Workforce & AWS Well-Architected Alignment:**
   - Discussed metric ingestion interval tuning (`interval = 60s`), metric filtering (`fieldpass`), and S3 Lifecycle Policies to optimize recurring cloud costs.

---

## What I Learned

- Combined **Data Engineering** principles (S3 Data Lake partitioning, Parquet formatting, Athena SQL analytics) with **DevOps/SRE** practices (Observability, Alerting, Terraform IaC).
- Learned how to deliver a complete engineering case study meeting FCJ Workforce standards: well-justified architecture, reproducible code, bilingual documentation, load testing, and community blog sharing.

---

## References

- [Building Data Lake on AWS](https://000035.awsfcaj.com/)
- [Get started with Amazon QuickSight](https://000073.awsfcaj.com/)
- [Get started with Amazon SageMaker](https://000200.awsfcaj.com/)
