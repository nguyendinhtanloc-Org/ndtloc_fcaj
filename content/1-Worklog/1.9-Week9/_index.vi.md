---
title: "Week 9 - Amazon QuickSight, AI/ML (SageMaker), Blog 3 & Review Báo Cáo"
menuTitle: "Tuần 9 (26/11 - 02/12)"
date: 2024-10-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

# Week 9 - Amazon QuickSight, AI/ML (SageMaker), Blog 3 & Review Báo Cáo

## Thời Gian

26/11/2026 - 02/12/2026

---

## Mục Tiêu Tuần 9

- Hoàn thành bài lab cuối cùng của học phần **Data & Analytics**: trực quan hóa dữ liệu BI với **Amazon QuickSight** (`000073`).
- Lên văn phòng AWS ngày **27/11** để học chuyên đề **AI/ML Service on AWS** với **Amazon SageMaker** (`000200`) và thảo luận hoàn thiện báo cáo dự án với mentor.
- Viết và đăng **Bài Blog 3** lên cộng đồng AWS (hoàn thành đủ 3/3 bài blog yêu cầu).
- Rà soát, đồng bộ tài liệu Proposal, Workshop và hệ thống Worklog trên Hugo site.

---

## Ngày 26/11/2026 (Thứ Năm)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Học và thực hành bài cuối trong học phần **Data & Analytics (Modern Data Platform Engineering)**:
   - [Get started with Amazon QuickSight](https://000073.awsfcaj.com/)
2. Kết nối **Amazon QuickSight** với dữ liệu trong **Amazon S3** và **Amazon Athena**, nạp dữ liệu vào bộ nhớ tính toán tốc độ cao **SPICE** và xây dựng BI Dashboard tương tác.
3. **Viết và đăng Bài Blog 3 lên cộng đồng AWS:**
   - Biên soạn và đăng bài chia sẻ thứ 3 trong chuỗi bài Data Engineering: **"AWS Glue Bookmarks - Cách xử lý data tăng dần mà không tốn thêm chi phí"** lên cộng đồng AWS Study Group.
   - **Link bài đăng:** [AWS Glue Bookmarks - Cách xử lý data tăng dần mà không tốn thêm chi phí](https://www.facebook.com/share/p/1K4y4j7XvK/)

### Kết quả
- Hoàn thành trọn vẹn 4/4 bài lab của học phần **Data & Analytics** (`000035`, `000070`, `000072`, `000073`).
- Hoàn thành chỉ tiêu **3/3 bài Blog** đăng trên cộng đồng AWS.

---

## Ngày 27/11/2026 (Thứ Sáu) - Lên Văn Phòng AWS (Buổi 9)

**Thời gian:** 09:00 - 17:00  
**Địa điểm:** Văn phòng AWS - Bitexco Financial Tower, TP.HCM

### Công việc đã làm
1. **Học & Thực hành tại văn phòng (Buổi sáng):**
   - Học học phần **AI/ML Service on AWS (Artificial Intelligence & Machine Learning Excellence)**:
     - [Get started with Amazon SageMaker](https://000200.awsfcaj.com/)
2. **Chi tiết thực hành:**
   - Khởi tạo **Amazon SageMaker Notebook Instance / SageMaker Studio**, kết nối tập dữ liệu huấn luyện lưu trên Amazon S3.
   - Thực hành quy trình Machine Learning end-to-end: chuẩn bị dữ liệu (Data Preprocessing), huấn luyện mô hình (Model Training), triển khai Endpoint dự đoán thời gian thực (Real-time Inference Endpoint) và xóa Endpoint sau khi kiểm thử để tiết kiệm chi phí.
3. **Bàn luận về Project & Rà soát Báo cáo Thực tập tại văn phòng (Buổi chiều):**
   - Thảo luận với mentor về cách tích hợp tầng AI/ML (Amazon SageMaker cho dự báo thời gian giao hàng trong đề tài *GHN Logistics Analytics*, và Amazon Bedrock / Comprehend cho phân tích cảm xúc trong đề tài *GHN Data Lakehouse (Apache Iceberg)*).
   - Rà soát lại toàn bộ cấu trúc repo báo cáo thực tập Hugo (`1-Worklog`, `2-Proposal`, `3-BlogsPosted`, `4-EventParticipated`, `5-Workshop`), cập nhật đầy đủ 3 link bài blog cộng đồng và lịch trình các buổi học tại văn phòng.

### Kết quả
- Hoàn thành học phần **AI/ML Service on AWS** với Amazon SageMaker (`000200`).
- Đồng bộ xong lộ trình học tập và tiến độ dự án vào hệ thống báo cáo thực tập.

---

## Ngày 28/11/2026 (Thứ Bảy) & Ngày 29/11/2026 (Chủ Nhật)

**Thời gian:** Nghỉ cuối tuần  
**Địa điểm:** Nhà

- Nghỉ cuối tuần.

---

## Ngày 30/11/2026 (Thứ Hai)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Kiểm tra và chuẩn hóa toàn bộ nội dung mục `2-Proposal` trên Hugo site, liên kết rõ hai bản đề xuất chi tiết ([GHN Logistics Analytics Platform](../../2-Proposal/../2-Proposal/) và [Module 03: Data Lakehouse & Apache Iceberg (Member 3)](../../2-Proposal/../2-Proposal/)).
2. Rà soát lại các sơ đồ kiến trúc và bảng ước tính chi phí trong Proposal.

### Kết quả
- Phần Proposal hiển thị rõ ràng, mạch lạc trên cả giao diện Tiếng Việt và Tiếng Anh.

---

## Ngày 01/12/2026 (Thứ Ba)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Kiểm tra lại toàn bộ 11 phần của mục `5-Workshop` (**GHN Logistics Analytics Platform – Data Lakehouse & Apache Iceberg**).
2. Đối chiếu các file SQL `MERGE INTO`, script projection (`project_bronze_to_staging.py`) và hạ tầng AWS CDK Python (`cdk/stacks/analytics_stack.py`) để đảm bảo tính chính xác giữa mã nguồn trên [aws-workshop](https://github.com/nguyendinhtanloc-Org/aws-workshop/) và tài liệu báo cáo.

### Kết quả
- Tài liệu Workshop đạt độ hoàn thiện cao, dễ theo dõi cho người thực hành.

---

## Ngày 02/12/2026 (Thứ Tư)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Cập nhật thông tin 3 bài blog đã đăng vào mục `3-BlogsPosted`.
2. Chuẩn bị danh sách câu hỏi tổng kết lộ trình **FCJ Workforce Program** và nội dung báo cáo cho buổi lên văn phòng cuối cùng vào tuần tới (Tuần 10).

### Kết quả
- Hoàn tất toàn bộ mục tiêu của Tuần 9.

---

## Tổng Kết Tuần 9

### Kết quả đạt được
- Lên văn phòng AWS buổi thứ 9 (27/11/2026).
- Hoàn thành bài lab **Amazon QuickSight** (`000073`) và **Amazon SageMaker** (`000200`), qua đó hoàn tất toàn bộ danh mục bài lab cốt lõi của chương trình.
- Đăng thành công **Bài Blog 3/3** lên cộng đồng AWS.
- Chuẩn hóa hệ thống Worklog, Proposal, Blogs và Workshop trên Hugo site.

### Kế hoạch Tuần 10
- Đăng ký và tham gia **buổi lên văn phòng AWS thứ 10** (buổi học cuối tại văn phòng) để tổng kết chương trình **FCJ Workforce** và review tổng thể dự án với mentor.
- Thực hiện kiểm thử End-to-End (E2E) toàn bộ hệ thống Workshop từ đầu đến cuối.

---

## References

- [Get started with Amazon QuickSight](https://000073.awsfcaj.com/)
- [Get started with Amazon SageMaker](https://000200.awsfcaj.com/)
- [Bài Blog 3 trên cộng đồng AWS](https://www.facebook.com/share/p/1K4y4j7XvK/)
