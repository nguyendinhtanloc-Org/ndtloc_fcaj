---
title: "5.1 - Tổng Quan Workshop"
date: 2026-10-01
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

# Tổng Quan Workshop

## Giới Thiệu Đề Tài

**Hệ thống Monitoring & Observability với Telegraf trên AWS**

---

## Bối Cảnh

Trong môi trường cloud hiện đại, việc giám sát hệ thống (monitoring) là yếu tố thiết yếu để đảm bảo:
- **Availability:** Hệ thống luôn sẵn sàng phục vụ
- **Performance:** Đáp ứng yêu cầu về tốc độ và throughput
- **Security:** Phát hiện sớm các mối đe dọa bảo mật
- **Cost Optimization:** Tối ưu chi phí vận hành

**Telegraf** là một agent mã nguồn mở phổ biến để thu thập metrics từ:
- Hệ điều hành (CPU, Memory, Disk, Network)
- Databases (MySQL, PostgreSQL, MongoDB, etc.)
- Application services (Apache, Nginx, Docker, etc.)
- Custom applications qua plugins

---

## Use Case

### Mục tiêu bài lab

Xây dựng hệ thống monitoring hoàn chỉnh với các thành phần:

| Thành phần | AWS Service | Chức năng |
|------------|-------------|-----------|
| Agent | Telegraf (EC2) | Thu thập metrics |
| Metrics Storage | CloudWatch Metrics | Lưu trữ time-series metrics |
| Logs Storage | CloudWatch Logs | Lưu trữ logs |
| Long-term Storage | S3 | Data lake cho phân tích dài hạn |
| Alerting | SNS + CloudWatch Alarms | Gửi cảnh báo |
| Visualization | CloudWatch Dashboard | Trực quan hóa dữ liệu |

---

## Lợi Ích Của Kiến Trúc

1. **Serverless-friendly:** Sử dụng CloudWatch (managed service), không cần quản lý server riêng cho monitoring
2. **Scalable:** Tự động scale theo lượng metrics
3. **Cost-effective:** Trả theo lượng dùng thực tế
4. **Integrated:** Tích hợp sẵn với các dịch vụ AWS khác
5. **Enterprise-ready:** Phù hợp với môi trường doanh nghiệp

---

## So Sánh Các Phương Án

| Tiêu chí | Prometheus + Grafana | Datadog | CloudWatch + Telegraf |
|----------|---------------------|---------|----------------------|
| Chi phí | Free (self-hosted) | $$ (per host) | $ (pay-per-use) |
| AWS Native | ❌ | ⚠️ | ✅ |
| Setup complexity | Cao | Thấp | Trung bình |
| Custom dashboards | ✅ | ✅ | ⚠️ |
| Alerting | ✅ | ✅ | ✅ |

---

## References

- [Telegraf Official Documentation](https://docs.influxdata.com/telegraf/)
- [CloudWatch Metrics Documentation](https://docs.aws.amazon.com/cloudwatch/)
- [AWS Well-Architected Framework - Operational Excellence](https://docs.aws.amazon.com/wellarchitected/)
