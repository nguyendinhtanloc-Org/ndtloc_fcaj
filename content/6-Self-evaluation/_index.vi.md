---
title: "Self-evaluation - Tự Đánh Giá"
menuTitle: "Tự Đánh Giá"
date: 2024-10-01
weight: 7
chapter: false
pre: " <b> 6. </b> "
---

# Self-evaluation - Tự Đánh Giá

## Tổng Quan

Trong suốt thời gian thực tập 3 tháng tại chương trình **AWS First Cloud AI Journey (FCAJ)** từ **01/10/2026** đến **23/12/2026** với vị trí **Thực tập sinh Data Engineering**, tôi đã có cơ hội học tập bài bản hệ sinh thái điện toán đám mây AWS, tham gia 10 buổi học và thảo luận trực tiếp tại văn phòng AWS (Bitexco Financial Tower, TP.HCM), hoàn thành hơn 60 bài lab thực hành, đảm nhận vai trò **Member 3 (Data Lakehouse & Apache Iceberg Engineer)** trong dự án **GHN Logistics Analytics Platform** ([aws-workshop](https://github.com/nguyendinhtanloc-Org/aws-workshop/)), hoàn thiện kiểm thử Local Docker (Trino 435 + MinIO + Iceberg REST + LocalStack), sẵn sàng hạ tầng AWS CDK Python (`AnalyticsStack`) đang trong quá trình deploy lên AWS, và đóng góp **3 bài blog kỹ thuật** về AWS Glue & Lambda cho cộng đồng AWS.

---

## Đánh Giá Theo Tiêu Chí

| STT | Tiêu chí | Mô tả | Tốt | Khá | TB |
|-----|----------|--------|-----|-----|-----|
| 1 | **Kiến thức và kỹ năng chuyên môn** | Nắm vững nền tảng AWS (IAM, VPC, EC2, S3, RDS, CloudWatch), Data & Analytics (S3 Data Lake, Glue, Athena, QuickSight), AI/ML (SageMaker) và Infrastructure as Code (AWS CDK Python, CloudFormation) | ☑ | ☐ | ☐ |
| 2 | **Khả năng học hỏi** | Chủ động tiếp thu khối lượng kiến thức lớn trải dài qua 7 chuyên đề của chương trình FCJ Workforce | ☑ | ☐ | ☐ |
| 3 | **Tính chủ động** | Tự giác nghiên cứu tài liệu, thử nghiệm PoC, khắc phục lỗi cấu hình và đặt câu hỏi chuyên sâu cho mentor | ☑ | ☐ | ☐ |
| 4 | **Tinh thần trách nhiệm** | Hoàn thành đầy đủ 12 tuần Worklog, Proposal, 11 chương Workshop song ngữ và 3/3 bài Blog đúng tiến độ | ☑ | ☐ | ☐ |
| 5 | **Kỷ luật & Quản lý chi phí** | Tuân thủ lịch trình lên văn phòng AWS, áp dụng nghiêm ngặt quy tắc bảo mật IAM và dọn dẹp tài nguyên sau khi làm lab | ☑ | ☐ | ☐ |
| 6 | **Tính cầu tiến** | Lắng nghe góp ý của mentor qua từng buổi review tại văn phòng để cải thiện kiến trúc Proposal và Workshop | ☑ | ☐ | ☐ |
| 7 | **Giao tiếp & Chia sẻ cộng đồng** | Trình bày báo cáo rõ ràng bằng cả Tiếng Việt và Tiếng Anh; chia sẻ kiến thức qua 3 bài đăng trên cộng đồng AWS | ☐ | ☑ | ☐ |
| 8 | **Hợp tác nhóm** | Phối hợp hiệu quả với các thành viên trong nhóm khi khảo sát bài toán, thiết kế kiến trúc và phân công công việc | ☑ | ☐ | ☐ |

---

## Điểm Mạnh

1. **Tinh thần tự học (Self-learning) và thực hành thực tế cao:** Kiên trì hoàn thành từ các bài lab nền tảng đến các chuyên đề nâng cao (Data Lake, Serverless, Containers, AWS CDK (Python) IaC) trên tài khoản AWS cá nhân.
2. **Tư duy kiểm soát chi phí và bảo mật tốt:** Luôn thiết lập AWS Budgets, sử dụng IAM Role theo nguyên tắc Least Privilege và chủ động `cdk destroy --all` / `docker compose down -v` / dọn dẹp tài nguyên sau mỗi buổi thực hành.
3. **Kết hợp tốt giữa Data Engineering Lakehouse và Cloud IaC:** Tự tay thiết kế tầng Medallion trên **Apache Iceberg** (`Bronze` → `Staging` → `Silver` → `Gold`), áp dụng **Athena v3 Serverless `MERGE INTO`**, Two-Level State Machine và đóng gói hạ tầng bằng **AWS CDK (Python)** (`AnalyticsStack` + Step Functions).

---

## Điểm Cần Cải Thiện

1. **Kinh nghiệm xử lý các bài toán dữ liệu quy mô cực lớn (Large-scale Production):** Cần thực hành sâu hơn với các kịch bản streaming tốc độ cao (Amazon Kinesis / Amazon MSK) và tối ưu hóa Spark job trên AWS Glue / Amazon EMR.
2. **Kỹ năng thuyết trình kỹ thuật trước đám đông:** Cần tham gia chia sẻ nhiều hơn tại các buổi Meetup để nâng cao sự tự tin khi trình bày giải pháp kiến trúc phức tạp.

---

## Kế Hoạch Phát Triển Sau Kỳ Thực Tập

1. **Chứng chỉ AWS:** Ôn tập và thi lấy chứng chỉ **AWS Certified Solutions Architect – Associate (SAA-C03)** và **AWS Certified Data Engineer – Associate (DEA-C01)**.
2. **Phát triển Dự án chuyên sâu:** Mở rộng hệ thống Data Lake & Observability đã xây dựng trong kỳ thực tập thành đồ án hoàn chỉnh tích hợp thêm ETL tự động với AWS Glue, truy vấn Athena, trực quan hóa QuickSight và mô hình dự báo trên Amazon SageMaker.
3. **Đồng hành cùng Cộng đồng:** Tiếp tục duy trì thói quen viết blog chia sẻ kỹ thuật và tham gia các hoạt động của cộng đồng **AWS Study Group Vietnam** và chương trình **FCJ Workforce**.

---

## References

- [The First Cloud Journey (AWS Study Group)](https://cloudjourney.awsstudygroup.com/)
- [AWS Certified Data Engineer - Associate](https://aws.amazon.com/certification/certified-data-engineer-associate/)
