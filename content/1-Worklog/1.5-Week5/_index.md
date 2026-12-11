---
title: "Week 5 - Security, Reliability & Finalizing Proposal / Workshop Outline"
menuTitle: "Week 5 (29/10 - 04/11)"
date: 2024-10-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

# Week 5 - Security, Reliability & Finalizing Proposal / Workshop Outline

## Time Period

29/10/2026 - 04/11/2026

---

## Week 5 Objectives

- Complete all modules in the **Security** pillar (6 labs) and **Reliability** pillar (3 labs) of **Optimizing the System - Mastering Cloud Excellence**.
- Attend 2 on-site sessions at the AWS office (**30/10** and **03/11**) for hands-on security and multi-VPC networking practice as well as mentor reviews.
- Finalize the security architecture, reliability design, **Proposal** documents, and the 11-part outline for the **Monitoring & Observability with GHN Lakehouse (Apache Iceberg) on AWS** Workshop.

---

## 29/10/2026 (Thursday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. Started the **Security** pillar in **Optimizing the System**:
   - [Set Single Sign-On (Amazon SSO) for the Organization](https://000012.awsfcaj.com/)
   - [Limit User Permissions with IAM Permission Boundary](https://000030.awsfcaj.com/)
2. Studied multi-account governance with **AWS Organizations** and centralized authentication via **AWS IAM Identity Center (Amazon SSO)**.
3. Configured **IAM Permission Boundaries** to enforce maximum allowable permissions for IAM Users and Roles, preventing privilege escalation when delegating role creation.

### Results
- Understood the permission intersection model between Identity-based Policies and Permission Boundaries.
- Prepared the AWS environment for advanced security labs at the office on 30/10.

---

## 30/10/2026 (Friday) - AWS Office Visit (Session 5)

**Time:** 09:00 - 17:00  
**Location:** AWS Office - Bitexco Financial Tower, HCMC

### Work Done
1. **Hands-on Learning at the Office (Morning):**
   - Completed the remaining labs in the **Security** pillar:
     - [Limiting Role Transfer by Condition](https://000044.awsfcaj.com/)
     - [Check security benchmarks with AWS Security Hub](https://000018.awsfcaj.com/)
     - [Securing Applications and APIs with Web Application Firewall (AWS WAF)](https://000026.awsfcaj.com/)
     - [Key Management with Key Management Service (AWS KMS)](https://000033.awsfcaj.com/)
2. **Practical Implementation:**
   - Enforced `Condition` blocks on `iam:PassRole` policies to tightly restrict which AWS services can assume specific IAM Roles.
   - Enabled **AWS Security Hub** to evaluate account security posture against the **CIS AWS Foundations Benchmark**.
   - Configured **AWS WAF** Web ACLs to mitigate SQL Injection, XSS, and volumetric attacks, and created Customer Managed Keys (CMKs) in **AWS KMS** to encrypt S3 and EBS storage.
3. **Project Discussion at the Office (Afternoon):**
   - Reviewed security architecture for the Proposal and Workshop with mentors:
     - Scoped the Apache Iceberg & Athena v3 Lakehouse IAM Role strictly to `cloudwatch:PutMetricData`, `logs:PutLogEvents`, and `s3:PutObject` on specific bucket prefixes.
     - Enforced Server-Side Encryption (SSE-S3 / SSE-KMS) and S3 Block Public Access across all Data Lake buckets.

### Results
- Completed all 6/6 labs in the **Security** pillar.
- Hardened IAM policies and S3 Data Lake security designs for both the Proposal and Workshop.

---

## 31/10/2026 (Saturday) & 01/11/2026 (Sunday)

**Time:** Weekend off  
**Location:** Home

- Took the weekend off and reviewed documentation on AWS Backup, VPC Peering, and AWS Transit Gateway.

---

## 02/11/2026 (Monday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. Started the **Reliability** pillar in **Optimizing the System**:
   - [Implement a system backup plan with AWS Backup](https://000013.awsfcaj.com/)
2. Configured automated **Backup Plans** (Daily/Weekly schedules), **Backup Vaults**, and lifecycle retention rules for EC2, EBS, and RDS resources.
3. Studied **RTO (Recovery Time Objective)** and **RPO (Recovery Point Objective)** metrics for resilient system design.

### Results
- Built a centralized backup automation plan with AWS Backup.
- Incorporated RTO/RPO targets into the Proposal's disaster recovery section.

---

## 03/11/2026 (Tuesday) - AWS Office Visit (Session 6)

**Time:** 09:00 - 17:00  
**Location:** AWS Office - Bitexco Financial Tower, HCMC

### Work Done
1. **Hands-on Learning at the Office (Morning):**
   - Completed the remaining 2 labs of the **Reliability** pillar:
     - [Linking Virtual Private Clouds (VPCs) with VPC Peering](https://000019.awsfcaj.com/)
     - [Centrally manage connections with AWS Transit Gateway](https://000020.awsfcaj.com/)
2. **Practical Implementation:**
   - Established **VPC Peering** connections between non-overlapping VPC CIDRs and updated bidirectional Route Tables for private IP communication.
   - Deployed **AWS Transit Gateway** in a Hub-and-Spoke topology to simplify multi-VPC routing compared to full-mesh VPC Peering.
3. **Project Discussion at the Office (Afternoon):**
   - Finalized the two Proposal documents in `content/2-Proposal/`:
     - [PROPOSAL: GHN Logistics Analytics Platform](../../2-Proposal/../2-Proposal/)
     - [PROPOSAL: Module 03: Data Lakehouse & Apache Iceberg (Member 3)](../../2-Proposal/../2-Proposal/)
   - Approved the 11-section structure for the **Workshop: Monitoring & Observability System with GHN Lakehouse (Apache Iceberg) on AWS** (Sections 5.1 Overview through 5.11 Clean-up) with mentors.

### Results
- Completed all 3/3 labs in the **Reliability** pillar.
- Finalized the Proposal documentation and the 11-part Workshop structure.

---

## 04/11/2026 (Wednesday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. Added architecture diagrams (`edge_architecture.jpeg`, `platform_architecture.jpeg`) and detailed cost tables into `content/2-Proposal/` and `static/images/2-Proposal/`.
2. Created the directory skeleton for all 11 Workshop chapters inside `content/5-Workshop/` (both Vietnamese and English versions).

### Results
- Completed the Proposal files in the Hugo repository.
- Initialized the complete chapter hierarchy for the Workshop.

---

## Week 5 Summary

### Results Achieved
- Attended 2 on-site sessions at the AWS office (30/10 and 03/11).
- Completed 9 labs across the **Security** (`000012`, `000030`, `000044`, `000018`, `000026`, `000033`) and **Reliability** (`000013`, `000019`, `000020`) pillars.
- Finalized the Proposal documents and the 11-chapter Workshop outline with mentors.

### Week 6 Plan
- Attend the on-site session at the AWS office on **10/11**.
- Complete the final two pillars of *Optimizing the System*: **Performance** (Docker, ECS, CodePipeline, Storage Gateway, FSx, Data Lake, DynamoDB) and **Optimizing Costs** (Savings Plans/RI, EC2 Right-sizing, Cost Visualization, Glue & Athena Cost Analysis).
- Prototype the Apache Iceberg & Athena v3 Lakehouse setup on EC2 and publish **Blog Post 2** to the AWS community.

---

## References

- [Set Single Sign-On (Amazon SSO) for the Organization](https://000012.awsfcaj.com/)
- [Limit User Permissions with IAM Permission Boundary](https://000030.awsfcaj.com/)
- [Limiting Role Transfer by Condition](https://000044.awsfcaj.com/)
- [Check security benchmarks with AWS Security Hub](https://000018.awsfcaj.com/)
- [Securing Applications and APIs with AWS WAF](https://000026.awsfcaj.com/)
- [Key Management with AWS KMS](https://000033.awsfcaj.com/)
- [Implement a system backup plan with AWS Backup](https://000013.awsfcaj.com/)
- [Linking VPCs with VPC Peering](https://000019.awsfcaj.com/)
- [Centrally manage connections with AWS Transit Gateway](https://000020.awsfcaj.com/)
