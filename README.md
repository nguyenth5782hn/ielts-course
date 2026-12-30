# IELTS Writing & Speaking (4.5 → 6.5) — 2D Lecture Web

Bộ web bài giảng tương tác 2 chiều xây dựng bằng **Reveal.js + HTML/CSS thuần**, bám sát thẩm mỹ học thuật tối giản giống `courses.iaidev.com/math-4-AI` (nền trắng `#FFFFFF`, Deep Navy `#2F3E7A`, Terracotta `#B15A2B`, callout Warm Cream `#F7EFE6`, điều hướng mũi tên 2D và thanh tiến độ).

## Cấu trúc thư mục

```text
ielts-course-web/
├── index.html                            # Trang chủ khóa học & Lộ trình 5 tháng
├── lesson-01-foundation-task1-task2.html # Bài giảng hoàn chỉnh Lesson 01 (20 slide + Speaker Notes + Timer 15p)
├── handouts/
│   └── lesson-01-handout.html            # Phiếu bài tập đồng bộ (in/lưu PDF cho iPad CollaNote)
├── template-lecture.html                 # Khung mẫu sẵn CSS/JS để nhân bản nhanh cho Lesson 02, 03...
├── assets/
│   └── lecture-style.css         # Bộ stylesheet dùng chung toàn khóa
└── README.md
```

## Cách mở xem ngay trên máy tính

1. **Xem nhanh:** Mở trực tiếp `index.html` hoặc `lesson-01-foundation-task1-task2.html` bằng Chrome/Edge/Safari.
2. **Dùng đầy đủ chế độ Ghi chú Giảng viên (phím `S`):**
   Trình duyệt chặn cửa sổ Speaker View khi mở bằng `file://`, nên hãy chạy 1 dòng lệnh server tĩnh trong thư mục dự án:
   ```powershell
   python -m http.server 8000
   ```
   Sau đó mở `http://localhost:8000/lesson-01-foundation-task1-task2.html` và bấm **`S`** để mở cửa sổ nhắc bài riêng cho bạn (chứa sẵn câu hỏi xoáy, đồng hồ và slide tiếp theo — học sinh không thấy).

## Phím tắt lúc dạy

| Phím | Tác dụng |
|---|---|
| `←` `→` | Chuyển giữa các **Chặng lớn** (Strand) |
| `↑` `↓` | Đi xuống từng slide con trong cùng Chặng |
| `Space` | Đi tuần tự từng bước + bật từng `.fragment` ẩn |
| `O` hoặc `Esc` | Xem toàn cảnh 2D (Overview) toàn bộ bài giảng |
| `S` | Mở cửa sổ **Speaker Notes** (câu hỏi dẫn dắt cho giáo viên) |

## Cách xuất sang iPad CollaNote để viết bằng bút

1. Mở slide bài giảng trên Chrome/Edge, bấm nút **Xuất PDF iPad** ở góc trên bên phải (hoặc thêm `?print-pdf` vào cuối URL).
2. Nhấn `Ctrl + P` → chọn đích **Save as PDF**, bật **Background graphics** (Đồ họa nền), căn lề **None**, khổ **Landscape**.
3. Đẩy file PDF sang iPad và mở trong **CollaNote** → vừa giữ nguyên bố cục sạch đẹp, vừa viết/vẽ trực tiếp bằng Apple Pencil.

## Đưa lên mạng miễn phí giống `courses.iaidev.com` (GitHub Pages — 2 phút)

1. Tạo 1 repository mới trên GitHub (ví dụ `ielts-course`) và push toàn bộ thư mục này lên nhánh `main`.
2. Vào **Settings → Pages → Build and deployment**: chọn **Deploy from a branch**, nhánh `main`, thư mục `/ (root)` → bấm **Save**.
3. Sau ~1 phút, web chạy trực tuyến tại `https://<username>.github.io/ielts-course/` — gửi thẳng link cho học sinh xem trước ở nhà!

## Cách tạo nhanh bài giảng mới (Week 2, Week 3...)

1. Copy file `template-lecture.html` → đổi tên thành `week-02-writing-task-1.html` (hoặc `week-01-speaking.html`).
2. Chỉ cần sửa nội dung trong các thẻ `<section>` và `<aside class="notes">` — toàn bộ màu sắc, lưới `.grid2/.grid3`, sơ đồ `.pipeline`, hộp `.box/.check` đều tự đồng bộ qua `assets/lecture-style.css`.
3. Cập nhật link trong `index.html`.
