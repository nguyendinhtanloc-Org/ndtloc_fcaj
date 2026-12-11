---
title: "Dọn Dẹp Tài Nguyên (Local Docker & AWS CDK)"
menuTitle: "Dọn Dẹp Tài Nguyên"
date: 2024-10-01
weight: 11
chapter: false
pre: " <b> 5.11. </b> "
---

# Dọn Dẹp Tài Nguyên (Clean-up)

Sau khi hoàn thành kiểm thử hoặc kết thúc phiên demo, thực hiện dọn dẹp sạch tài nguyên để giải phóng bộ nhớ máy cục bộ và tránh phát sinh chi phí trên AWS.

---

## 1. Dọn Dẹp Môi Trường Local Docker

```bash
# Dừng và xóa toàn bộ 4 container (LocalStack, MinIO, Iceberg REST, Trino) kèm volume dữ liệu tạm
docker compose down -v
```

---

## 2. Thu Hồi Toàn Bộ Hạ Tầng AWS (Khi Đã Deploy CDK)

```bash
# Xóa toàn bộ 5 stack AWS CDK theo thứ tự phụ thuộc an toàn
cdk destroy --all --app "python cdk/app.py"
```

### Checklist kiểm tra sau khi dọn dẹp trên AWS Console
- [ ] **AWS CloudFormation:** Xác nhận 5 stack (`BaseStack`, `IngestionStack`, `ProcessingStack`, `AnalyticsStack`, `MonitoringStack`) đã chuyển sang `DELETE_COMPLETE`.
- [ ] **Amazon S3:** Kiểm tra và làm rỗng (empty) các bucket `raw`, `curated` và `athena-results` nếu giữ chính sách `RETAIN`.
- [ ] **AWS Secrets Manager & KMS:** Xác nhận secret token GHN và khóa KMS đã được lên lịch xóa (nếu không còn sử dụng).
- [ ] **AWS Cost Explorer / AWS Budgets:** Kiểm tra không còn chi phí phát sinh theo giờ sau khi dọn dẹp.
