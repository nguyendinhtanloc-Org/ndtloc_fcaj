---
title: "AWS Glue vs AWS Lambda - Chọn cái nào cho công việc ETL của bạn?"
menuTitle: "AWS Glue vs AWS Lambda"
date: 2024-10-01
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# AWS Glue vs AWS Lambda - Chọn cái nào cho công việc ETL của bạn?

- **Tác giả:** Nguyễn Đình Tấn Lộc
- **Ngày đăng:** 11/11/2026 (Tuần 6)
- **Link bài viết trên Cộng đồng AWS:** [https://www.facebook.com/share/p/1MEdvLQcVQ/](https://www.facebook.com/share/p/1MEdvLQcVQ/)

![Ảnh minh chứng bài đăng Blog 2 - AWS Glue vs AWS Lambda](/images/blogs/blog2-glue-vs-lambda.png)
*Ảnh chụp bài đăng "AWS Glue vs AWS Lambda - Chọn cái nào cho công việc ETL của bạn?" trên cộng đồng AWS Study Group*

---

Bạn đang phân vân giữa **AWS Glue** và **AWS Lambda** khi cần xử lý data, thì bài này dành cho bạn. Mình sẽ so sánh cả hai theo cách dễ hiểu nhất để bạn có thể chọn được công cụ phù hợp.

---

## Glue vs Lambda khác nhau ở đâu?

Trước tiên, mình nói nhanh về bản chất của hai dịch vụ này đã:

- **AWS Lambda** là dịch vụ chạy code theo sự kiện. Bạn viết function, mỗi khi có trigger thì function đó chạy. Lambda phù hợp cho những tác vụ nhỏ, chạy nhanh, chẳng hạn xử lý một file hoặc gọi API.
- **AWS Glue** là dịch vụ ETL, phù hợp với các pipeline xử lý dữ liệu theo batch. Glue hỗ trợ Apache Spark để xử lý dữ liệu lớn, join nhiều bảng và thực hiện các phép biến đổi phức tạp.

Nói đơn giản thì **Lambda** giống như một nhân viên làm việc nhanh, xử lý từng việc nhỏ. Còn **Glue** giống như một đội ngũ chuyên xử lý những công việc dữ liệu lớn và phức tạp.

---

## So sánh nhanh Glue và Lambda

| Tiêu chí | AWS Lambda | AWS Glue |
|----------|------------|----------|
| **1. Mục đích chính** | Chạy function theo sự kiện | Xây dựng và thực thi pipeline ETL |
| **2. Khả năng xử lý dữ liệu** | Phù hợp với dữ liệu nhỏ hoặc tác vụ hoàn thành trong thời gian ngắn | Phù hợp với dữ liệu lớn, join nhiều bảng và xử lý bằng Apache Spark |
| **3. Giới hạn tài nguyên** | Tối đa **10.240 MB RAM (10 GB)** (không phải 3 GB như nhiều bài viết cũ đề cập) | Tài nguyên phụ thuộc vào loại job và cấu hình worker được chọn |
| **4. Thời gian chạy tối đa** | Tối đa **15 phút** cho mỗi lần thực thi | Phụ thuộc vào loại job và cấu hình; không có một giới hạn cứng 15 phút như Lambda |
| **5. Cách tính phí** | Tính phí dựa trên số request, thời gian thực thi và lượng bộ nhớ sử dụng | Với các job Spark sử dụng DPU, chi phí phụ thuộc vào tài nguyên và thời gian chạy |
| **6. Quản lý server** | Không cần tự quản lý server | Cũng không cần tự quản lý server cho môi trường thực thi ETL |
| **7. Ngôn ngữ lập trình** | Hỗ trợ nhiều runtime: Python, Node.js, Java, Go và các runtime khác | Hỗ trợ Python và Scala cho các job Spark, cùng những lựa chọn khác tùy loại job |
| **8. Độ phức tạp khi triển khai** | Thường đơn giản hơn với những tác vụ nhỏ | Cần tìm hiểu thêm về job, nguồn dữ liệu, schema, worker và cách tối ưu chi phí |

---

## Khi nào nên dùng Lambda?

**Lambda phù hợp khi:**
- Bạn cần xử lý dữ liệu nhỏ, chẳng hạn một vài file CSV mỗi ngày.
- Tác vụ có thể hoàn thành trong vòng 15 phút.
- Cần trigger từ S3, API Gateway hoặc các sự kiện khác.
- Logic xử lý đơn giản, không cần đến Spark.
- Muốn triển khai nhanh và kiểm soát chi phí cho tác vụ nhỏ.

**Ví dụ thực tế:**
Có một S3 bucket chứa file CSV được upload mỗi ngày. Bạn muốn mỗi khi có file mới, hệ thống tự động kiểm tra dữ liệu, validate các trường cần thiết rồi ghi kết quả vào database. Trong trường hợp này, Lambda là lựa chọn hợp lý nếu file đủ nhỏ và quá trình xử lý hoàn thành trong giới hạn thời gian, bộ nhớ của Lambda.

---

## Khi nào nên dùng Glue?

**Glue phù hợp khi:**
- Bạn cần xử lý dữ liệu lớn.
- Cần join nhiều bảng hoặc aggregate phức tạp.
- Chạy ETL theo lịch, chẳng hạn mỗi đêm một lần.
- Cần sử dụng Apache Spark để xử lý dữ liệu phân tán.
- Pipeline có nhiều bước transform và cần quản lý quá trình xử lý dữ liệu.

**Ví dụ thực tế:**
Bạn có dữ liệu bán hàng từ nhiều nguồn, cần join các bảng, làm sạch dữ liệu, aggregate theo ngày rồi ghi kết quả vào Amazon Redshift để phân tích. Với khối lượng dữ liệu đủ lớn và các phép biến đổi phức tạp, Glue có thể phù hợp hơn Lambda.

---

## So sánh chi phí

### AWS Lambda
Bạn trả tiền theo số lần gọi và thời gian thực thi, dựa trên lượng bộ nhớ được cấp phát. Lambda có mức miễn phí hàng tháng gồm **1 triệu request** và **400.000 GB-giây** tính toán, theo điều kiện của chương trình Free Tier áp dụng. Những tác vụ nhỏ có thể có chi phí rất thấp nếu nằm trong hạn mức miễn phí.

### AWS Glue
Với các job Spark tính theo DPU-giờ, chi phí phụ thuộc vào loại job, cấu hình tài nguyên, thời gian chạy và khu vực AWS.
- **Ví dụ minh họa:** Nếu một job sử dụng `2 DPU` trong `30 phút` và đơn giá giả định là `0,44 USD/DPU-giờ`, chi phí phần job sẽ là:
  ```
  2 × 0,5 × 0,44 = 0,44 USD / lần chạy
  ```
  *(Đây là ví dụ tính toán theo đơn giá giả định, không phải báo giá áp dụng cho mọi loại Glue job. Crawler và các dịch vụ liên quan có thể phát sinh chi phí riêng).*

### Ví dụ 1: Có 100 file CSV mỗi ngày, mỗi file 10 MB
- Nếu mỗi file được xử lý bằng một lần gọi **Lambda** và mỗi lần chạy mất 5 giây, tổng thời gian thực thi là khoảng 500 giây mỗi ngày. Trường hợp này có thể có chi phí Lambda thấp nếu nằm trong hạn mức miễn phí (tuy nhiên vẫn cần tính đến bộ nhớ sử dụng, số request và các dịch vụ liên quan).
- Nếu dùng **Glue**, bạn cần cân nhắc thời gian khởi động job, tài nguyên worker và cách tổ chức pipeline. Với các file nhỏ, chạy riêng một job Glue cho từng file thường không phải lựa chọn tối ưu. Nếu cần Glue, có thể gom dữ liệu để xử lý theo batch.

### Ví dụ 2: Có một file 10 GB mỗi ngày
- **AWS Lambda:** Không bị giới hạn trực tiếp bởi kích thước file 3 GB, nhưng Lambda chỉ có tối đa 10 GB RAM và 15 phút thực thi. Việc xử lý file 10 GB có thể không khả thi nếu phải đọc toàn bộ file vào bộ nhớ.
- **AWS Glue:** Có thể phù hợp hơn nếu cần xử lý dữ liệu lớn bằng Spark. Thời gian chạy và chi phí thực tế phụ thuộc vào cấu trúc dữ liệu, cách đọc file, mức độ biến đổi và cấu hình worker.

Điểm quan trọng là không thể khẳng định Glue luôn xử lý file 10 GB trong 5–10 phút hoặc luôn rẻ hơn Lambda. Bạn cần benchmark với dữ liệu và cấu hình thực tế.

---

## Những sai lầm thường gặp

### Sai lầm 1: Dùng Lambda để xử lý dữ liệu lớn
Nhiều bạn thấy Lambda rẻ nên dùng để xử lý file lớn. Nhưng nếu phải đọc toàn bộ file vào RAM hoặc xử lý vượt quá 15 phút, function có thể thất bại.
- **Giải pháp:** Tối ưu cách đọc dữ liệu, chia nhỏ tác vụ hoặc cân nhắc Glue khi cần xử lý phân tán.

### Sai lầm 2: Dùng Glue cho việc quá nhỏ
Nếu chỉ cần xử lý một file CSV nhỏ với vài bước đơn giản, Lambda có thể dễ triển khai và tiết kiệm hơn. Tuy nhiên, nếu tác vụ cần chạy Spark hoặc tích hợp sâu với pipeline ETL hiện có, Glue vẫn có thể là lựa chọn phù hợp.

### Sai lầm 3: Không kiểm soát chi phí Glue
Crawler và job Glue không mặc định liên tục tiêu tốn tiền chỉ vì chúng tồn tại. Chi phí chủ yếu phát sinh khi các hoạt động tính phí được thực thi, cùng với những tài nguyên liên quan. Bạn nên kiểm tra lịch chạy, thời gian thực thi và các tài nguyên đang sử dụng để tránh chi phí ngoài dự kiến.

---

## Tóm lại

- **Chọn Lambda khi:** Dữ liệu nhỏ, xử lý nhanh, cần trigger theo sự kiện, logic xử lý đơn giản và muốn triển khai nhanh cho từng tác vụ độc lập.
- **Chọn Glue khi:** Cần xử lý batch dữ liệu lớn, ETL có nhiều bước biến đổi, cần join/aggregate hoặc xử lý phân tán bằng Spark, và muốn xây dựng pipeline dữ liệu phục vụ data lake hoặc data warehouse.

Nếu bạn vẫn phân vân, hãy bắt đầu bằng cách xác định kích thước dữ liệu, thời gian xử lý, mức độ phức tạp và tần suất chạy. Với tác vụ nhỏ, Lambda thường là điểm khởi đầu hợp lý. Khi nhu cầu xử lý dữ liệu lớn và phức tạp hơn, hãy cân nhắc Glue.

Nếu bạn muốn tìm hiểu thêm, có thể xem video hướng dẫn tại đây:
- [AWS Glue vs AWS Lambda Reference Video (YouTube)](https://www.youtube.com/watch?v=b7KzJcXY4TQ)

**Tags:** `#AWS` `#Glue` `#Lambda` `#ETL` `#DataEngineering` `#Serverless` `#CloudComputing` `#DataPipeline` `#awsstudygroup` `#fcaicloud` `#cloudjourney`
