---
title: "Week 8 - Container Services, Data & Analytics & Workshop Completion (Part 2)"
menuTitle: "Week 8 (19/11 - 25/11)"
date: 2024-10-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

# Week 8 - Container Services, Data & Analytics & Workshop Completion (Part 2)

## Time Period

19/11/2026 - 25/11/2026

---

## Week 8 Objectives

- Complete all 5 labs in **Container Services - Container Orchestration Mastery** (Lightsail Containers, Amazon EKS, AWS Fargate, CI/CD with CodePipeline & GitHub).
- Complete the remaining 5 chapters of the **GHN Logistics Analytics Platform – Data Lakehouse & Apache Iceberg** Workshop (**Sections 5.7 through 5.11**: Masking View & QuickSight BI, AWS CDK `AnalyticsStack`, Unit & Chaos Testing, Cost Estimation, Clean-up).
- Attend the on-site session at the AWS office on **25/11** to study **Data & Analytics** (Data Lakes & Analytics Services on AWS) and demo the Workshop to mentors.

---

## 19/11/2026 (Thursday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. Started **Container Services - Container Orchestration Mastery**:
   - [Getting Started with Amazon Lightsail Containers (Amazon Lightsail)](https://000046.awsfcaj.com/vi/)
   - [Get started with Amazon EKS](https://000126.awsfcaj.com/vi/)
2. Deployed containerized web services on **Amazon Lightsail Containers**.
3. Provisioned a managed Kubernetes cluster on **Amazon EKS** using `eksctl`, configured `kubectl`, and deployed Kubernetes Deployments, Services, and Ingress resources.

### Results
- Understood the Amazon EKS Control Plane and Managed Node Group architecture.

---

## 20/11/2026 (Friday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. Completed the remaining 3 labs in **Container Services**:
   - [CI/CD with CodePipeline](https://000152.awsfcaj.com/vi/)
   - [Monolith to Microservices with Docker and AWS Fargate](https://000067.awsfcaj.com/vi/)
   - [CI/CD on EKS with CodePipeline and GitHub](https://000062.awsfcaj.com/vi/)
2. Decomposed a monolithic application into containerized microservices running on **AWS Fargate** (serverless container compute without managing underlying EC2 nodes).
3. Integrated a GitHub repository with **AWS CodePipeline** and **AWS CodeBuild** to automatically build Docker images, push them to Amazon ECR, and perform rolling updates on **Amazon EKS**.

### Results
- Completed all 5/5 labs in **Container Services**.
- Mastered the operational differences between EC2 Node Groups and serverless AWS Fargate deployments.

---

## 21/11/2026 (Saturday) & 22/11/2026 (Sunday)

**Time:** Weekend off  
**Location:** Home

- Took the weekend off and reviewed `cdk/stacks/analytics_stack.py` (AWS CDK Python).

---

## 23/11/2026 (Monday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. **Implemented and authored Workshop Documentation (Sections 5.7 – 5.8)** in `content/5-Workshop/`:
   - [5.7 - Masking View & QuickSight BI](../../5-Workshop/5.7-Masking-BI/): Connected zero-PII Gold tables and `ghn_analytics.orders_masked` (Law 91/2025/QH15) to 7 operational BI KPIs (`FADR`, `Return Rate`, `OTDR`, `Lead Time`, `Shop Leaderboard`, `Route Heatmap`).
   - [5.8 - AWS CDK & Step Functions](../../5-Workshop/5.8-AWS-CDK/): Completed `cdk/stacks/analytics_stack.py` provisioning AWS Glue Data Catalog, Athena v3 Workgroup (`bytes_scanned_cutoff = 10 GB`), and 2 Step Functions (`LakehouseCurationStateMachine`, `LakehouseMaintenanceStateMachine`).

### Results
- Completed zero-PII BI KPI queries and passed all CDK template assertions (`tests/test_analytics_stack.py`) plus `cdk synth`.

---

## 24/11/2026 (Tuesday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. **Implemented and authored Workshop Documentation (Sections 5.9 – 5.11)** in `content/5-Workshop/`:
   - [5.9 - Testing & Chaos Suite](../../5-Workshop/5.9-Testing/): Verified **69/69 Unit Tests** (`python3 run_tests.py`), Lakehouse projection tests (`tests/test_lakehouse_projection.py`), and **6 Chaos Test scenarios (`TC-01` → `TC-06`)** on the Docker Harness.
   - [5.10 - Cost Estimation](../../5-Workshop/5.10-Cost/): Created a monthly cost breakdown across EC2, CloudWatch Metrics/Logs, S3, and SNS along with optimization best practices.
   - [5.11 - Clean-up](../../5-Workshop/5.11-Cleanup/): Documented teardown steps for local Docker (`docker compose down -v`) and AWS CDK stacks (`cdk destroy --all`).

### Results
- Completed all 11/11 chapters of the **Workshop: GHN Logistics Analytics Platform – Data Lakehouse & Apache Iceberg** ahead of tomorrow's mentor review at the office (25/11).

---

## 25/11/2026 (Wednesday) - AWS Office Visit (Session 8)

**Time:** 09:00 - 17:00  
**Location:** AWS Office - Bitexco Financial Tower, HCMC

### Work Done
1. **Hands-on Learning at the Office (Morning):**
   - Studied core modules of the Data Engineering specialization—**Data & Analytics (Modern Data Platform Engineering)**:
     - [Building Data lake on AWS](https://000035.awsfcaj.com/)
     - [Build Datalake with your data](https://000070.awsfcaj.com/)
     - [Data Analytics Services on AWS](https://000072.awsfcaj.com/)
2. **Practical Implementation:**
   - Ingested custom datasets into an **Amazon S3 Data Lake**, organized multi-zone storage (Raw / Processed / Curated), and converted records into columnar Apache Parquet format.
   - Used **AWS Glue ETL Jobs** to clean and transform data, updated schemas in the **AWS Glue Data Catalog**, and executed analytical queries using **Amazon Athena**.
3. **Project Demo & Review with Mentors at the Office (Afternoon):**
   - Demonstrated all 11 sections of the **GHN Logistics Analytics Platform – Data Lakehouse & Apache Iceberg** Workshop and reviewed the **Proposal** Data Lake architecture with mentors.
   - Discussed extending the Workshop's S3 Data Lake archive (Section 5.5) with **AWS Glue + Amazon Athena + Amazon QuickSight** for long-term historical trend analysis.
   - Received positive mentor feedback on the completeness of the 11 Workshop chapters (including AWS CDK Python `AnalyticsStack`, 69 Unit Tests / 6 Chaos Tests, and ~$40/month Cost Estimation) and noted next steps: polish bilingual pages and publish the 3rd community blog post.

### Results
- Completed 3/4 core labs in **Data & Analytics**.
- Passed the technical mentor review for both the Workshop and Proposal deliverables.

---

## Week 8 Summary

### Results Achieved
- Attended Session 8 at the AWS office (25/11/2026).
- Completed all 5 labs in **Container Services** (`000046`, `000126`, `000152`, `000067`, `000062`) and 3 core labs in **Data & Analytics** (`000035`, `000070`, `000072`).
- Finished all 11/11 chapters of the **Workshop** and completed the mentor review at the office.

### Week 9 Plan
- Attend the on-site session at the AWS office on **27/11**.
- Complete the final *Data & Analytics* module: **Amazon QuickSight** (`000073`) and the **AI/ML Service on AWS** module: **Amazon SageMaker** (`000200`).
- Write and publish **Blog Post 3** to the AWS community to complete all 3 required blog posts.

---

## References

- [Getting Started with Amazon Lightsail Containers](https://000046.awsfcaj.com/vi/)
- [Get started with Amazon EKS](https://000126.awsfcaj.com/vi/)
- [CI/CD with CodePipeline](https://000152.awsfcaj.com/vi/)
- [Monolith to Microservices with Docker and AWS Fargate](https://000067.awsfcaj.com/vi/)
- [CI/CD on EKS with CodePipeline and GitHub](https://000062.awsfcaj.com/vi/)
- [Building Data lake on AWS](https://000035.awsfcaj.com/)
- [Build Datalake with your data](https://000070.awsfcaj.com/)
- [Data Analytics Services on AWS](https://000072.awsfcaj.com/)
