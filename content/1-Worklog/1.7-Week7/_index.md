---
title: "Week 7 - Modernize the Application (Microservices & Serverless) & Workshop Development (Part 1)"
menuTitle: "Week 7 (12/11 - 18/11)"
date: 2024-10-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

# Week 7 - Modernize the Application (Microservices & Serverless) & Workshop Development (Part 1)

## Time Period

12/11/2026 - 18/11/2026

---

## Week 7 Objectives

- Complete all 17 labs in **Modernize the Application - Cloud-Native Application Transformation** (Monolith to Microservices decomposition, Event-Driven Architecture, AWS Step Functions, and the comprehensive Serverless lab series).
- Implement and write bilingual documentation for the first half of the **GHN Logistics Analytics Platform – Data Lakehouse & Apache Iceberg** Workshop (**Sections 5.1 through 5.6**).

---

## 12/11/2026 (Thursday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. Started **Modernize the Application** focusing on monolith decomposition and release automation:
   - [Application Migrate Monolith](https://000050.awsfcaj.com/)
   - [Auto-release apps](https://000051.awsfcaj.com/)
   - [Create a Microservice](https://000052.awsfcaj.com/)
2. Learned how to break down a monolithic Java Spring Boot application into domain-aligned microservices (Bounded Contexts) and automate deployment pipelines.

### Results
- Understood microservices decomposition strategies (Strangler Fig Pattern) for cloud-native transformation.

---

## 13/11/2026 (Friday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. Continued with data restructuring, event-driven messaging, and managed AI integration in **Modernize the Application**:
   - [Data and workflow restructuring](https://000053.awsfcaj.com/)
   - [Microservices Messaging and Eventing](https://000054.awsfcaj.com/)
   - [Create and authenticate Single Page Application](https://000055.awsfcaj.com/)
   - [Experience AI services on AWS](https://000056.awsfcaj.com/)
2. Studied Database-per-Service patterns, asynchronous service decoupling via event buses/queues, and integrating pre-trained AWS AI services (Rekognition, Polly, Translate, Comprehend).

### Results
- Mastered Event-Driven Architecture concepts and applied them to the real-time ingestion design of the Project Proposal.

---

## 14/11/2026 (Saturday) & 15/11/2026 (Sunday)

**Time:** Weekend off  
**Location:** Home

- Took the weekend off and previewed documentation on AWS Step Functions and AWS Serverless Application Model (AWS SAM).

---

## 16/11/2026 (Monday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. Practiced workflow orchestration with Step Functions and began the **Serverless** workshop series:
   - [Getting Started with AWS Step Functions](https://000047.awsfcaj.com/)
   - [Serverless - Lambda interacting with S3 and DynamoDB](https://000078.awsfcaj.com/)
   - [Serverless - Build Frontend to call API Gateway](https://000079.awsfcaj.com/)
   - [Serverless - Deploying applications with SAM](https://000080.awsfcaj.com/)
2. Designed State Machines in **AWS Step Functions** with built-in retry and error-handling branches.
3. Built **AWS Lambda** functions interacting with **Amazon S3** and **Amazon DynamoDB**, exposed REST endpoints via **Amazon API Gateway**, and packaged serverless resources using **AWS SAM**.

### Results
- Gained hands-on proficiency in building and deploying serverless applications using API Gateway, Lambda, DynamoDB, S3, and AWS SAM.

---

## 17/11/2026 (Tuesday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. Completed the remaining 6 advanced labs in the **Serverless** series:
   - [Serverless - Authentication with Amazon Cognito](https://000081.awsfcaj.com/)
   - [Serverless - Setting up SSL for your serverless app](https://000082.awsfcaj.com/)
   - [Serverless - Processing orders with SQS and SNS](https://000083.awsfcaj.com/)
   - [Serverless - CI/CD with AWS CodePipeline](https://000084.awsfcaj.com/)
   - [Serverless - Monitoring Serverless app with CloudWatch and X-Ray](https://000085.awsfcaj.com/)
   - [Serverless - Introduction to AWS AppSync](https://000086.awsfcaj.com/)
2. Implemented user authentication with **Amazon Cognito**, custom domains and SSL certificates with **ACM**, decoupled order processing with **Amazon SQS & SNS**, distributed tracing with **AWS X-Ray**, and GraphQL APIs with **AWS AppSync**.

### Results
- Completed all 17/17 labs in **Modernize the Application**.
- Leveraged insights from `000083` (SQS & SNS) and `000085` (CloudWatch & X-Ray Monitoring) to refine the alerting and observability design of the Workshop.

---

## 18/11/2026 (Wednesday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. **Implemented and authored Workshop Documentation (Sections 5.1 – 5.6)** in `content/5-Workshop/`:
   - [5.1 - Workshop Overview](../../5-Workshop/5.1-Workshop-overview/): Defined system architecture, use cases, and Apache Iceberg & Athena v3 Lakehouse capabilities on AWS.
   - [5.2 - Prerequisites](../../5-Workshop/5.2-Prerequisite/): Documented VPC, Security Group, IAM Role (`GHN Lakehouse (Apache Iceberg)CloudWatchS3Role`), and EC2 provisioning steps.
   - [5.3 - Lakehouse Initialization & Apache Iceberg DDL](../../5-Workshop/5.3-Iceberg-DDL/): Created `bronze_staging`, `ghn_analytics`, and partitioned Iceberg tables (`days(created_date)`, `bucket(order_code, 16)`).
   - [5.4 - Bronze Ingestion & Staging Projection](../../5-Workshop/5.4-Bronze-Staging/): Stored immutable raw JSON (`raw_uri`), quarantined malformed records (`quarantine_records`), and projected Parquet files into Staging.
   - [5.5 - Silver Layer & Two-Level State Machine (`MERGE INTO`)](../../5-Workshop/5.5-Silver-Merge/): Authored idempotent `MERGE INTO` for `order_events` and `ROW_NUMBER()` pre-dedup against clock-skew / stale out-of-order updates for `orders`.
   - [5.6 - Gold KPIs & Iceberg Maintenance](../../5-Workshop/5.6-Gold-Maintenance/): Authored zero-PII Gold KPI aggregation SQL (`delivery_kpis`, `shop_daily_kpis`, `route_kpis`) and daily `OPTIMIZE BIN_PACK` + `VACUUM` maintenance scripts.

### Results
- Completed technical implementation and bilingual documentation (VI & EN) for the first 6/11 chapters of the Workshop.

---

## Week 7 Summary

### Results Achieved
- Completed all 17 labs in **Modernize the Application** (`000047`, `000050`–`000056`, `000078`–`000086`).
- Completed the first 6 chapters (`5.1` to `5.6`) of the **Workshop: GHN Logistics Analytics Platform – Data Lakehouse & Apache Iceberg**.

### Week 8 Plan
- Complete the **Container Services** module (Lightsail Containers, Amazon EKS, AWS Fargate, CI/CD on EKS).
- Author the remaining 5 chapters of the Workshop (`5.7` Masking View & BI, `5.8` AWS CDK `AnalyticsStack`, `5.9` Unit & Chaos Testing, `5.10` Cost Estimation, `5.11` Clean-up).
- Attend the on-site session at the AWS office on **25/11** to study **Data & Analytics** and demo the Workshop draft to mentors.

---

## References

- [Application Migrate Monolith](https://000050.awsfcaj.com/)
- [Auto-release apps](https://000051.awsfcaj.com/)
- [Create a Microservice](https://000052.awsfcaj.com/)
- [Data and workflow restructuring](https://000053.awsfcaj.com/)
- [Microservices Messaging and Eventing](https://000054.awsfcaj.com/)
- [Create and authenticate Single Page Application](https://000055.awsfcaj.com/)
- [Experience AI services on AWS](https://000056.awsfcaj.com/)
- [Getting Started with AWS Step Functions](https://000047.awsfcaj.com/)
- [Serverless Series (000078 - 000086)](https://000078.awsfcaj.com/)
