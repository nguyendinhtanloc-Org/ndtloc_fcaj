---
title: "Week 4 - Database Migration, Cloud Operations (Operate), Proposal & Blog 1"
menuTitle: "Week 4 (22/10 - 28/10)"
date: 2024-10-01
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

# Week 4 - Database Migration, Cloud Operations (Operate), Proposal & Blog 1

## Time Period

22/10/2026 - 28/10/2026

---

## Week 4 Objectives

- Complete the **Migrate to AWS** module with the database migration lab using **AWS DMS** and **AWS SCT**.
- Complete all 7 modules in the **Operate (Operational Excellence)** pillar of **Optimizing the System**: AWS Lambda automation, CloudWatch & Grafana, Tag & Resource Groups, AWS Systems Manager (SSM), and AWS CloudFormation.
- Attend the on-site session at the AWS office on **23/10** for hands-on practice and Project/Workshop discussions.
- Draft the **Proposal** documentation and publish **Blog Post 1** to the AWS community.

---

## 22/10/2026 (Thursday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. Studied and practiced cloud database migration in **Migrate to AWS**:
   - [Database Migration with AWS Database Migration Service (DMS) and Schema Conversion Tool (SCT)](https://000043.awsfcaj.com/)
2. Learned heterogeneous database schema assessment and conversion workflows using **AWS Schema Conversion Tool (SCT)**.
3. Configured a **DMS Replication Instance**, Source/Target Endpoints, and a Database Migration Task (Full Load + ongoing CDC - Change Data Capture) for minimal-downtime migration.

### Results
- Completed the entire **Migrate to AWS** module (2/2 labs: `000014` and `000043`).
- Understood AWS DMS Change Data Capture (CDC) replication and its role in streaming transactional database changes into a Data Lake.

---

## 23/10/2026 (Friday) - AWS Office Visit (Session 4)

**Time:** 09:00 - 17:00  
**Location:** AWS Office - Bitexco Financial Tower, HCMC

### Work Done
1. **Hands-on Learning at the Office (Morning):**
   - Started **Optimizing the System (Mastering Cloud Excellence) - Operate Pillar**:
     - [Automated server shutdown and Slack messaging with AWS Lambda](https://000022.awsfcaj.com/)
     - [Create System Monitor with Amazon Cloudwatch and Grafana](https://000029.awsfcaj.com/)
     - [Manage resources in groups with Tag and Resource Groups](https://000027.awsfcaj.com/)
     - [Manage EC2 service access with Tag through IAM](https://000028.awsfcaj.com/)
2. **Practical Implementation:**
   - Built an **AWS Lambda** function triggered by Amazon EventBridge schedules to automatically stop non-production EC2 instances after hours and send notifications to Slack via Webhook.
   - Integrated **Amazon CloudWatch** with **Grafana** to visualize infrastructure metrics on unified dashboards.
   - Implemented a **Tagging Strategy** (`Environment`, `Project`, `Owner`), organized assets with **AWS Resource Groups**, and enforced **Attribute-Based Access Control (ABAC)** in IAM policies based on resource tags.
3. **Project Discussion at the Office (Afternoon):**
   - Discussed with mentors how to apply lessons from `000029` (CloudWatch Monitoring) and `000027` (Resource Tagging) to the **GHN Logistics Analytics Platform – Data Lakehouse & Apache Iceberg** Workshop.
   - Reviewed data ingestion flows and S3 Parquet partitioning strategies for the **Proposal (GHN Logistics Analytics Platform (Webhook-first + SQS FIFO + Apache Iceberg))**.

### Results
- Mastered operational automation with Lambda, tag-based governance (ABAC), and observability dashboards with CloudWatch and Grafana.
- Standardized resource tagging conventions (`Environment = Dev/Prod`, `Service = Monitoring`) for the Workshop infrastructure.

---

## 24/10/2026 (Saturday) & 25/10/2026 (Sunday)

**Time:** Weekend off  
**Location:** Home

- Took the weekend off and reviewed AWS Systems Manager and Infrastructure as Code concepts.

---

## 26/10/2026 (Monday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. Studied and practiced centralized fleet management and secure shell access without opening inbound SSH ports:
   - [Service management and task automation using AWS System Manager](https://000031.awsfcaj.com/)
   - [Working with AWS System Manager - Session Manager](https://000058.awsfcaj.com/)
2. Attached the `AmazonSSMManagedInstanceCore` IAM Role to EC2 instances to connect directly via browser using **SSM Session Manager** without exposing port 22 or managing SSH keys.
3. Executed fleet-wide commands across multiple EC2 instances using **SSM Run Command** and explored automated patching with **Patch Manager**.

### Results
- Eliminated the need for public SSH ports and Bastion Hosts by adopting AWS Systems Manager Session Manager.
- Learned how to automate agent deployment (such as GHN Lakehouse (Apache Iceberg) or CloudWatch Agent) across EC2 fleets using SSM Run Command.

---

## 27/10/2026 (Tuesday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. Completed the final module of the **Operate** pillar—declarative infrastructure automation:
   - [Initialize Infrastructure as Code with AWS CloudFormation](https://000037.awsfcaj.com/)
2. Studied **AWS CloudFormation** template anatomy (`Parameters`, `Resources`, `Outputs`), stack creation, Change Sets, and automated rollback behavior.
3. Compared raw AWS CloudFormation YAML with **AWS CDK (Python)** in preparation for authoring `AnalyticsStack` (Section 5.8) of the GHN Lakehouse project.

### Results
- Completed all 7/7 labs in the **Operate** pillar of *Optimizing the System*.
- Gained practical Infrastructure as Code (IaC) skills for reproducible environment provisioning.

---

## 28/10/2026 (Wednesday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. **Proposal Drafting:**
   - Authored detailed sections covering the Problem Statement, Business & Technical Objectives, System Architecture, and Data Pipeline in `content/2-Proposal/`.
2. **Published Blog Post 1 to the AWS Community:**
   - Authored and published the first Data Engineering blog post: **"AWS Glue - ETL for Beginners"** to the AWS Study Group community.
   - **Post Link:** [AWS Glue - ETL for Beginners](https://www.facebook.com/share/p/1CkAXpZ1RC/)

### Results
- Completed the detailed first draft of the Proposal.
- Successfully published **Blog Post 1 (1/3)** on the AWS community.

---

## Week 4 Summary

### Results Achieved
- Attended Session 4 at the AWS office (23/10/2026).
- Completed the Database Migration lab (`000043`) and all 7 labs in the **Operate** pillar (`000022`, `000029`, `000027`, `000028`, `000031`, `000058`, `000037`).
- Drafted the project Proposal and published **Blog Post 1/3** to the AWS community.

### Week 5 Plan
- Attend 2 on-site sessions at the AWS office on **30/10** and **03/11**.
- Complete the **Security** pillar (SSO, IAM Permission Boundary, Role Condition, Security Hub, WAF, KMS) and **Reliability** pillar (AWS Backup, VPC Peering, Transit Gateway).
- Review and finalize the Proposal and Workshop outline with mentors at the office.

---

## References

- [Database Migration with AWS DMS and SCT](https://000043.awsfcaj.com/)
- [Automated server shutdown and Slack messaging with AWS Lambda](https://000022.awsfcaj.com/)
- [Create System Monitor with Amazon Cloudwatch and Grafana](https://000029.awsfcaj.com/)
- [Manage resources in groups with Tag and Resource Groups](https://000027.awsfcaj.com/)
- [Manage EC2 service access with Tag through IAM](https://000028.awsfcaj.com/)
- [Service management and task automation using AWS System Manager](https://000031.awsfcaj.com/)
- [Working with AWS System Manager - Session Manager](https://000058.awsfcaj.com/)
- [Initialize Infrastructure as Code with AWS CloudFormation](https://000037.awsfcaj.com/)
- [AWS Community Blog Post 1](https://www.facebook.com/share/p/1CkAXpZ1RC/)
