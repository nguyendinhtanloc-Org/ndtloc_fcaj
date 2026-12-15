---
title: "Week 2 - AWS Foundations: IAM, VPC, EC2 & Project Topic Exploration"
menuTitle: "Week 2 (08/10 - 14/10)"
date: 2024-10-01
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

# Week 2 - AWS Foundations: IAM, VPC, EC2 & Project Topic Exploration

## Time Period

08/10/2026 - 14/10/2026

---

## Week 2 Objectives

- Complete core identity, networking, and compute labs in **Explore AWS Services - Building Your AWS Foundation** (IAM, IAM Role, VPC, EC2, Cloud9, AWS CLI, Lightsail).
- Master multi-tier VPC architecture design (Public/Private Subnets, Route Tables, Internet Gateway, NAT Gateway) and application permission management via IAM Roles.
- Research real-world data analytics problems to prepare Proposal discussions with mentors next week.

---

## 08/10/2026 (Thursday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. Completed in-depth identity and access management labs:
   - [Access Management with AWS Identity and Access Management (AWS IAM)](https://000002.awsfcaj.com/)
   - [Grant application permissions to access AWS services through IAM Role (AWS IAM)](https://000048.awsfcaj.com/)
2. Authored custom JSON IAM Policies restricting permissions by specific `Action` and `Resource` ARNs.
3. Studied **IAM Roles** and **Instance Profiles** to grant EC2 applications secure access to S3 and CloudWatch without hard-coding Access Keys in source code.

### Results
- Clearly understood the distinctions between IAM Users, IAM Groups, and IAM Roles.
- Successfully attached an IAM Role to an EC2 instance—laying the groundwork for configuring the Apache Iceberg & Athena v3 Lakehouse to push metrics to CloudWatch and S3 in the Workshop.

### Issues Encountered
- Initial JSON policy missed a required action, resulting in an `AccessDenied` error during testing (Solved using IAM Policy Simulator and verifying resource ARNs).

---

## 09/10/2026 (Friday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. Studied and deployed cloud network infrastructure with Amazon VPC:
   - [Deploy network infrastructure with Amazon Virtual Private Cloud (Amazon VPC)](https://000003.awsfcaj.com/)
2. Provisioned a custom VPC (`10.0.0.0/16`) with Public and Private Subnets across 2 Availability Zones (`ap-southeast-1a`, `ap-southeast-1b`).
3. Configured an **Internet Gateway (IGW)** for Public Subnets, a **NAT Gateway** for Private Subnets, **Route Tables**, **Security Groups** (stateful), and **Network ACLs** (stateless).

### Results
- Deployed a multi-AZ VPC architecture following AWS best practices.
- Understood traffic routing between the Internet, Public Subnets, and Private Subnets via NAT Gateway.

### Issues Encountered
- Noted that leaving NAT Gateways and Elastic IPs running incurs hourly charges (Solved by tearing down the NAT Gateway and releasing the Elastic IP immediately after completing the lab).

---

## 10/10/2026 (Saturday) & 11/10/2026 (Sunday)

**Time:** Weekend off  
**Location:** Home

- Took the weekend off and reviewed VPC networking diagrams and CIDR subnetting strategies.

---

## 12/10/2026 (Monday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. Studied and practiced virtual server deployment and cloud IDE usage:
   - [Getting Started and Deploying Applications on Amazon Compute Cloud (Amazon EC2)](https://000004.awsfcaj.com/)
   - [Use the Cloud IDE in the browser with AWS Cloud9](https://000049.awsfcaj.com/)
2. Launched Free Tier EC2 instances (`t2.micro` / `t3.micro` running Amazon Linux 2023 / Ubuntu), configured SSH Key Pairs, and set up Security Group rules for HTTP/SSH.
3. Bootstrapped a sample web server using EC2 User Data scripts and practiced browser-based development with AWS Cloud9.

### Results
- Deployed and accessed a web application hosted on Amazon EC2.
- Automated initial server package installation using EC2 User Data.

### Issues Encountered
- Encountered `WARNING: UNPROTECTED PRIVATE KEY FILE!` when connecting via SSH on macOS (Solved by running `chmod 400 keypair.pem`).

---

## 13/10/2026 (Tuesday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. Practiced command-line cloud management and compute cost optimization:
   - [Using AWS CLI on Amazon EC2 (Windows/Ubuntu)](https://000011.awsfcaj.com/)
   - [Optimize compute costs with Amazon Lightsail (Amazon Lightsail)](https://000045.awsfcaj.com/)
2. Installed **AWS CLI v2** and executed resource inspection commands (`aws s3 ls`, `aws ec2 describe-instances`) authenticated via EC2 IAM Roles.
3. Deployed a lightweight workload on **Amazon Lightsail** and compared its predictable monthly pricing against Amazon EC2's flexibility.

### Results
- Gained proficiency with AWS CLI on Linux/macOS for automating AWS operations.
- Understood the trade-offs between Amazon Lightsail and Amazon EC2.

---

## 14/10/2026 (Wednesday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. **Project Brainstorming & Research (Online Team Sync):**
   - Evaluated two practical business use cases for the **Proposal**:
     1. **GHN Logistics Analytics Platform**: Analyzing delivery data from GHN APIs to improve delivery success rates and optimize shipping costs.
     2. **Module 03: Data Lakehouse & Apache Iceberg (Member 3)**: Designing the Bronze → Staging → Silver → Gold Lakehouse on Apache Iceberg with Trino/Athena v3 SQL `MERGE INTO`.
   - Outlined the individual **Workshop** topic: Building a **GHN Logistics Analytics Platform – Data Lakehouse & Apache Iceberg** (Member 3: Apache Iceberg Medallion Lakehouse, Trino/Athena v3, Step Functions & AWS CDK Python).
2. Compiled proposed AWS services and questions to review with mentors during the office visit on 16/10.

### Results
- Formulated initial architectural outlines for both the Proposal and the Monitoring Workshop.
- Prepared agenda for Session 2 at the AWS office.

---

## Week 2 Summary

### Results Achieved
- Completed 6 core modules in **Building Your AWS Foundation**: IAM (`000002`), IAM Role (`000048`), VPC (`000003`), EC2 (`000004`), Cloud9 (`000049`), AWS CLI (`000011`), and Lightsail (`000045`).
- Gained hands-on skills in VPC design, EC2 provisioning, IAM Role assignment, and AWS CLI usage.
- Drafted initial concepts for the project Proposal and Workshop.

### Week 3 Plan
- Attend on-site sessions at the AWS office on **16/10** and **21/10**.
- Complete modules on **Amazon S3, Amazon RDS, EC2 Auto Scaling, CloudWatch, Route 53, Highly Available Web App**, and begin **Migrate to AWS**.
- Present Proposal ideas to mentors at the office for feedback.

---

## References

- [Access Management with AWS IAM](https://000002.awsfcaj.com/)
- [Grant application permissions through IAM Role](https://000048.awsfcaj.com/)
- [Deploy network infrastructure with Amazon VPC](https://000003.awsfcaj.com/)
- [Getting Started and Deploying Applications on Amazon EC2](https://000004.awsfcaj.com/)
- [Use the Cloud IDE in the browser with AWS Cloud9](https://000049.awsfcaj.com/)
- [Using AWS CLI on Amazon EC2 (Windows/Ubuntu)](https://000011.awsfcaj.com/)
- [Optimize compute costs with Amazon Lightsail](https://000045.awsfcaj.com/)
