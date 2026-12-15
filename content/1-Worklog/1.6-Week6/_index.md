---
title: "Week 6 - Performance, Cost Optimization, GHN Lakehouse (Apache Iceberg) PoC & Blog 2"
menuTitle: "Week 6 (05/11 - 11/11)"
date: 2024-10-01
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

# Week 6 - Performance, Cost Optimization, GHN Lakehouse (Apache Iceberg) PoC & Blog 2

## Time Period

05/11/2026 - 11/11/2026

---

## Week 6 Objectives

- Complete the final two pillars of **Optimizing the System**: **Performance** (8 labs) and **Optimizing Costs** (4 labs).
- Attend the on-site session at the AWS office on **10/11** to practice advanced cost analysis using **AWS Glue & Amazon Athena** and discuss Workshop cost optimization with mentors.
- Build a Proof of Concept (PoC) of the Apache Iceberg & Athena v3 Lakehouse on EC2 and publish **Blog Post 2** to the AWS community.

---

## 05/11/2026 (Thursday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. Started the **Performance** pillar in **Optimizing the System**:
   - [Deploy Applications with Docker](https://000015.awsfcaj.com/)
   - [Deploy Applications to Amazon Elastic Container Service (Amazon ECS)](https://000016.awsfcaj.com/)
2. Packaged sample applications into Docker container images, pushed them to **Amazon ECR (Elastic Container Registry)**, and deployed Task Definitions and Services on **Amazon ECS**.

### Results
- Mastered application containerization with Docker and cluster management on Amazon ECS.

---

## 06/11/2026 (Friday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. Practiced CI/CD automation and high-performance storage solutions in the **Performance** pillar:
   - [Deploy Applications with AWS CodePipeline](https://000017.awsfcaj.com/)
   - [Automating Application Deployment AWS CodePipeline](https://000023.awsfcaj.com/)
   - [Store unlimited data on AWS with File Storage Gateway](https://000024.awsfcaj.com/)
   - [Implement Universal Repository for Windows using FSx](https://000025.awsfcaj.com/)
2. Connected Source, Build (CodeBuild), and Deploy stages into an automated delivery pipeline using **AWS CodePipeline**.
3. Explored hybrid cloud storage with **AWS Storage Gateway** and managed Windows file shares with **Amazon FSx**.

### Results
- Built an automated CI/CD pipeline triggered by repository commits.
- Understood how on-premises environments integrate seamlessly with Amazon S3 via File Storage Gateway.

---

## 07/11/2026 (Saturday) & 08/11/2026 (Sunday)

**Time:** Weekend off  
**Location:** Home

- Took the weekend off and reviewed documentation on AWS Data Lake architectures and Amazon DynamoDB.

---

## 09/11/2026 (Monday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. Completed the final 2 labs of the **Performance** pillar (closely aligned with Data Engineering):
   - [Building Data lake on AWS](https://000035.awsfcaj.com/)
   - [Advanced Architecture with Amazon DynamoDB](https://000039.awsfcaj.com/)
2. Built an S3-based **Data Lake** integrated with **AWS Glue Data Catalog**, **AWS Glue Crawlers**, and serverless SQL querying via **Amazon Athena**.
3. Studied DynamoDB Single-Table Design, Partition/Sort keys, GSI/LSI, DynamoDB Streams, and in-memory caching with DAX.

### Results
- Completed all 8/8 labs in the **Performance** pillar.
- Implemented the `S3 -> AWS Glue Crawler -> Glue Data Catalog -> Amazon Athena` pipeline, which directly supports both the Proposal and the S3 Data Lake component of the Workshop.

---

## 10/11/2026 (Tuesday) - AWS Office Visit (Session 7)

**Time:** 09:00 - 17:00  
**Location:** AWS Office - Bitexco Financial Tower, HCMC

### Work Done
1. **Hands-on Learning at the Office (Morning):**
   - Completed all 4 labs in the **Optimizing Costs** pillar:
     - [Optimize cost with Savings Plans, Reserved Instance, Reserved DB Instance](https://000042.awsfcaj.com/)
     - [Choose the right serving size for Amazon EC2 Resource Optimization](https://000032.awsfcaj.com/)
     - [Visualize Cost of Usage on AWS](https://000034.awsfcaj.com/)
     - [Advanced usage cost analysis with AWS Glue and Amazon Athena](https://000040.awsfcaj.com/)
2. **Practical Implementation:**
   - Analyzed commitment discounts using **Savings Plans** and **Reserved Instances (RIs)**, and evaluated instance right-sizing with **AWS Compute Optimizer**.
   - Exported the **AWS Cost and Usage Report (CUR)** to Amazon S3, cataloged it with **AWS Glue**, and executed granular SQL cost queries in **Amazon Athena**.
3. **Project Discussion & PoC Testing at the Office (Afternoon):**
   - Built a working Proof of Concept (PoC) for Module 03 (Lakehouse) at the office: started the Docker Compose harness (Trino 435 + MinIO + Iceberg REST + LocalStack), initialized Apache Iceberg tables (`sql/06_create_local_lakehouse.sql`), and tested `MERGE INTO` from `bronze_staging` into `silver.orders`.
   - Discussed **ADR 005** (Lakehouse cost optimization) with mentors: choosing serverless **Amazon Athena v3 `MERGE INTO`** on Apache Iceberg over scheduled AWS Glue PySpark clusters—reducing Lakehouse compute from `$30–$60/month` to **under `$2/month`**—paired with S3 Lifecycle Policies transitioning `S3 Raw` to Glacier after 30 days.

### Results
- Completed the entire **Optimizing the System - Mastering Cloud Excellence** module across all 5 pillars (Operate, Security, Reliability, Performance, Optimizing Costs).
- Verified the end-to-end GHN Lakehouse (Apache Iceberg)-to-CloudWatch PoC and gathered mentor insights for **Section 5.10 - Cost Estimation** of the Workshop.

---

## 11/11/2026 (Wednesday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. Documented the SQL DDL/DML scripts (`sql/01`–`sql/04`) and `init_lakehouse_local.py` workflow validated during yesterday's office PoC.
2. **Published Blog Post 2 to the AWS Community:**
   - Authored and shared the second Data Engineering blog post: **"AWS Glue vs AWS Lambda - Which One Should You Choose for Your ETL Workload?"** with the AWS Study Group community.
   - **Post Link:** [AWS Glue vs AWS Lambda - Which One Should You Choose for Your ETL Workload?](https://www.facebook.com/share/p/1MEdvLQcVQ/)

### Results
- Prepared production-ready GHN Lakehouse (Apache Iceberg) configuration snippets for the Workshop guide.
- Successfully published **Blog Post 2 (2/3)** on the AWS community.

---

## Week 6 Summary

### Results Achieved
- Attended Session 7 at the AWS office (10/11/2026).
- Completed 12 labs across the **Performance** (`000015`, `000016`, `000017`, `000023`, `000024`, `000025`, `000035`, `000039`) and **Optimizing Costs** (`000042`, `000032`, `000034`, `000040`) pillars.
- Validated the technical PoC for the *GHN Logistics Analytics Platform – Data Lakehouse & Apache Iceberg* Workshop and published **Blog Post 2/3**.

### Week 7 Plan
- Study **Modernize the Application - Cloud-Native Application Transformation** (17 labs covering Microservices, Step Functions, and Serverless architectures with Lambda, API Gateway, SAM, Cognito, SQS/SNS, X-Ray, and AppSync).
- Implement and write detailed documentation for **Sections 5.1 through 5.6** of the Workshop on the Hugo site.

---

## References

- [Deploy Applications with Docker](https://000015.awsfcaj.com/)
- [Deploy Applications to Amazon ECS](https://000016.awsfcaj.com/)
- [Deploy Applications with AWS CodePipeline](https://000017.awsfcaj.com/)
- [Automating Application Deployment AWS CodePipeline](https://000023.awsfcaj.com/)
- [Store unlimited data on AWS with File Storage Gateway](https://000024.awsfcaj.com/)
- [Implement Universal Repository for Windows using FSx](https://000025.awsfcaj.com/)
- [Building Data lake on AWS](https://000035.awsfcaj.com/)
- [Advanced Architecture with Amazon DynamoDB](https://000039.awsfcaj.com/)
- [Optimize cost with Savings Plans and Reserved Instances](https://000042.awsfcaj.com/)
- [Choose the right serving size for Amazon EC2 Resource Optimization](https://000032.awsfcaj.com/)
- [Visualize Cost of Usage on AWS](https://000034.awsfcaj.com/)
- [Advanced usage cost analysis with AWS Glue and Amazon Athena](https://000040.awsfcaj.com/)
- [AWS Community Blog Post 2](https://www.facebook.com/share/p/1MEdvLQcVQ/)
