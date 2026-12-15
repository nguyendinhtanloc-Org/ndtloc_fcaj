---
title: "Week 10 - Final Office Session, FCJ Workforce Review & End-to-End Project Testing"
menuTitle: "Week 10 (03/12 - 09/12)"
date: 2024-10-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

# Week 10 - Final Office Session, FCJ Workforce Review & End-to-End Project Testing

## Time Period

03/12/2026 - 09/12/2026

---

## Week 10 Objectives

- Attend the **10th on-site session at the AWS office** (scheduled during Week 10) to synthesize the **FCJ Workforce Program** curriculum and conduct the final mentor review of the Project Proposal and Workshop.
- Execute an End-to-End (E2E) verification of the **GHN Logistics Analytics Platform – Data Lakehouse & Apache Iceberg** Workshop in a clean environment to validate every step.
- Refine technical documentation based on mentor feedback.

---

## 03/12/2026 (Thursday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. Synthesized key takeaways across all 7 tracks of the **First Cloud Journey (FCJ Workforce)** curriculum:
   - **Basic Track - AWS Foundation:** Account management, AWS Budgets, IAM, VPC, EC2, S3, RDS, CloudWatch, Route 53, AWS CLI, Auto Scaling.
   - **Migrate to AWS:** VM Import/Export, AWS DMS & SCT.
   - **Optimizing the System:** The 5 Well-Architected Pillars (Operate, Security, Reliability, Performance, Cost Optimization).
   - **Modernize the Application:** Microservices, Step Functions, and Serverless series (Lambda, API Gateway, SAM, Cognito, SQS/SNS, CodePipeline, X-Ray, AppSync).
   - **Container Services:** Lightsail Containers, ECS, EKS, Fargate.
   - **Data & Analytics Track:** S3 Data Lake, AWS Glue, Amazon Athena, Amazon QuickSight.
   - **AI/ML Track:** Amazon SageMaker.
2. Prepared comprehensive project review materials for the office session with mentors.

### Results
- Consolidated a holistic understanding of how core AWS services interconnect in production Data Engineering architectures.

---

## 04/12/2026 (Friday) - AWS Office Visit (Session 10 - Scheduled in Week 10)

**Time:** 09:00 - 17:00 *(Note: Exact date in Week 10 subject to office booking confirmation)*  
**Location:** AWS Office - Bitexco Financial Tower, HCMC

### Work Done
1. **FCJ Workforce Curriculum Wrap-up at the Office (Morning):**
   - Reviewed **FCJ Workforce** project standards with mentors and peers (Junior/Middle benchmarks: custom metrics monitoring & alerting, 100% Infrastructure as Code with rollback capability, and CIS AWS Foundations security practices).
   - Discussed post-internship career development: building a strong cloud engineering portfolio, preparing for AWS Certifications (SAA-C03 / DEA-C01), and contributing to the **AWS Study Group / AWS Community Builder** program.
2. **Final Project & Workshop Review with Mentors (Afternoon):**
   - Presented the finalized **Proposal** and **Workshop: GHN Logistics Analytics Platform – Data Lakehouse & Apache Iceberg** (incorporating custom metrics & SNS alerting, S3 Data Lake archiving, and 100% AWS CDK (Python) IaC).
   - Collected final mentor feedback prior to packaging the internship report.

### Results
- Completed the 10th on-site session at the AWS office.
- Received mentor sign-off on the technical content of the Project Proposal and Workshop.

---

## 05/12/2026 (Saturday) & 06/12/2026 (Sunday)

**Time:** Weekend off  
**Location:** Home

- Took the weekend off.

---

## 07/12/2026 (Monday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. Executed **End-to-End Verification (Part 1 - Infrastructure & GHN Lakehouse (Apache Iceberg) Ingestion)**:
   - Verified the full Local Docker pipeline (`init_local_env.py` → `init_lakehouse_local.py` → `smoke_local_pipeline.py` → `project_bronze_to_staging.py` → `run_lakehouse_local.py --gold`) and synthesized AWS CDK templates (`cdk synth`) ahead of AWS Staging deployment.
   - Verified end-to-end Lakehouse invariants on Local Docker (`validate_lakehouse.py`, `run_chaos_suite.py`, `reconcile_pipeline.py`) and ran `cdk synth --app "python cdk/app.py"` to prepare the AWS Staging deployment.
   - Confirmed custom metrics delivery in CloudWatch Metrics and periodic log archiving into partitioned prefixes in the S3 Data Lake.

### Results
- AWS CDK (Python) provisioning and GHN Lakehouse (Apache Iceberg) metrics ingestion ran cleanly end-to-end without configuration issues.

---

## 08/12/2026 (Tuesday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. Executed **End-to-End Verification (Part 2 - Alerting, Dashboard & Clean-up)**:
   - Ran `verify_bi_kpis.py` and `scan_pii.py` to validate all 7 BI KPIs and zero PII leakage across Gold tables and `orders_masked` (`5.7-Masking-BI`).
   - Ran synthetic CPU/Memory stress tests (`5.9-Testing`) to validate CloudWatch Alarm state transitions and Amazon SNS email alerts.
   - Verified clean teardown via `docker compose down -v` and `cdk destroy --all` (`5.11-Cleanup`) and audited the AWS Billing Console to confirm zero orphaned resources remained.

### Results
- Validated all 11 Workshop chapters from initial provisioning through complete teardown.

---

## 09/12/2026 (Wednesday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. Added minor troubleshooting notes discovered during E2E testing into Section `5.9-Testing` of the Workshop.
2. Audited Markdown formatting and tables across Worklog Weeks 1 through 10.

### Results
- Completed all Week 10 objectives.

---

## Week 10 Summary

### Results Achieved
- Completed the 10th office session at AWS and wrapped up the **FCJ Workforce Program** curriculum review.
- Successfully verified the entire **GHN Logistics Analytics Platform – Data Lakehouse & Apache Iceberg** Workshop end-to-end.

### Week 11 Plan
- Audit the Project & Workshop architecture against the **AWS Well-Architected Framework**.
- Verify full bilingual synchronization (Vietnamese & English) across the Hugo report and prepare final presentation materials.

---

## References

- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [GHN Logistics Analytics Platform (aws-workshop)](https://github.com/nguyendinhtanloc-Org/aws-workshop/)
- [Apache Iceberg Documentation](https://iceberg.apache.org/docs/latest/)
- [AWS CDK Python Documentation](https://docs.aws.amazon.com/cdk/api/v2/python/)
