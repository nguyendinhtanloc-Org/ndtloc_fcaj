---
title: "Resource Clean-up (Local Docker & AWS CDK)"
menuTitle: "Resource Clean-up"
date: 2024-10-01
weight: 11
chapter: false
pre: " <b> 5.11. </b> "
---

# Resource Clean-up

After finishing testing or live demonstrations, tear down local containers and cloud stacks to reclaim resources and prevent unintended AWS charges.

---

## 1. Clean Up Local Docker Harness

```bash
# Stop and remove all 4 containers (LocalStack, MinIO, Iceberg REST, Trino) and local volumes
docker compose down -v
```

---

## 2. Tear Down AWS Infrastructure (Once Deployed via CDK)

```bash
# Destroy all 5 AWS CDK stacks in reverse dependency order
cdk destroy --all --app "python cdk/app.py"
```

### Post-Cleanup Verification Checklist
- [ ] **AWS CloudFormation:** Confirm all 5 stacks (`BaseStack`, `IngestionStack`, `ProcessingStack`, `AnalyticsStack`, `MonitoringStack`) reach `DELETE_COMPLETE`.
- [ ] **Amazon S3:** Empty and remove `raw`, `curated`, and `athena-results` buckets if configured with `RETAIN`.
- [ ] **AWS Secrets Manager & KMS:** Verify temporary secrets and test KMS keys are scheduled for deletion if no longer needed.
- [ ] **AWS Cost Explorer / AWS Budgets:** Confirm zero residual hourly charges remain.
