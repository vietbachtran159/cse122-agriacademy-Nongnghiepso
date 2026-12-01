# Bảng kiểm kê màn hình — AgriAcademy (BTL-31)

Tổng cộng **23 màn hình**: 1 trang chủ + 22 trang chức năng. Website không có đăng nhập/mật khẩu; người dùng chuyển vai trò trải nghiệm bằng ô chọn trên thanh điều hướng.

Ký hiệu trạng thái UI: `TL` đang tải · `R` rỗng · `TC` thành công · `L` lỗi · `VH` vô hiệu hoá · `CH` đang chờ · `TC*` bị từ chối · `HT` hoàn thành · `HU` đã huỷ/lưu trữ.

---

## A. Nhóm công khai

| # | Tệp | Màn hình | Vai trò | Chức năng chính | Trạng thái | Module |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `index.html` | Trang chủ | Khách | Hero, số liệu hệ thống, giới thiệu 4 phương thức, xem trước lịch 12 tháng, CTA vào học | — | `landing.js` |
| 2 | `pages/visitor-course-overview.html` | Giới thiệu khóa học | Khách | Lộ trình học, nội dung từng chương, số liệu bài giảng, CTA vào học | — | `visitor.js` |
| 3 | `pages/visitor-crop-library.html` | Thư viện cây trồng | Khách | Tìm kiếm, lọc theo vùng/mùa vụ, danh sách cây, bước chăm sóc | `R` | `visitor.js` |
| 4 | `pages/visitor-season-guide.html` | Hướng dẫn mùa vụ | Khách | Chọn cây, xem chi tiết giai đoạn canh tác theo tháng | `R` | `visitor.js` |
| 5 | `pages/403.html` | Không có quyền | Mọi vai trò | Trang lỗi phân quyền, gợi ý chuyển vai trò trên thanh điều hướng | `L` | (shell) |
| 6 | `pages/404.html` | Không tìm thấy trang | Mọi vai trò | Trang lỗi đường dẫn | `L` | (shell) |

---

## B. Nhóm Sinh viên

| # | Tệp | Màn hình | Chức năng chính | Trạng thái | Module |
| --- | --- | --- | --- | --- | --- |
| 7 | `pages/student-dashboard.html` | Tổng quan sinh viên | Lời chào, thống kê tiến độ, bài học dở dang, giai đoạn sắp tới, nhật ký gần đây, bài tập cần làm | `TL`, `R` | `dashboard.js` |
| 8 | `pages/student-lesson-view.html` | Học bài giảng | Danh sách bài, đọc nội dung, chuyển bài trước/sau, đánh dấu hoàn thành, thanh tiến độ | `TL`, `HT` | `lesson.js` |
| 9 | `pages/student-season-calendar.html` | Lịch mùa vụ tương tác | Chọn lịch, điều hướng tháng, kéo–thả giai đoạn, sửa giai đoạn, thêm/xoá lịch, agenda theo tháng | `TL`, `R`, `TC` | `season-calendar.js` |
| 10 | `pages/student-crop-journal.html` | Nhật ký cây trồng | Thống kê, tìm kiếm, lọc theo cây, danh sách mục, thêm/sửa/xoá | `TL`, `R`, `TC` | `crop-journal.js` |
| 11 | `pages/student-pest-diagnose.html` | Chẩn đoán sâu bệnh | Chọn cây + triệu chứng, chạy chẩn đoán, hiển thị kết quả phù hợp nhất, lịch sử chẩn đoán | `VH`, `R`, `TC` | `pest-diagnose.js` |
| 12 | `pages/student-exercise-do.html` | Bài tập tình huống | Chọn bài, làm từng bước, xem lời giải, lịch sử điểm, nộp bài | `TL`, `VH`, `CH`, `HT` | `exercise.js` |

---

## C. Nhóm Giảng viên

| # | Tệp | Màn hình | Chức năng chính | Trạng thái | Module |
| --- | --- | --- | --- | --- | --- |
| 13 | `pages/teacher-dashboard.html` | Tổng quan lớp | Thống kê lớp, hàng chờ chấm, tiến độ học viên, hoạt động gần đây | `TL`, `R` | `dashboard.js` |
| 14 | `pages/teacher-lesson-manage.html` | Quản lý bài giảng | Tìm kiếm, lọc theo trạng thái, thêm/sửa/xoá, xuất bản/nháp | `TL`, `R`, `HU` | `manage.js` |
| 15 | `pages/teacher-crop-manage.html` | Quản lý cây trồng | Danh sách cây, thêm/sửa/xoá, quản lý các bước chăm sóc | `TL`, `R` | `manage.js` |
| 16 | `pages/teacher-exercise-build.html` | Xây dựng bài tập | Tạo bài nhiều bước, thêm câu hỏi/đáp án/lời giải, gán cây trồng, lưu nháp | `TL`, `R`, `HU` | `manage.js` |
| 17 | `pages/teacher-grading.html` | Chấm bài | Thống kê chấm, lọc theo trạng thái/bài tập, xem bài nộp, cho điểm, nhận xét | `TL`, `R`, `CH`→`HT`, `TC*` | `grading.js` |

---

## D. Nhóm Quản trị viên

| # | Tệp | Màn hình | Chức năng chính | Trạng thái | Module |
| --- | --- | --- | --- | --- | --- |
| 18 | `pages/admin-dashboard.html` | Tổng quan hệ thống | Thống kê người dùng/nội dung, hàng chờ duyệt, hoạt động, thông tin hệ thống | `TL`, `R` | `dashboard.js` |
| 19 | `pages/admin-user-management.html` | Quản lý người dùng | Tìm kiếm, lọc vai trò/trạng thái, thêm/sửa, khóa/mở khóa | `TL`, `R` | `admin.js` |
| 20 | `pages/admin-pest-management.html` | Duyệt thư viện sâu bệnh | Lọc trạng thái/cây, xem chi tiết, chấp nhận/từ chối kèm lý do, thêm mới | `TL`, `R`, `CH`, `HT`, `TC*` | `admin.js` |

---

## E. Nhóm dùng chung (mọi vai trò)

| # | Tệp | Màn hình | Chức năng chính | Trạng thái | Module |
| --- | --- | --- | --- | --- | --- |
| 21 | `pages/profile.html` | Hồ sơ cá nhân | Ảnh đại diện chữ cái, thông tin vai trò, thống kê, cập nhật họ tên/mã/điện thoại | `TC`, `L` | `account.js` |
| 22 | `pages/settings.html` | Cài đặt | Tùy chọn thông báo, đổi vai trò trải nghiệm, khôi phục dữ liệu mẫu | `TC`, `VH` | `account.js` |
| 23 | `pages/notifications.html` | Thông báo | Lọc theo loại, đánh dấu đã đọc, đánh dấu tất cả, điều hướng tới đối tượng liên quan | `R`, `TL` | `account.js` |

---

## Ma trận phân quyền

| Nhóm màn hình | Khách | Sinh viên | Giảng viên | Quản trị viên |
| --- | :-: | :-: | :-: | :-: |
| Công khai (1–4) | ✔ | ✔ | ✔ | ✔ |
| Trang lỗi (5–6) | ✔ | ✔ | ✔ | ✔ |
| Sinh viên (7–12) | — | ✔ | — | ✔ (admin) |
| Giảng viên (13–17) | — | — | ✔ | ✔ (admin) |
| Quản trị (18–20) | — | — | — | ✔ |
| Dùng chung (21–23) | — | ✔ | ✔ | ✔ |

> Vai trò hiện tại chọn ở ô trên thanh điều hướng (hoặc trong Cài đặt) và được lưu ở `localStorage`. Vai trò Khách chỉ xem nhóm công khai, mở trang chức năng sẽ về trang chủ. Quản trị viên truy cập mọi trang chức năng. Mở trực tiếp trang sai quyền → `403.html`; đổi vai trò tại trang không được phép sẽ tự chuyển về trang tổng quan của vai trò mới.

---

## Ánh xạ 4 phương thức truyền đạt kiến thức

| Phương thức | Màn hình chính | Dữ liệu | Điểm nhấn tương tác |
| --- | --- | --- | --- |
| Lịch mùa vụ tương tác | #9 (+ #4 xem trước) | `seasons`, `crops` | Kéo–thả giai đoạn giữa các tháng, lưu tức thì |
| Nhật ký cây trồng | #10 (+ #7 tóm tắt) | `cropJournals` | CRUD theo ngày, thống kê tự cập nhật |
| Chẩn đoán sâu bệnh | #11 | `pests`, `diagnoses` | Chấm điểm khớp triệu chứng, lịch sử chẩn đoán |
| Bài tập có lời giải | #12 (+ #16 soạn, #17 chấm) | `exercises`, `submissions` | Chấm từng bước, lời giải, luồng nộp–chấm |

---

## Trạng thái UI — nơi kiểm chứng

| Trạng thái | Màn hình minh hoạ |
| --- | --- |
| Đang tải | #8, #9, #14, #19 (skeleton khi tải danh sách) |
| Rỗng | #10 (chưa có nhật ký), #3 (lọc không có kết quả), #17 (không có bài chờ) |
| Thành công | Mọi form (toast xanh) |
| Lỗi | #21 (thiếu họ tên), #19 (email trùng), #20 (thiếu lý do từ chối) |
| Vô hiệu hoá | #12 (chưa chọn đáp án), #11 (chưa chọn cây/triệu chứng) |
| Đang chờ | #17 (bài nộp `pending`), #20 (sâu bệnh `pending`) |
| Bị từ chối | #20 (mục bị từ chối kèm lý do), #17 (bài bị trả lại) |
| Hoàn thành | #8 (bài đã học), #17 (bài đã chấm), #20 (mục đã duyệt) |
| Đã huỷ / Lưu trữ | #14 (bài giảng nháp), #16 (bài tập lưu nháp) |
