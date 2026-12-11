---
title: "Week 3 - Storage, Database, High Availability & Project Architecture Discussions"
menuTitle: "Week 3 (15/10 - 21/10)"
date: 2024-10-01
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

# Week 3 - Storage, Database, High Availability & Project Architecture Discussions

## Time Period

15/10/2026 - 21/10/2026

---

## Week 3 Objectives

- Complete the remaining modules of **Explore AWS Services - Building Your AWS Foundation** (Amazon S3, Amazon RDS, EC2 Auto Scaling, Amazon CloudWatch, Route 53, Highly Available Web Application).
- Begin the **Migrate to AWS** module with AWS VM Import/Export.
- Attend 2 on-site sessions at the AWS office (**16/10** and **21/10**) for hands-on practice and architectural discussions with mentors regarding the Project Proposal and Workshop.

---

## 15/10/2026 (Thursday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. Studied theoretical concepts for **Amazon S3** (Storage Classes, Bucket Policies, Versioning, Lifecycle Rules) and **Amazon RDS** (Multi-AZ deployments, Read Replicas, Automated Backups).
2. Prepared problem statement notes and preliminary data flow diagrams to present to mentors during the office visit on 16/10.

### Results
- Built a solid understanding of S3 and RDS features ahead of hands-on implementation.
- Finalized project discussion materials for the office session.

---

## 16/10/2026 (Friday) - AWS Office Visit (Session 2)

**Time:** 09:00 - 17:00  
**Location:** AWS Office - Bitexco Financial Tower, HCMC

### Work Done
1. **Hands-on Learning at the Office (Morning):**
   - [Hosting static website with Amazon S3](https://000057.awsfcaj.com/)
   - [Create a database on Amazon Relational Database Service (Amazon RDS)](https://000005.awsfcaj.com/)
2. **Practical Implementation:**
   - Created an S3 Bucket, enabled Static Website Hosting, configured Bucket Policies for controlled public read access, and tested static content delivery.
   - Provisioned an Amazon RDS instance inside a Private Subnet and configured Security Groups to allow database traffic exclusively from the EC2 Application Server Security Group.
3. **Project Discussion with Mentors & Team (Afternoon):**
   - Presented two Proposal concepts: **GHN Logistics Analytics Platform** and **Module 03: Data Lakehouse & Apache Iceberg (Member 3)**.
   - Discussed implementing a **Medallion Data Lake (Bronze / Silver / Gold)** on Amazon S3 and selecting cost-effective data ingestion services (Kinesis / Lambda / EventBridge).
   - Received mentor feedback: clearly define business KPIs, calculate monthly costs using the AWS Pricing Calculator, and separate the Proposal documentation from the hands-on Workshop guide.

### Results
- Successfully hosted a static website on S3 and securely connected EC2 to an RDS instance in a Private Subnet.
- Defined the 7-section Proposal structure and S3 Data Lake architecture.

### Issues Encountered
- Initial connection from EC2 to RDS timed out because the RDS Security Group inbound rule did not reference the EC2 Security Group ID (Solved at the office).

---

## 17/10/2026 (Saturday) & 18/10/2026 (Sunday)

**Time:** Weekend off  
**Location:** Home

- Took the weekend off and reviewed documentation on Amazon CloudWatch Metrics, Logs, and Alarms.

---

## 19/10/2026 (Monday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. Studied and practiced automated application scaling and system monitoring:
   - [Automate Application Scaling with Amazon EC2 Autoscaling](https://000006.awsfcaj.com/)
   - [Create System Monitor with Amazon Cloudwatch](https://000008.awsfcaj.com/)
2. Configured **Launch Templates** and **Auto Scaling Groups (ASG)** integrated with an **Application Load Balancer (ALB)** to dynamically scale EC2 instances based on CPU utilization.
3. Configured **CloudWatch Metrics**, **CloudWatch Alarms**, and **Amazon SNS** topics to send email notifications when CPU exceeded 70%.

### Results
- Understood dynamic scaling policies and CloudWatch metric collection.
- Mastered CloudWatch and SNS fundamentals—two core building blocks for the *Monitoring & Observability with GHN Lakehouse (Apache Iceberg) on AWS* Workshop.

---

## 20/10/2026 (Tuesday)

**Time:** 08:30 - 17:00  
**Location:** Home

### Work Done
1. Studied and practiced hybrid DNS configuration with Amazon Route 53:
   - [Set up an integrated hybrid DNS system between Local and Amazon VPC environments with Amazon Route53](https://000010.awsfcaj.com/)
2. Explored Route 53 Public/Private Hosted Zones, Routing Policies (Simple, Weighted, Failover, Latency), and Route 53 Resolver (Inbound/Outbound Endpoints).
3. Drafted updated architecture diagrams for the Proposal based on mentor feedback from 16/10.

### Results
- Understood DNS resolution between on-premises networks and Amazon VPCs via Route 53 Resolver.
- Completed the preliminary architecture diagrams for the Proposal.

---

## 21/10/2026 (Wednesday) - AWS Office Visit (Session 3)

**Time:** 09:00 - 17:00  
**Location:** AWS Office - Bitexco Financial Tower, HCMC

### Work Done
1. **Hands-on Learning at the Office (Morning):**
   - Completed the capstone module of *Explore AWS Services*:
     - [Highly Available Web Application Workshop](https://000021.awsfcaj.com/)
   - Started the **Migrate to AWS (Seamless Cloud Migration Strategies)** section:
     - [Migrate virtual servers with AWS VM Import/Export](https://000014.awsfcaj.com/)
2. **Practical Implementation:**
   - Combined multi-AZ VPCs, NAT Gateways, ALB, EC2 Auto Scaling, and Multi-AZ RDS to deploy a resilient, highly available web application architecture.
   - Learned the workflow for exporting on-premises virtual machines (OVA/VMDK) to S3 and converting them into AWS AMIs using `aws ec2 import-image`.
3. **Project Discussion at the Office (Afternoon):**
   - Discussed using the **Apache Iceberg & Athena v3 Lakehouse** on EC2 to collect granular OS-level metrics (Memory, Disk I/O, Network, Processes) beyond default CloudWatch hypervisor metrics.
   - Finalized the Workshop architecture: `EC2 (Apache Iceberg & Athena v3 Lakehouse) -> CloudWatch Metrics & Logs -> S3 (Long-term Data Lake) + CloudWatch Alarms -> SNS Email Alerts`.

### Results
- Completed all 16/16 modules of **Explore AWS Services - Building Your AWS Foundation**.
- Learned virtual server migration techniques using AWS VM Import/Export.
- Finalized the technical architecture for the **Monitoring & Observability with GHN Lakehouse (Apache Iceberg) on AWS** Workshop.

---

## Week 3 Summary

### Results Achieved
- Attended 2 on-site sessions at the AWS office (16/10 and 21/10).
- Completed labs: S3 Static Website (`000057`), Amazon RDS (`000005`), EC2 Auto Scaling (`000006`), CloudWatch (`000008`), Route 53 Hybrid DNS (`000010`), Highly Available Web Application (`000021`), and VM Import/Export (`000014`).
- Finalized architectural blueprints for both the Proposal and the Monitoring Workshop with mentors.

### Week 4 Plan
- Attend the on-site session at the AWS office on **23/10**.
- Complete **Database Migration Service (DMS & SCT)** and advance to **Optimizing the System - Operate** (Lambda, CloudWatch & Grafana, Tag & Resource Groups, Systems Manager, CloudFormation).
- Draft detailed Proposal documentation and publish the first technical blog post to the AWS community.

---

## References

- [Hosting static website with Amazon S3](https://000057.awsfcaj.com/)
- [Create a database on Amazon RDS](https://000005.awsfcaj.com/)
- [Automate Application Scaling with Amazon EC2 Autoscaling](https://000006.awsfcaj.com/)
- [Create System Monitor with Amazon Cloudwatch](https://000008.awsfcaj.com/)
- [Set up an integrated hybrid DNS system with Amazon Route53](https://000010.awsfcaj.com/)
- [Highly Available Web Application Workshop](https://000021.awsfcaj.com/)
- [Migrate virtual servers with AWS VM Import/Export](https://000014.awsfcaj.com/)
