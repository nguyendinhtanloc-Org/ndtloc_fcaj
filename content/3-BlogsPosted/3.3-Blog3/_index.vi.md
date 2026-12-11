---
title: "AWS Glue Bookmarks - Cách xử lý data tăng dần mà không tốn thêm chi phí"
menuTitle: "AWS Glue Job Bookmarks"
date: 2024-10-01
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# AWS Glue Bookmarks - Cách xử lý data tăng dần mà không tốn thêm chi phí

- **Tác giả:** Nguyễn Đình Tấn Lộc
- **Ngày đăng:** 26/11/2026 (Tuần 9)
- **Link bài viết trên Cộng đồng AWS:** [https://www.facebook.com/share/p/1K4y4j7XvK/](https://www.facebook.com/share/p/1K4y4j7XvK/)

![Ảnh minh chứng bài đăng Blog 3 - AWS Glue Bookmarks](/images/blogs/blog3-glue-bookmarks.png)
*Ảnh chụp bài đăng "AWS Glue Bookmarks - Cách xử lý data tăng dần mà không tốn thêm chi phí" trên cộng đồng AWS Study Group*

---

Nếu bạn đang dùng Glue để xử lý data mỗi ngày và nhận ra rằng job cứ phải xử lý lại toàn bộ data cũ mỗi lần chạy, thì bài này dành cho bạn. **AWS Glue Job Bookmarks** có thể giúp giải quyết vấn đề đó.

---

## Vấn đề khi xử lý data mỗi ngày

Giả sử bạn có một S3 bucket, mỗi ngày có một file CSV mới được upload lên. Bạn tạo một Glue Job để xử lý data từ bucket đó mỗi đêm.

Nếu không dùng Bookmarks và job đọc toàn bộ dữ liệu trong bucket mỗi lần chạy, lượng data cần xử lý sẽ tăng dần theo thời gian:
- Ngày thứ nhất, dữ liệu còn ít nên job chạy nhanh.
- Nhưng đến ngày thứ 30, thứ 60 hay thứ 90, job có thể phải đọc và xử lý nhiều dữ liệu hơn, khiến thời gian chạy và chi phí tăng lên.

Đây chính là lúc **Glue Bookmarks** phát huy tác dụng.

---

## Glue Bookmarks là gì?

**Glue Bookmarks** là tính năng giúp AWS Glue theo dõi tiến độ xử lý dữ liệu giữa các lần chạy job.

Với những nguồn dữ liệu được hỗ trợ, chẳng hạn file trên Amazon S3, Bookmarks có thể giúp job nhận biết dữ liệu đã được xử lý để tránh đọc lại những dữ liệu đó trong các lần chạy tiếp theo.

Nói đơn giản, Bookmarks giống như một cuốn sổ ghi chú. Job lưu lại trạng thái xử lý trước đó để lần chạy sau có thể tiếp tục với dữ liệu mới.

> **Lưu ý:** Bookmarks không tự động đảm bảo mọi dữ liệu chỉ được xử lý đúng một lần. Bạn vẫn cần cấu hình nguồn dữ liệu, cách ghi kết quả và cơ chế xử lý lỗi phù hợp.

---

## Tại sao nên dùng Bookmarks?

### Không dùng Bookmarks
- Job có thể đọc lại toàn bộ dữ liệu mỗi lần chạy, tùy theo cách bạn thiết kế pipeline.
- Thời gian xử lý có thể tăng khi dữ liệu tích lũy nhiều hơn.
- Chi phí có thể tăng theo lượng dữ liệu phải xử lý.

### Có dùng Bookmarks
- Job có thể bỏ qua những file đã được xử lý theo trạng thái bookmark.
- Giảm lượng dữ liệu cần đọc và xử lý trong các lần chạy tiếp theo.
- Có thể giảm thời gian chạy và chi phí nếu pipeline chủ yếu xử lý dữ liệu mới.

**Ví dụ:** Bạn có một pipeline xử lý log mỗi ngày, với `100 MB` dữ liệu mới:
- Nếu mỗi lần chạy đều xử lý lại toàn bộ dữ liệu từ đầu, đến ngày thứ 30, job có thể phải xử lý khoảng **3 GB** dữ liệu.
- Nếu cấu hình Bookmarks phù hợp và job chỉ cần xử lý các file mới, lần chạy ngày thứ 30 có thể chỉ cần đọc khoảng **100 MB** dữ liệu mới.

Điều này giúp giảm đáng kể lượng dữ liệu cần xử lý. Thời gian thực tế vẫn phụ thuộc vào thời gian khởi động job, tài nguyên, cấu trúc file và logic transform.

---

## Bookmarks hoạt động như thế nào?

Bookmarks lưu trạng thái xử lý theo từng Glue Job. Với nguồn dữ liệu S3, trạng thái có thể giúp Glue xác định những file nào cần được xử lý trong lần chạy tiếp theo.

**Quy trình cơ bản như sau:**
1. Bạn cấu hình Glue Job để bật Bookmarks.
2. Job đọc dữ liệu từ nguồn được hỗ trợ và thực hiện các bước transform.
3. Khi job chạy thành công và bookmark được cập nhật, Glue lưu trạng thái xử lý.
4. Ở lần chạy tiếp theo, Glue sử dụng trạng thái đó để xác định dữ liệu cần đọc.

Lưu ý rằng Bookmarks không phải lúc nào cũng ghi nhớ chính xác từng dòng dữ liệu hoặc từng thời điểm xử lý. Cách theo dõi phụ thuộc vào loại nguồn dữ liệu và cơ chế bookmark được hỗ trợ. Ngoài ra, việc bật Bookmarks không thay thế cho thiết kế pipeline có khả năng xử lý lại an toàn khi job thất bại.

---

## Cách bật Bookmarks (3 Chế độ chính)

Trong AWS Glue Job, bạn có thể cấu hình Job bookmark thông qua phần thiết lập job hoặc các tham số chạy phù hợp với 3 chế độ chính:

1. **Disable:** Tắt Bookmarks. Job không sử dụng trạng thái bookmark để theo dõi tiến độ giữa các lần chạy.
2. **Enable:** Bật Bookmarks. Job sử dụng và cập nhật trạng thái bookmark theo cơ chế được hỗ trợ. Trong phần lớn pipeline xử lý dữ liệu tăng dần, `Enable` là lựa chọn phù hợp để bắt đầu.
3. **Pause:** Tạm dừng việc cập nhật bookmark. Bạn có thể sử dụng trạng thái bookmark hiện có để giới hạn dữ liệu được xử lý mà không cập nhật trạng thái đó sau lần chạy. Chế độ `Pause` hữu ích khi muốn kiểm tra hoặc chạy lại một khoảng dữ liệu nhất định, nhưng cần cấu hình các tham số liên quan đúng cách.

---

## 4 Lưu ý quan trọng khi dùng Bookmarks

### Lưu ý 1: Bookmarks được quản lý theo từng Job
Mỗi Glue Job có trạng thái bookmark riêng. Nếu tạo một job mới, job đó không tự động kế thừa bookmark của job cũ.

### Lưu ý 2: Không phải cứ thay đổi schema là phải reset bookmark
Nếu bạn thêm cột hoặc thay đổi cấu trúc dữ liệu, việc reset bookmark không phải lúc nào cũng cần thiết. Bạn nên kiểm tra khả năng tương thích của schema, logic transform và cách job đọc dữ liệu trước khi quyết định reset. Reset bookmark có thể khiến những dữ liệu đã xử lý trước đó được đọc lại, dẫn đến dữ liệu đầu ra bị trùng nếu pipeline không được thiết kế để xử lý trường hợp này.

### Lưu ý 3: Bookmarks chỉ hỗ trợ các nguồn dữ liệu và cách đọc nhất định
Bookmarks hỗ trợ một số nguồn dữ liệu như S3 và JDBC, nhưng phạm vi hỗ trợ và cách hoạt động phụ thuộc vào connector, loại job và phương thức đọc dữ liệu. Bạn nên kiểm tra tài liệu AWS Glue trước khi áp dụng cho nguồn dữ liệu cụ thể.

### Lưu ý 4: Dữ liệu cũ thay đổi không có nghĩa Bookmarks sẽ tự động xử lý lại
Nếu một file đã được xử lý nhưng sau đó bị chỉnh sửa, bạn không nên mặc định rằng Bookmarks sẽ tự phát hiện mọi thay đổi và đọc lại file đó. Nếu cần xử lý dữ liệu cập nhật hoặc dữ liệu đến muộn, bạn cần thiết kế thêm cơ chế phát hiện thay đổi, chạy lại dữ liệu hoặc đối soát.

---

## Khi nào nên dùng Bookmarks?

### Nên dùng khi:
- Dữ liệu tăng dần theo thời gian, chẳng hạn mỗi ngày có thêm file mới.
- Bạn chỉ cần xử lý dữ liệu mới trong mỗi lần chạy.
- Job chạy theo lịch cố định, ví dụ mỗi đêm một lần.
- Muốn hạn chế đọc lại dữ liệu cũ và giảm chi phí xử lý.

### Cần cân nhắc khi:
- Bạn cần xử lý lại toàn bộ dữ liệu trong mỗi lần chạy.
- Dữ liệu cũ thường xuyên bị cập nhật hoặc thay thế.
- Bạn cần xử lý dữ liệu đến muộn hoặc chạy lại một khoảng thời gian trong quá khứ.
- Pipeline yêu cầu cơ chế kiểm soát trùng lặp và khôi phục dữ liệu chặt chẽ.

Trong các trường hợp này, bạn có thể kết hợp Bookmarks với partitioning, kiểm soát trạng thái dữ liệu hoặc cơ chế xử lý lại có chủ đích.

---

## Bài toán so sánh lượng dữ liệu & chi phí (Ví dụ 90 ngày)

Giả sử mỗi ngày có thêm **1 GB dữ liệu** và job sử dụng `2 DPU` (đơn giá giả định `0,44 USD/DPU-giờ`):

| Kịch bản | Ngày 1 | Ngày 30 | Ngày 90 | Tổng dữ liệu xử lý trong 90 ngày |
|----------|--------|---------|---------|----------------------------------|
| **Trường hợp 1: Không dùng Bookmarks** (xử lý lại toàn bộ dữ liệu tích lũy) | 1 GB | ~30 GB | ~90 GB | `1 + 2 + 3 + ... + 90 =` **4.095 GB** |
| **Trường hợp 2: Có dùng Bookmarks** (chỉ xử lý dữ liệu mới mỗi ngày) | 1 GB | 1 GB | 1 GB | `90 × 1 GB =` **90 GB** |

Như vậy, trong ví dụ này, lượng dữ liệu đầu vào cần xử lý giảm từ **4.095 GB xuống 90 GB**, tức **giảm khoảng 97,8%**.

> **Lưu ý:** Đây là mức giảm về lượng dữ liệu trong một kịch bản giả định, không phải cam kết mức giảm chi phí tương ứng. Chi phí thực tế còn phụ thuộc vào thời gian khởi động job, tài nguyên sử dụng, cách transform dữ liệu và các chi phí liên quan. Điều quan trọng là Bookmarks không làm cho Glue miễn phí — nó giúp hạn chế công việc xử lý lặp lại, từ đó có thể giảm chi phí nếu pipeline được thiết kế phù hợp.

---

## Tóm lại

**AWS Glue Bookmarks** là tính năng hữu ích khi bạn xây dựng pipeline ETL xử lý dữ liệu tăng dần. Thay vì đọc lại toàn bộ dữ liệu trong mỗi lần chạy, job có thể sử dụng trạng thái bookmark để tập trung xử lý dữ liệu mới. Điều này giúp giảm lượng dữ liệu phải đọc, tiết kiệm thời gian và có khả năng giảm chi phí.

Nếu bạn đang chạy Glue Job theo lịch hằng ngày, hãy kiểm tra xem pipeline có đang đọc lại dữ liệu cũ không. Nếu có, Bookmarks là một trong những tính năng đáng tìm hiểu đầu tiên.

Nếu bạn muốn tìm hiểu thêm, có thể xem video hướng dẫn tại đây:
- [AWS Glue Job Bookmarks Guide (YouTube)](https://www.youtube.com/watch?v=A855y2NeDEo)

**Tags:** `#AWS` `#Glue` `#GlueBookmarks` `#ETL` `#DataEngineering` `#Serverless` `#CloudComputing` `#DataPipeline` `#awsstudygroup` `#fcaicloud` `#cloudjourney`
