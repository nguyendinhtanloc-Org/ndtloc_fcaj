---
title: "Automated Unit & Chaos Testing"
menuTitle: "Testing & Chaos Suite"
date: 2024-10-01
weight: 9
chapter: false
pre: " <b> 5.9. </b> "
---

# Automated Verification (69 Unit Tests & 6 Chaos Tests)

## 1. Offline Unit Tests & Code Linting

```bash
ruff check src cdk tests scripts
pytest -m "not integration and not e2e"
python3 run_tests.py
```

All **69/69 unit test cases pass 100%** offline, validating status normalization, `delivery_attempt` calculation from `log`, terminal immunity, stale event rejection, clock skew handling, Bronze-to-Staging projection, and CDK template assertions.

---

## 2. Lakehouse Validation & 6 Chaos Test Scenarios (`TC-01` → `TC-06`)

Executed against the local Docker Harness (**Trino 435 + MinIO + Iceberg REST + LocalStack**):

```bash
# Run Lakehouse projection and CDK AnalyticsStack tests
pytest tests/test_lakehouse_projection.py tests/test_analytics_stack.py -v

# Seed multi-state demo dataset & validate Staging -> Silver -> Gold integrity
python3 scripts/demo_lakehouse_dataset.py --date 2026-11-30 --count 12
python3 scripts/validate_lakehouse.py --order-code <ORDER_CODE> --date 2026-11-30

# Execute all 6 Chaos Tests & 3-layer MD5 reconciliation
python3 scripts/run_chaos_suite.py
python3 scripts/reconcile_pipeline.py
```

| Test ID | Chaos Scenario | Verified Invariant |
|---------|----------------|--------------------|
| **TC-01** | Webhook FIFO sequencing | 3 consecutive events for an order processed in strict order |
| **TC-02** | Second delivery attempt loop | `delivering(1)` → `delivery_fail(1)` → `delivering(2)` → `delivered` resolves to `delivered (attempt 2)` |
| **TC-03** | Out-of-order stale protection | `delivered` at 11:00 followed by `delivering(1)` at 11:05 preserves `delivered` |
| **TC-04** | Idempotent event log | Re-running the same batch produces zero duplicate rows in `order_events` |
| **TC-05** | Historical `log` array explosion | 5-step `log` array expands cleanly into 5 rows in `order_events` |
| **TC-06** | Athena/Trino SQL parity & Compaction | `MERGE INTO` and `OPTIMIZE` execute cleanly on Trino 435 |

---

## 3. Live Demo Video & AWS Monitoring Evidence

> **Pending Live Demo & Console Screenshots:** Replace the placeholders below once the team finishes recording the end-to-end AWS demo.

- **End-to-End Live Demo Video:** `[TODO: Insert YouTube (Unlisted) / Google Drive Demo Video URL]`
- **Operational Serving (DynamoDB `Orders` `<15ms` Lookup):**
  <!-- ![Amazon DynamoDB Orders Table](/images/5-Workshop/aws-console-dynamodb.png) -->
  *TODO: Add `static/images/5-Workshop/aws-console-dynamodb.png`.*
- **Observability (CloudWatch Logs, Metrics, DLQ/5xx Alarms & SNS):**
  <!-- ![Amazon CloudWatch Alarms & SNS](/images/5-Workshop/aws-console-cloudwatch-alarms.png) -->
  *TODO: Add `static/images/5-Workshop/aws-console-cloudwatch-alarms.png`.*
- **BI Visualization (Amazon QuickSight Dashboard):**
  <!-- ![Amazon QuickSight KPI Dashboard](/images/5-Workshop/aws-console-quicksight.png) -->
  *TODO: Add `static/images/5-Workshop/aws-console-quicksight.png`.*
