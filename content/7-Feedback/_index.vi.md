---
title: "Feedback - Phản Hồi & Chia Sẻ"
menuTitle: "Phản Hồi & Chia Sẻ"
date: 2024-10-01
weight: 8
chapter: false
pre: " <b> 7. </b> "
---

# Feedback - Phản Hồi & Chia Sẻ

## Tổng Quan

Phần này ghi lại những phản hồi chân thực của tôi về chương trình thực tập **AWS First Cloud AI Journey (FCAJ / FCJ Workforce)** cũng như những kinh nghiệm, bài học thực tế rút ra sau 3 tháng học tập và làm việc (01/10/2026 – 23/12/2026).

---

## Phản Hồi Về Chương Trình FCAJ

### Điều ấn tượng nhất của chương trình
1. **Lộ trình học tập thực chiến và có hệ thống:** Hệ thống hơn 60 bài lab trên **The First Cloud Journey** được sắp xếp rất khoa học từ bước tạo tài khoản, quản lý chi phí (AWS Budgets), xây dựng nền tảng (IAM, VPC, EC2, S3, RDS) cho tới các chuyên đề nâng cao (Migrate, Optimizing 5 trụ cột, Serverless, Containers, Data & Analytics và AI/ML).
2. **Môi trường học tập tại văn phòng AWS (Bitexco Financial Tower):** Các buổi lên văn phòng trực tiếp giúp sinh viên được trải nghiệm môi trường làm việc chuyên nghiệp, được kết nối với các bạn cùng đam mê từ nhiều trường đại học và được trao đổi trực tiếp với mentor.
3. **Đánh giá qua sản phẩm thực tế:** Chương trình không đánh giá bằng lý thuyết suông mà thông qua khả năng tự tay thiết kế Proposal, dựng hệ thống thực tế, viết tài liệu hướng dẫn Workshop và viết blog chia sẻ cho cộng đồng.

### Điều có thể cải thiện
- Một số giao diện trên AWS Management Console được AWS cập nhật mới nhanh hơn so với ảnh chụp màn hình trong một vài bài lab cũ, khiến người mới đôi khi cần mất thêm thời gian đối chiếu vị trí nút bấm.

### Đề xuất cho chương trình
- Tổ chức thêm các buổi thảo luận chuyên đề ngắn (Lightning Talks 15–20 phút) giữa các nhóm có cùng hướng chuyên ngành (ví dụ: nhóm làm về **Data Engineering & Analytics** hoặc **Observability & DevOps**) trong các buổi lên văn phòng để các nhóm học hỏi chéo kiến trúc của nhau nhiều hơn.

---

## Chia Sẻ Kinh Nghiệm Học Tập & Thực Hành AWS

### Kinh nghiệm học AWS hiệu quả trong kỳ thực tập
1. **Luôn bắt đầu bằng Quản lý Chi phí (Cost Management) và IAM:** Bài học đầu tiên về **AWS Budgets** (`000007`) và **AWS IAM** (`000002`) là quan trọng nhất. Thiết lập cảnh báo ngân sách ngay từ tuần 1 giúp bạn yên tâm thực hành mà không sợ phát sinh hóa đơn ngoài ý muốn.
2. **Hiểu kiến trúc trước khi bấm Console, và tự động hóa bằng IaC:** Khi làm bất kỳ bài lab nào hay khi dựng Workshop, việc vẽ sơ đồ luồng dữ liệu trước rồi dùng **AWS CDK (Python) / CloudFormation** giúp hiểu sâu mối liên hệ giữa VPC, Security Group, IAM Role và các dịch vụ AWS.
3. **Học đi đôi với ghi chép Worklog và viết Blog:** Việc ghi lại kết quả, lỗi gặp phải sau mỗi buổi học và đúc kết thành 3 bài blog đăng lên cộng đồng giúp kiến thức đọng lại lâu hơn rất nhiều.

### Bài học lớn nhất đã rút ra
- Trong kỹ thuật đám mây và Data Engineering, một hệ thống tốt không chỉ là hệ thống *"chạy được"*, mà phải trả lời được 5 câu hỏi của **AWS Well-Architected Framework**: Có dễ vận hành và giám sát không? Có an toàn (Least Privilege) không? Có chịu lỗi tốt không? Hiệu năng có tối ưu không? Và chi phí có hợp lý không?

### Lời khuyên dành cho các bạn FCAJers khóa tiếp theo
- Hãy chủ động lên văn phòng AWS đúng lịch và chuẩn bị sẵn câu hỏi hoặc bản nháp kiến trúc trước mỗi buổi gặp mentor — bạn sẽ nhận được rất nhiều góp ý thực tế mà sách vở không có.
- Đừng quên chạy `cdk destroy --all` / `docker compose down -v` hoặc kiểm tra **AWS Cost Explorer / Resource Groups** cuối mỗi ngày làm lab để dọn sạch các tài nguyên tính phí theo giờ (như NAT Gateway, Elastic IP, RDS, EKS).

---

## Kết Luận

Kỳ thực tập 3 tháng tại **AWS First Cloud AI Journey (FCAJ)** là một cột mốc vô cùng quý giá đối với một sinh viên ngành **Data Engineering** tại **HCMUTE** như tôi. Em xin gửi lời cảm ơn chân thành tới đội ngũ Mentors, ban tổ chức chương trình **FCJ Workforce** và cộng đồng **AWS Study Group Vietnam** đã luôn đồng hành, hướng dẫn và tạo điều kiện tốt nhất để em hoàn thành kỳ thực tập này.

---

## References

- [The First Cloud Journey](https://cloudjourney.awsstudygroup.com/)
- [AWS Study Group Vietnam](https://www.facebook.com/groups/awsstudygroup)
