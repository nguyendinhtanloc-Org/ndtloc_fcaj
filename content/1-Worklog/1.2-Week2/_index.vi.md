---
title: "Week 2 - Nền Tảng AWS: IAM, VPC, EC2 & Khảo Sát Đề Tài Project"
menuTitle: "Tuần 2 (08/10 - 14/10)"
date: 2024-10-01
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

# Week 2 - Nền Tảng AWS: IAM, VPC, EC2 & Khảo Sát Đề Tài Project

## Thời Gian

08/10/2026 - 14/10/2026

---

## Mục Tiêu Tuần 2

- Hoàn thành các bài lab cốt lõi về định danh, mạng và máy chủ ảo trong học phần **Explore AWS Services - Building Your AWS Foundation** (IAM, IAM Role, VPC, EC2, Cloud9, AWS CLI, Lightsail).
- Hiểu rõ cách thiết kế kiến trúc mạng VPC đa tầng (Public/Private Subnets, Route Tables, Internet Gateway, NAT Gateway) và cấp quyền cho ứng dụng qua IAM Role.
- Nghiên cứu bài toán phân tích dữ liệu thực tế để chuẩn bị nội dung thảo luận Proposal với mentor vào tuần tới.

---

## Ngày 08/10/2026 (Thứ Năm)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Hoàn thành thực hành chuyên sâu về quản lý định danh và phân quyền:
   - [Access Management with AWS Identity and Access Management (AWS IAM)](https://000002.awsfcaj.com/)
   - [Grant application permissions to access AWS services through IAM Role (AWS IAM)](https://000048.awsfcaj.com/)
2. Thực hành viết Custom IAM Policy ở định dạng JSON để giới hạn quyền truy cập theo từng hành động (`Action`) và tài nguyên (`Resource`).
3. Tìm hiểu cơ chế **IAM Role** và **Instance Profile**: cách cấp quyền cho dịch vụ/ứng dụng trên EC2 gọi tới S3 hoặc CloudWatch mà không cần lưu cứng (hard-code) Access Key / Secret Key trong mã nguồn.

### Kết quả
- Nắm vững sự khác biệt giữa IAM User, IAM Group và IAM Role.
- Thực hành gán IAM Role cho EC2 thành công, tạo tiền đề quan trọng cho việc cấu hình Apache Iceberg Lakehouse với AWS Glue Data Catalog & Athena v3 trong bài Workshop sau này.

### Vấn đề gặp phải
- Ban đầu gán thiếu quyền trong JSON policy dẫn đến lỗi `AccessDenied` khi kiểm thử (Đã giải quyết bằng cách kiểm tra lại ARN và dùng IAM Policy Simulator).

---

## Ngày 09/10/2026 (Thứ Sáu)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Học và thực hành thiết kế hạ tầng mạng đám mây với Amazon VPC:
   - [Deploy network infrastructure with Amazon Virtual Private Cloud (Amazon VPC)](https://000003.awsfcaj.com/)
2. Thực hành khởi tạo Custom VPC với dải CIDR `10.0.0.0/16`, chia thành các Public Subnets và Private Subnets trải trên 2 Availability Zones (`ap-southeast-1a`, `ap-southeast-1b`).
3. Cấu hình **Internet Gateway (IGW)** cho Public Subnet, **NAT Gateway** cho Private Subnet, thiết lập **Route Tables**, **Security Groups** (stateful) và **Network ACLs** (stateless).

### Kết quả
- Triển khai thành công kiến trúc mạng VPC chuẩn multi-AZ.
- Hiểu rõ luồng đi của gói tin từ Internet vào Public Subnet và cách các máy chủ trong Private Subnet kết nối ra ngoài cập nhật gói phần mềm thông qua NAT Gateway.

### Vấn đề gặp phải
- Quên xóa Elastic IP và NAT Gateway sau khi làm lab có thể gây tốn phí theo giờ (Đã giải quyết bằng cách kiểm tra và xóa ngay NAT Gateway/EIP sau khi hoàn thành bài lab).

---

## Ngày 10/10/2026 (Thứ Bảy) & Ngày 11/10/2026 (Chủ Nhật)

**Thời gian:** Nghỉ cuối tuần  
**Địa điểm:** Nhà

- Nghỉ cuối tuần và ôn tập lại sơ đồ kiến trúc mạng VPC, cách phân chia CIDR block cho các tầng ứng dụng và cơ sở dữ liệu.

---

## Ngày 12/10/2026 (Thứ Hai)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Học và thực hành triển khai máy chủ ảo và môi trường phát triển trên đám mây:
   - [Getting Started and Deploying Applications on Amazon Compute Cloud (Amazon EC2)](https://000004.awsfcaj.com/)
   - [Use the Cloud IDE in the browser with AWS Cloud9](https://000049.awsfcaj.com/)
2. Khởi tạo EC2 instance (Amazon Linux 2023 / Ubuntu) thuộc gói Free Tier (`t2.micro` / `t3.micro`), cấu hình Key Pair để kết nối SSH và mở port HTTP/SSH trên Security Group.
3. Cài đặt web server mẫu trên EC2 thông qua User Data script và trải nghiệm lập trình trực tiếp trên trình duyệt với AWS Cloud9.

### Kết quả
- Triển khai và truy cập thành công ứng dụng web chạy trên EC2 instance.
- Biết cách sử dụng User Data để tự động hóa bước cài đặt gói phần mềm khi khởi động EC2.

### Vấn đề gặp phải
- Kết nối SSH bị lỗi `WARNING: UNPROTECTED PRIVATE KEY FILE!` trên macOS (Đã giải quyết bằng lệnh `chmod 400 keypair.pem`).

---

## Ngày 13/10/2026 (Thứ Ba)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. Học và thực hành quản trị AWS qua giao diện dòng lệnh và tối ưu chi phí compute:
   - [Using AWS CLI on Amazon EC2 (Windows/Ubuntu)](https://000011.awsfcaj.com/)
   - [Optimize compute costs with Amazon Lightsail (Amazon Lightsail)](https://000045.awsfcaj.com/)
2. Cài đặt **AWS CLI v2**, thực hành thao tác kiểm tra tài nguyên (`aws s3 ls`, `aws ec2 describe-instances`) thông qua IAM Role gắn vào EC2.
3. Thử nghiệm triển khai nhanh workload nhỏ trên **Amazon Lightsail** và so sánh mô hình chi phí cố định hàng tháng của Lightsail với độ linh hoạt của Amazon EC2.

### Kết quả
- Sử dụng thành thạo AWS CLI trên môi trường Linux/macOS để tự động hóa thao tác với AWS.
- Hiểu rõ khi nào nên chọn Amazon Lightsail và khi nào nên dùng Amazon EC2.

---

## Ngày 14/10/2026 (Thứ Tư)

**Thời gian:** 08:30 - 17:00  
**Địa điểm:** Nhà

### Công việc đã làm
1. **Bàn luận & Khảo sát đề tài Project (Online cùng nhóm):**
   - Tìm hiểu hai bài toán thực tế cho phần **Proposal**:
     1. **GHN Logistics Analytics Platform**: Phân tích dữ liệu vận chuyển từ GHN API để tối ưu tỷ lệ giao hàng thành công và dự báo chi phí vận chuyển.
     2. **Module 03: Data Lakehouse & Apache Iceberg (Member 3)**: Thu thập và phân tích cảm xúc (Sentiment Analysis) dữ liệu mạng xã hội theo thời gian thực.
   - Tìm hiểu song song đề tài **Workshop cá nhân**: Xây dựng hệ thống **GHN Logistics Analytics Platform – Data Lakehouse & Apache Iceberg** (Member 3: Apache Iceberg Medallion Lakehouse, Trino/Athena v3, Step Functions & AWS CDK Python).
2. Tổng hợp danh sách các dịch vụ AWS dự kiến sử dụng và chuẩn bị tài liệu để lên văn phòng ngày 16/10 trao đổi trực tiếp với mentor.

### Kết quả
- Lên được khung ý tưởng cho Proposal và đề tài Workshop Monitoring.
- Hoàn tất chuẩn bị nội dung cho buổi lên văn phòng thứ 2.

---

## Tổng Kết Tuần 2

### Kết quả đạt được
- Hoàn thành 6 bài lab quan trọng trong nhóm **Building Your AWS Foundation**: IAM (`000002`), IAM Role (`000048`), VPC (`000003`), EC2 (`000004`), Cloud9 (`000049`), AWS CLI (`000011`) và Lightsail (`000045`).
- Thành thạo cách dựng mạng VPC, khởi tạo EC2, phân quyền bằng IAM Role và thao tác qua AWS CLI.
- Phác thảo xong ý tưởng ban đầu cho Proposal và Workshop.

### Kế hoạch Tuần 3
- Lên văn phòng AWS vào ngày **16/10** và **21/10**.
- Học tiếp các dịch vụ **Amazon S3, Amazon RDS, EC2 Auto Scaling, CloudWatch, Route 53, Highly Available Web App** và bắt đầu học phần **Migrate to AWS**.
- Trình bày ý tưởng Proposal với mentor tại văn phòng để nhận góp ý chỉnh sửa.

---

## References

- [Access Management with AWS IAM](https://000002.awsfcaj.com/)
- [Grant application permissions through IAM Role](https://000048.awsfcaj.com/)
- [Deploy network infrastructure with Amazon VPC](https://000003.awsfcaj.com/)
- [Getting Started and Deploying Applications on Amazon EC2](https://000004.awsfcaj.com/)
- [Use the Cloud IDE in the browser with AWS Cloud9](https://000049.awsfcaj.com/)
- [Using AWS CLI on Amazon EC2 (Windows/Ubuntu)](https://000011.awsfcaj.com/)
- [Optimize compute costs with Amazon Lightsail](https://000045.awsfcaj.com/)
