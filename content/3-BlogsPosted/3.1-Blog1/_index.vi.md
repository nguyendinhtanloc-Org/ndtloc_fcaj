---
title: "AWS Glue - ETL dành cho người mới bắt đầu"
menuTitle: "AWS Glue - ETL Cơ Bản"
date: 2024-10-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# AWS Glue - ETL dành cho người mới bắt đầu

- **Tác giả:** Nguyễn Đình Tấn Lộc
- **Ngày đăng:** 28/10/2026 (Tuần 4)
- **Link bài viết trên Cộng đồng AWS:** [https://www.facebook.com/share/p/1CkAXpZ1RC/](https://www.facebook.com/share/p/1CkAXpZ1RC/)

![Ảnh minh chứng bài đăng Blog 1 - AWS Glue ETL](/images/blogs/blog1-aws-glue-etl.png)
*Ảnh chụp bài đăng "AWS Glue - ETL dành cho người mới bắt đầu" trên cộng đồng AWS Study Group*

---

## Hiện tại bạn có đang gặp những vấn đề này không?

- Khi bạn có data nhưng không biết gì về ETL để xử lý dữ liệu một cách hiệu quả.
- Muốn xây dựng một hệ thống có khả năng tự động hóa nhưng server không đủ tài nguyên.
- Dùng những dịch vụ đắt đỏ hơn, trong khi có thể dùng những dịch vụ rẻ hơn trên AWS để xây dựng hệ thống.

Nếu bạn đang gặp những vấn đề trên, thì chúc mừng bạn, bạn đang đọc đúng bài blog rồi đấy. **AWS Glue** có thể giải quyết được những vấn đề này cho bạn.

---

## AWS Glue là cái gì?

**AWS Glue** là một dịch vụ ETL của AWS. **ETL** là viết tắt của **Extract, Transform, Load**. Nghĩa là:

- **Extract:** Lấy data từ một nguồn nào đó, có thể là S3, database hoặc API.
- **Transform:** Xử lý, chuyển đổi data theo nhu cầu của bạn.
- **Load:** Ghi data đã xử lý vào nơi bạn cần, ví dụ như data warehouse hay data lake.

Điểm hay của Glue là nó hoạt động theo kiểu **serverless**. Nghĩa là bạn không cần phải tự quản lý server hay cài đặt môi trường xử lý phức tạp. Bạn cấu hình nguồn dữ liệu và logic xử lý, còn AWS cung cấp môi trường để chạy job.

---

## Tại sao nên dùng Glue?

Mình sẽ so sánh nhanh Glue với cách làm truyền thống trên EC2 để bạn thấy sự khác biệt.

### Cách cũ: Dùng EC2
- Phải quản lý server và trả tiền cho tài nguyên được cấp phát trong thời gian sử dụng.
- Tự cài đặt và quản lý Python, Spark cùng các thư viện cần thiết.
- Phải tự thiết kế cơ chế mở rộng tài nguyên khi dữ liệu tăng lên.
- Cần thời gian để cấu hình và bảo trì môi trường.

### AWS Glue
- Tính phí theo tài nguyên và thời gian chạy job.
- AWS quản lý môi trường thực thi.
- Hỗ trợ mở rộng tài nguyên xử lý theo cấu hình.
- Giảm công sức quản lý hạ tầng cho pipeline ETL.

Thực tế, Glue không phải lúc nào cũng rẻ hơn EC2. Chi phí còn phụ thuộc vào lượng dữ liệu, thời gian chạy, số lượng worker và tần suất xử lý. Tuy nhiên, với những pipeline batch không chạy liên tục, Glue có thể giúp giảm công sức vận hành và tránh phải duy trì một server riêng cho công việc ETL.

---

## Glue có 3 thành phần chính mà bạn cần biết

### 1. Glue Crawler
Crawler có nhiệm vụ quét dữ liệu của bạn. Nó có thể nhận diện cấu trúc dữ liệu từ những định dạng như CSV, JSON hoặc Parquet, sau đó tạo hoặc cập nhật schema trong Data Catalog.

Nhờ vậy, bạn không cần phải định nghĩa toàn bộ cấu trúc bảng bằng tay.

### 2. Glue Job
Job là nơi thực thi logic xử lý dữ liệu. Bạn có thể viết bằng Python hoặc Scala; với các job Spark, Glue sẽ chạy code trong môi trường Apache Spark.

Nói đơn giản, bạn tập trung vào logic xử lý dữ liệu, còn AWS quản lý phần lớn hạ tầng thực thi.

### 3. Glue Data Catalog
Catalog giống như một thư viện lưu thông tin về dữ liệu, bao gồm database, table và schema.

Khi cần tìm hiểu dữ liệu đang được tổ chức như thế nào, bạn có thể tra cứu thông tin trong Catalog thay vì phải kiểm tra từng file thủ công.

---

## Chi phí sử dụng Glue như thế nào?

Chi phí của Glue phụ thuộc vào loại job, tài nguyên sử dụng, thời gian chạy và khu vực AWS.

Các thành phần cần quan tâm:
- **Glue Crawler:** Tính phí theo thời gian chạy và tài nguyên được sử dụng.
- **Glue Job:** Với các job sử dụng worker theo DPU, chi phí phụ thuộc vào số DPU và thời gian chạy.
- **Glue Data Catalog:** Có hạn mức miễn phí theo chính sách hiện hành; các hoạt động lưu trữ metadata và truy vấn vượt hạn mức có thể phát sinh phí.

**Ví dụ:** Nếu một job sử dụng `2 DPU` trong `30 phút` và mức giá là `0,44 USD/DPU-giờ`, chi phí ước tính sẽ là:

```
2 DPU × 0,5 giờ × 0,44 USD = 0,44 USD / job
```

Nếu chạy 20 lần trong một tháng, chi phí phần job sẽ khoảng **8,80 USD/tháng**.

> **Lưu ý:** Đây chỉ là ví dụ minh họa, chưa bao gồm Crawler, các dịch vụ liên quan, lưu trữ, truyền dữ liệu hoặc các khoản phí khác. Bạn nên kiểm tra bảng giá AWS Glue tại khu vực triển khai trước khi ước tính ngân sách thực tế.

---

## Một số lưu ý khi dùng Glue

### Những thứ nên làm

1. **Bật Glue Job Bookmarks**
   - Nếu dữ liệu tăng dần theo ngày, chẳng hạn mỗi ngày có thêm một file mới, Job Bookmarks có thể giúp job theo dõi dữ liệu đã xử lý và hạn chế xử lý lại dữ liệu cũ.
   - Tuy nhiên, bạn cần cấu hình nguồn dữ liệu và logic xử lý phù hợp; Bookmarks không tự động đảm bảo mọi dữ liệu đều được xử lý đúng một lần.
2. **Dùng Parquet thay vì CSV khi phù hợp**
   - Parquet là định dạng lưu trữ dạng cột, thường giúp giảm dung lượng lưu trữ và tăng hiệu quả đọc dữ liệu khi chỉ cần một số cột nhất định.
   - Với dữ liệu lớn, điều này có thể cải thiện hiệu năng và giảm chi phí xử lý.
3. **Thiết kế job phù hợp với khối lượng dữ liệu**
   - Không phải cứ chia nhỏ job là sẽ tiết kiệm chi phí hơn. Bạn nên phân chia theo từng bước xử lý có ý nghĩa, theo dõi thời gian chạy và tối ưu tài nguyên để cân bằng giữa hiệu năng, khả năng bảo trì và chi phí.

### Những lỗi thường gặp

- Quên kiểm tra job đang chạy hoặc cấu hình lịch chạy, dẫn đến phát sinh chi phí ngoài dự kiến.
- Đọc quá nhiều dữ liệu không cần thiết hoặc cấu hình tài nguyên chưa phù hợp.
- Không dọn dẹp các tài nguyên thử nghiệm không còn sử dụng, như crawler, job và các tài nguyên liên quan.
- Dùng Glue cho bài toán xử lý real-time. Glue phù hợp với ETL batch hơn; nếu cần xử lý sự kiện liên tục với độ trễ thấp, bạn có thể tìm hiểu **Amazon Kinesis** hoặc các dịch vụ streaming phù hợp.

---

## Khi nào nên dùng Glue và khi nào không?

### Nên dùng Glue khi:
- Bạn cần xử lý batch data theo giờ hoặc theo ngày.
- Cần di chuyển dữ liệu từ S3 sang Redshift.
- Cần transform dữ liệu trước khi phân tích.
- Muốn xây dựng data lake hoặc data warehouse.
- Muốn giảm công sức quản lý hạ tầng ETL.

### Không nhất thiết phải dùng Glue khi:
- Bạn cần xử lý sự kiện real-time với độ trễ thấp.
- Dữ liệu rất nhỏ và chỉ cần một tác vụ đơn giản chạy một lần.
- Logic ETL không phức tạp, có thể xử lý bằng Python hoặc **AWS Lambda** với chi phí phù hợp hơn.

Điều quan trọng là lựa chọn dịch vụ dựa trên khối lượng dữ liệu, tần suất chạy, yêu cầu độ trễ và ngân sách, thay vì mặc định rằng một dịch vụ luôn rẻ hơn dịch vụ còn lại.

---

## Tóm lại

**AWS Glue** là một dịch vụ ETL theo mô hình serverless. Điểm mạnh của nó là giảm công sức quản lý server, cung cấp môi trường thực thi và hỗ trợ mở rộng tài nguyên xử lý theo cấu hình.

Nếu bạn đang cần xử lý batch data mà không muốn đau đầu với việc quản lý server, thì Glue là một lựa chọn đáng để thử.

Nếu bạn thích xem video hơn là đọc, AWS có video hướng dẫn cơ bản về Glue tại đây:
- [AWS Glue Introductory Video (YouTube)](https://www.youtube.com/watch?v=weWeaM5-EHc)

**Tags:** `#AWS` `#Glue` `#ETL` `#DataEngineering` `#Serverless` `#CloudComputing` `#DataPipeline` `#awsstudygroup` `#fcaicloud` `#cloudjourney`
