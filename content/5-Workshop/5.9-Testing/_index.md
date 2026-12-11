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
