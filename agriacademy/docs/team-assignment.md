# Phân công nhóm — AgriAcademy (BTL-31)

> **Lưu ý:** Điền họ tên và MSSV thật của các thành viên vào bảng dưới trước khi nộp. Phần phân công công việc có thể giữ nguyên hoặc điều chỉnh cho khớp thực tế.

## 1. Thành viên

| Thành viên | Họ tên | MSSV | Vai trò nhóm |
| --- | --- | --- | --- |
| TV1 | `………………………` | `……………` | Nhóm trưởng · Frontend & điều phối |
| TV2 | `………………………` | `……………` | Frontend · Lịch mùa vụ & bài giảng |
| TV3 | `………………………` | `……………` | Frontend · Nhật ký & chẩn đoán sâu bệnh |
| TV4 | `………………………` | `……………` | Dữ liệu, kiểm thử & tài liệu |

---

## 2. Phân công theo hạng mục

| STT | Hạng mục | Người phụ trách | Sản phẩm bàn giao |
| --- | --- | --- | --- |
| 1 | Kiến trúc chung, design system, app shell, phân quyền | TV1 | `css/style.css`, `css/responsive.css`, `js/main.js`, `index.html` |
| 2 | Mock API, mô hình dữ liệu, seed | TV4 (hỗ trợ TV1) | `db.json`, `js/api.js`, `js/data/seed.js` |
| 3 | Bộ chọn vai trò trải nghiệm (không dùng đăng nhập), trang lỗi | TV1 | `js/main.js` (role switcher), `pages/settings.html` (thẻ vai trò), `pages/403.html`, `pages/404.html` |
| 4 | Nhóm trang khách | TV4 | 3 trang `visitor-*.html`, `js/modules/landing.js`, `js/modules/visitor.js` |
| 5 | Bài giảng + Tổng quan sinh viên | TV2 | `student-dashboard.html`, `student-lesson-view.html`, `js/modules/dashboard.js`, `js/modules/lesson.js` |
| 6 | **Lịch mùa vụ tương tác** | TV2 | `student-season-calendar.html`, `css/calendar.css`, `js/modules/season-calendar.js` |
| 7 | **Nhật ký cây trồng** | TV3 | `student-crop-journal.html`, `js/modules/crop-journal.js` |
| 8 | **Chẩn đoán sâu bệnh** | TV3 | `student-pest-diagnose.html`, `js/modules/pest-diagnose.js` |
| 9 | **Bài tập có lời giải** | TV4 + TV2 | `student-exercise-do.html`, `js/modules/exercise.js` |
| 10 | Khu vực giảng viên (tổng quan, quản lý bài giảng/cây trồng/bài tập) | TV2 | 5 trang `teacher-*.html`, `js/modules/manage.js` |
| 11 | Chấm bài | TV3 | `teacher-grading.html`, `js/modules/grading.js` |
| 12 | Khu vực quản trị | TV1 | 3 trang `admin-*.html`, `js/modules/admin.js` |
| 13 | Hồ sơ, cài đặt, thông báo | TV4 | `profile.html`, `settings.html`, `notifications.html`, `js/modules/account.js` |
| 14 | Kiểm thử luồng, sửa lỗi, báo cáo | Cả nhóm (TV4 tổng hợp) | Checklist kiểm thử, `docs/ai-usage-report.md` |
| 15 | Tài liệu, thuyết trình, bàn giao | TV1 + TV4 | `README.md`, `docs/project-proposal.md`, `docs/screen-list.md`, slide demo |

---

## 3. Tiến độ theo mốc

### Mốc 1 — hạn 06/12/2026
- [ ] Chốt đề tài, đề cương (`docs/project-proposal.md`).
- [ ] Bảng kiểm kê 23 màn hình (`docs/screen-list.md`).
- [ ] Phân công nhóm (`docs/team-assignment.md`).
- [ ] Dựng nền: design system, `db.json` + seed, `api.js`, `main.js`, app shell.
- [ ] Khung 3 trang khách + trang chủ.

**Người chịu trách nhiệm chính:** TV1 (điều phối), TV4 (dữ liệu & tài liệu).

### Mốc 2 — hạn 20/12/2026
- [ ] Hoàn thiện **4 phương thức truyền đạt kiến thức** (TV2, TV3, TV4).
- [ ] Hoàn thiện toàn bộ trang sinh viên, giảng viên, quản trị.
- [ ] Gắn phân quyền, trang 403/404.
- [ ] Hồ sơ, cài đặt, thông báo.

**Người chịu trách nhiệm chính:** TV2, TV3, TV1.

### Mốc 3 — hạn 03/01/2027
- [ ] Kiểm thử toàn bộ luồng 4 vai trò, console sạch.
- [ ] Sửa lỗi, hoàn thiện responsive.
- [ ] `docs/ai-usage-report.md` + `README.md` + `design/figma-link.txt`.
- [ ] Chuẩn bị slide và kịch bản demo 10 phút.

**Người chịu trách nhiệm chính:** Cả nhóm, TV4 tổng hợp.

---

## 4. Quy ước làm việc

- **Nhánh Git:** mỗi người một nhánh `feat/<tên-ngắn>`, gộp vào `main` qua pull request nhỏ.
- **Đặt tên tệp:** trang `kebab-case.html`, module JS trùng tên nghiệp vụ.
- **ID phần tử:** tiền tố theo trang (`#cal-`, `#journal-`, `#diag-`, `#grading-`, `#user-`…).
- **Dữ liệu:** chỉ sửa qua `AgriAPI`, không sửa `localStorage` trực tiếp.
- **Kiểm tra trước khi gộp:** `node --check` mọi tệp JS, mở thử trang liên quan, không lỗi console.
- **Họp nhóm:** mỗi tuần một buổi, ghi biên bản ngắn.

---

## 5. Quy trình bàn giao

1. Chạy `README.md` mục "Cách chạy" để đảm bảo mở được.
2. Kiểm tra checklist kiểm thử ở mục 7 của `README.md`.
3. Đóng gói toàn bộ thư mục `agriacademy/` (không kèm `node_modules`).
4. Ghi rõ trong bài nộp: cách chuyển vai trò trải nghiệm (không cần tài khoản), đường dẫn Figma (`design/figma-link.txt`), phần trăm đóng góp từng thành viên.
