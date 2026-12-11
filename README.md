# Báo Cáo Thực Tập AWS First Cloud AI Journey (FCAJ)

[![Deploy Hugo site to Pages](https://github.com/nguyendinhtanloc-Org/ndtloc_fcaj/actions/workflows/hugo.yml/badge.svg)](https://github.com/nguyendinhtanloc-Org/ndtloc_fcaj/actions/workflows/hugo.yml)

Website báo cáo tổng kết kỳ thực tập 3 tháng (**01/10/2026 – 23/12/2026**) tại chương trình **AWS First Cloud AI Journey (FCAJ / FCJ Workforce)**, được xây dựng song ngữ (**Tiếng Việt & Tiếng Anh**) bằng **Hugo** (`hugo-theme-learn`).

- **Xem trực tuyến (GitHub Pages):** [https://nguyendinhtanloc-org.github.io/ndtloc_fcaj/](https://nguyendinhtanloc-org.github.io/ndtloc_fcaj/)

---

## Thông Tin Sinh Viên

| Thông tin | Chi tiết |
|-----------|----------|
| **Họ và tên** | Nguyễn Đình Tấn Lộc |
| **MSSV** | 23133041 |
| **Email** | 23133041@student.hcmute.edu.vn |
| **Trường** | Đại học Sư phạm Kỹ thuật TP.HCM (HCMUTE) – Khoa Công Nghệ Thông Tin |
| **Chuyên ngành** | Data Engineering |
| **Vị trí thực tập** | Data Engineering Intern – AWS First Cloud AI Journey (FCAJ) |
| **Thời gian** | 01/10/2026 – 23/12/2026 (12 tuần) |
| **AWS Region** | `ap-southeast-1` (Singapore) |

---

## Cấu Trúc Báo Cáo (7 Phần)

| Phần | Thư mục | Mô tả nội dung | Trạng thái |
|------|---------|----------------|------------|
| **1. Worklog** | `content/1-Worklog/` | Nhật ký công việc 12 tuần (bao gồm 10 buổi học & thảo luận tại văn phòng AWS và hơn 60 bài lab thực hành theo lộ trình FCJ) | ✅ Hoàn thiện |
| **2. Proposal** | `content/2-Proposal/` | Đề xuất kỹ thuật dự án **GHN Logistics Analytics Platform** (Webhook-first + SQS FIFO + DynamoDB + Serverless Apache Iceberg / Athena v3) | ✅ Hoàn thiện |
| **3. Blogs Posted** | `content/3-BlogsPosted/` | Chuỗi 3 bài blog chuyên đề Data Engineering (AWS Glue & Lambda) trên cộng đồng AWS Study Group | ✅ 3/3 |
| **4. Events Participated** | `content/4-EventParticipated/` | Sự kiện *AWS Cloud and AI Day Hanoi – Watch Party HCMC (24/09/2026)* | ✅ 1 sự kiện |
| **5. Workshop** | `content/5-Workshop/` | Hướng dẫn thực hành 11 chương: **GHN Logistics Analytics Platform – Data Lakehouse & Apache Iceberg (Member 3)** — [GitHub Workshop](https://github.com/nguyendinhtanloc-Org/aws-workshop/) | ✅ Hoàn thiện |
| **6. Self-evaluation** | `content/6-Self-evaluation/` | Tự đánh giá năng lực, điểm mạnh, điểm cần cải thiện và kế hoạch phát triển sau kỳ thực tập | ✅ Hoàn thiện |
| **7. Feedback** | `content/7-Feedback/` | Phản hồi về chương trình FCAJ và chia sẻ kinh nghiệm học AWS cho các khóa tiếp theo | ✅ Hoàn thiện |

---

## Chuỗi 3 Bài Blog Đã Đăng Trên Cộng Đồng AWS

1. **AWS Glue – ETL dành cho người mới bắt đầu** — [Xem bài đăng Facebook](https://www.facebook.com/share/p/1CkAXpZ1RC/)
2. **AWS Glue vs AWS Lambda – Chọn cái nào cho công việc ETL của bạn?** — [Xem bài đăng Facebook](https://www.facebook.com/share/p/1MEdvLQcVQ/)
3. **AWS Glue Bookmarks – Cách xử lý data tăng dần mà không tốn thêm chi phí** — [Xem bài đăng Facebook](https://www.facebook.com/share/p/1K4y4j7XvK/)

---

## Hướng Dẫn Cài Đặt & Chạy Local (`hugo server -D`)

Dự án báo cáo này sử dụng **Hugo** (static site generator). Bất kỳ ai cũng có thể tải về và chạy xem toàn bộ báo cáo song ngữ trên máy cá nhân theo 3 bước sau (chi tiết công cụ xem thêm trong [requirements.txt](./requirements.txt)):

### Bước 1: Cài đặt Hugo Extended (khuyến nghị `>= 0.128.0`)

* **macOS (Homebrew):**
  ```bash
  brew install hugo
  ```
* **Windows (Winget hoặc Chocolatey):**
  ```powershell
  winget install Hugo.Hugo.Extended
  # hoặc: choco install hugo-extended -y
  ```
* **Ubuntu / Debian Linux:**
  ```bash
  sudo snap install hugo
  ```

Kiểm tra cài đặt thành công:
```bash
hugo version
```

### Bước 2: Clone repository về máy

```bash
git clone https://github.com/nguyendinhtanloc-Org/ndtloc_fcaj.git
cd ndtloc_fcaj
```

### Bước 3: Khởi chạy server local với `hugo server -D`

```bash
hugo server -D
```

* Mở trình duyệt và truy cập: **`http://localhost:1313/`** (hoặc `http://localhost:1313/ndtloc_fcaj/` tùy cấu hình).
* Cờ `-D` (`--buildDrafts`) giúp hiển thị đầy đủ cả các trang nháp (nếu có) và tự động reload trình duyệt ngay khi bạn chỉnh sửa file Markdown.
* Nếu muốn build bản static hoàn chỉnh vào thư mục `public/`:
  ```bash
  hugo --minify
  ```

---

## Triển Khai Tự Động (GitHub Pages)

Repository đã được tích hợp sẵn GitHub Actions workflow tại `.github/workflows/hugo.yml`. Mỗi khi có commit mới được đẩy lên nhánh `main`, GitHub Actions sẽ tự động build và deploy phiên bản mới nhất lên GitHub Pages.

> **Lưu ý khi bật lần đầu trên GitHub:** Vào **Repository Settings → Pages → Build and deployment → Source** và chọn **GitHub Actions**.
