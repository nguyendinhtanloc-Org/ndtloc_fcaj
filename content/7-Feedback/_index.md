---
title: "Feedback - Reflections & Sharing"
menuTitle: "Feedback & Sharing"
date: 2024-10-01
weight: 8
chapter: false
pre: " <b> 7. </b> "
---

# Feedback - Program Reflections & Experience Sharing

## Overview

This section captures my honest feedback on the **AWS First Cloud AI Journey (FCAJ / FCJ Workforce)** internship program along with practical lessons and advice gathered over my 3-month journey (01/10/2026 – 23/12/2026).

---

## Feedback on the FCAJ Program

### Best Aspects of the Program
1. **Structured, Hands-on Curriculum:** The 60+ hands-on labs on **The First Cloud Journey** progress logically from account setup and cost control (AWS Budgets) through core infrastructure (IAM, VPC, EC2, S3, RDS) to advanced specializations (Migration, 5-Pillar Optimization, Serverless, Containers, Data & Analytics, and AI/ML).
2. **Inspiring Office Environment at AWS (Bitexco Financial Tower):** Attending 10 on-site sessions at the AWS office offered first-hand exposure to a professional cloud engineering culture, peer collaboration across universities, and direct architectural mentorship.
3. **Project-Based Evaluation:** Evaluating interns through real engineering deliverables—Proposal design, a functional Workshop with AWS CDK (Python) IaC, and community blog posts—builds genuine portfolio value.

### Areas That Could Be Improved
- Because the AWS Management Console UI evolves rapidly, a few older lab screenshots differ slightly from the latest console layout, requiring beginners to spend extra time locating updated menu options.

### Suggestions for Future Cohorts
- Introduce short 15–20 minute track-specific lightning discussions during office sessions (e.g., grouping interns focusing on **Data Engineering & Analytics** or **Observability & DevOps**) so peers can cross-review each other's architectures more frequently.

---

## Experience Sharing & Lessons Learned

### Effective Strategies for Learning AWS
1. **Start with Cost Governance and IAM:** The very first lessons on **AWS Budgets** (`000007`) and **AWS IAM** (`000002`) are the most critical. Setting up automated budget alerts in Week 1 gives you peace of mind while experimenting across services.
2. **Understand the Architecture First, Automate with IaC:** Drawing data flow diagrams before provisioning resources—and codifying infrastructure with **AWS CDK (Python) / CloudFormation**—deepens your understanding of how VPCs, Security Groups, IAM Roles, and managed services interact.
3. **Document Daily and Share with the Community:** Maintaining a detailed weekly Worklog and distilling lessons into 3 community blog posts significantly reinforces long-term technical retention.

### Key Takeaway
- In cloud computing and Data Engineering, a production-ready system is not merely one that *"works"*, but one that satisfies all 5 pillars of the **AWS Well-Architected Framework**: Operational Excellence, Security (Least Privilege), Reliability, Performance Efficiency, and Cost Optimization.

### Advice for Future FCAJ Interns
- Attend office sessions consistently and bring prepared architecture drafts or specific technical questions to mentor reviews—the feedback you receive in person is invaluable.
- Always run `cdk destroy --all` / `docker compose down -v` or audit **AWS Cost Explorer / Resource Groups** at the end of every lab session to ensure hourly-billed resources (NAT Gateways, Elastic IPs, RDS, EKS) are properly cleaned up.

---

## Conclusion

The 3-month internship with **AWS First Cloud AI Journey (FCAJ)** has been a transformative milestone in my journey as a **Data Engineering** student at **HCMUTE**. I would like to express my sincere gratitude to the mentors, the **FCJ Workforce** organizing team, and the **AWS Study Group Vietnam** community for their dedicated guidance and support throughout this program.

---

## References

- [The First Cloud Journey](https://cloudjourney.awsstudygroup.com/)
- [AWS Study Group Vietnam](https://www.facebook.com/groups/awsstudygroup)
