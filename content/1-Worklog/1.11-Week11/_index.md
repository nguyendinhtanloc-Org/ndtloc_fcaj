---
title: "Week 11 - Well-Architected Review, Bilingual Synchronization & Presentation Prep"
menuTitle: "Week 11 (10/12 - 16/12)"
date: 2024-10-01
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

# Week 11 - Well-Architected Review, Bilingual Synchronization & Presentation Prep

## Time Period

10/12/2026 - 16/12/2026

---

## Week 11 Objectives

- Review the **Proposal** and **Workshop** architectures against the 5 pillars of the **AWS Well-Architected Framework**.
- Verify 100% bilingual synchronization between Vietnamese (`_index.vi.md`) and English (`_index.md`) pages across the Hugo repository.
- Prepare final presentation notes and demo checklists for the internship wrap-up.

---

## 10/12/2026 (Thursday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. Audited the **GHN Logistics Analytics Platform – Data Lakehouse & Apache Iceberg** Workshop against the first 3 pillars of the **AWS Well-Architected Framework**:
   - **Operational Excellence:** 100% automated infrastructure via **AWS CDK Python** (`AnalyticsStack` + Step Functions), standardized operational runbooks (`docs/runbook.md`), and automated 69 Unit Tests + 6 Chaos Tests.
   - **Security:** Replaced static credentials with EC2 IAM Instance Profiles following Least Privilege principles, enforced S3 Data Lake encryption, and restricted Security Group rules.
   - **Reliability:** Durable long-term metrics archival on Amazon S3 (`99.999999999%` durability) paired with automated real-time threshold notifications via CloudWatch Alarms and Amazon SNS.

### Results
- Enriched the Workshop architecture overview with Well-Architected best practices for operations, security, and reliability.

---

## 11/12/2026 (Friday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. Audited the **Proposal** and **Workshop** designs against the remaining 2 pillars of the **AWS Well-Architected Framework**:
   - **Performance Efficiency:** Leveraged the lightweight Go-based Apache Iceberg & Athena v3 Lakehouse for minimal CPU/RAM overhead on EC2, and used Apache Parquet columnar formatting with `year/month/day` partitioning on S3 for high-speed Amazon Athena queries.
   - **Cost Optimization:** Applied **ADR 005** (Serverless Athena v3 Iceberg `< $2/month` over Glue PySpark), enforced `bytes_scanned_cutoff = 10 GB`, eliminated NAT Gateways, and configured S3 Lifecycle transitions to Glacier after 30 days.

### Results
- Finalized performance and cost optimization justifications in both the Proposal and Section `5.10-Cost` of the Workshop.

---

## 12/12/2026 (Saturday) & 13/12/2026 (Sunday)

**Time:** Weekend off  
**Location:** Home

- Took the weekend off.

---

## 14/12/2026 (Monday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. Verified bilingual content synchronization (VI ↔ EN) across:
   - Home pages (`content/_index.vi.md` & `content/_index.md`)
   - 12-week Worklog entries (`content/1-Worklog/`)
   - Project Proposal pages (`content/2-Proposal/`)
2. Checked all internal navigation links and external documentation URLs to eliminate broken links.

### Results
- Confirmed seamless language switching between Vietnamese and English across Sections 1 and 2.

---

## 15/12/2026 (Tuesday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. Verified bilingual content synchronization (VI ↔ EN) across:
   - Published Blog Posts (`content/3-BlogsPosted/`)
   - Events Participated (`content/4-EventParticipated/`)
   - All 11 chapters of the Workshop (`content/5-Workshop/`)
2. Verified image rendering from `static/images/` using the local Hugo development server (`hugo server -D`).

### Results
- Completed bilingual review across Sections 3, 4, and 5 of the report.

---

## 16/12/2026 (Wednesday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. Prepared the final internship presentation outline and live demo script for the GHN Logistics Analytics Platform (Lakehouse) Workshop (covering architectural decisions, Local Docker Lakehouse demo (Trino 435 + Iceberg), `MERGE INTO`, Chaos Tests, AWS CDK `AnalyticsStack`, cost breakdown, and lessons learned).

### Results
- Completed the final presentation script ahead of Week 12 submission.

---

## Week 11 Summary

### Results Achieved
- Evaluated and aligned the Project Proposal and Workshop with the 5 pillars of the **AWS Well-Architected Framework**.
- Synchronized bilingual Vietnamese and English content across core sections of the Hugo report.
- Prepared the final project presentation and demo checklist.

### Week 12 Plan
- Complete **Section 6. Self-evaluation** and **Section 7. Feedback**.
- Run the final Hugo production build check, push all changes to GitHub, and conclude the 3-month internship.

---

## References

- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [Hugo Multilingual Mode Documentation](https://gohugo.io/content-management/multilingual/)
