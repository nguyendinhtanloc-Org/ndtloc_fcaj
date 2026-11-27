---
title: "5.1 - Workshop Overview"
date: 2026-10-01
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

# Workshop Overview

## Topic Introduction

**Monitoring & Observability System with Telegraf on AWS**

---

## Background

In modern cloud environments, system monitoring is essential to ensure:
- **Availability:** Systems are always ready to serve
- **Performance:** Meet speed and throughput requirements
- **Security:** Early detection of security threats
- **Cost Optimization:** Optimize operational costs

**Telegraf** is a popular open-source agent for collecting metrics from:
- Operating systems (CPU, Memory, Disk, Network)
- Databases (MySQL, PostgreSQL, MongoDB, etc.)
- Application services (Apache, Nginx, Docker, etc.)
- Custom applications via plugins

---

## Use Case

### Lab Objectives

Build a complete monitoring system with components:

| Component | AWS Service | Function |
|------------|-------------|-----------|
| Agent | Telegraf (EC2) | Collect metrics |
| Metrics Storage | CloudWatch Metrics | Store time-series metrics |
| Logs Storage | CloudWatch Logs | Store logs |
| Long-term Storage | S3 | Data lake for long-term analysis |
| Alerting | SNS + CloudWatch Alarms | Send alerts |
| Visualization | CloudWatch Dashboard | Data visualization |

---

## Architecture Benefits

1. **Serverless-friendly:** Uses CloudWatch (managed service), no need to manage dedicated servers
2. **Scalable:** Auto-scales based on metrics volume
3. **Cost-effective:** Pay-per-use pricing
4. **Integrated:** Native integration with other AWS services
5. **Enterprise-ready:** Suitable for enterprise environments

---

## Solutions Comparison

| Criteria | Prometheus + Grafana | Datadog | CloudWatch + Telegraf |
|----------|---------------------|---------|----------------------|
| Cost | Free (self-hosted) | $$ (per host) | $ (pay-per-use) |
| AWS Native | ❌ | ⚠️ | ✅ |
| Setup complexity | High | Low | Medium |
| Custom dashboards | ✅ | ✅ | ⚠️ |
| Alerting | ✅ | ✅ | ✅ |

---

## References

- [Telegraf Official Documentation](https://docs.influxdata.com/telegraf/)
- [CloudWatch Metrics Documentation](https://docs.aws.amazon.com/cloudwatch/)
- [AWS Well-Architected Framework - Operational Excellence](https://docs.aws.amazon.com/wellarchitected/)
