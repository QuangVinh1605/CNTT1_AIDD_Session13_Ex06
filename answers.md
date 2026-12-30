# Bài làm Session 13 – Ex06: Gom đoạn đọc dữ liệu bị chép ba lần

## 1. Bảng tổng hợp quy trình và kiểm chứng giữ nguyên hành vi

| Bước thực hiện | Lệnh / Công việc | Kết quả đạt được | Bằng chứng |
|---|---|---|---|
| **1. Trước khi refactor (Baseline)** | `npm test` và `node scripts/capture-responses.js before.txt` | `27 pass, 0 fail`; ghi 15 phản hồi chuẩn của API vào `before.txt`. | `before.txt`, `evidence/01-before-test-and-capture.txt` |
| **2. Tách hàm dùng chung** | Gom 3 đoạn đọc & parse JSON body ở `POST /api/bookings`, `PATCH\|POST /api/bookings/:id/cancel`, `PATCH /api/bookings/:id/reschedule` thành `readJsonBody(request, {allowEmpty = false} = {})` trong `server/index.js`. | Chỉ sửa duy nhất `server/index.js` (`+16/-18` dòng), giữ nguyên phân biệt `allowEmpty: false` (đường đặt) và `allowEmpty: true` (đường hủy, đổi giờ); không sửa tệp test hay thêm tính năng khác. | `evidence/03-refactor-diff.txt` |
| **3. Sau khi refactor & So sánh** | `npm test`, `node scripts/capture-responses.js after.txt`, `git diff --no-index before.txt after.txt`, `npm run build` | `27 pass, 0 fail`; `git diff --no-index before.txt after.txt` trống hoàn toàn (exit code `0`), chứng minh 15/15 phản hồi giống hệt trước khi refactor; `vite build` thành công. | `after.txt`, `evidence/02-after-test-and-diff.txt` |
| **4. Commit riêng** | `git add server/index.js && git commit -m "refactor: extract shared readJsonBody helper"` | Tạo commit riêng biệt cho thay đổi refactor trên nhánh `master`. | `evidence/03-refactor-diff.txt` |

## 2. Đối chiếu xử lý đầu vào rỗng / `null` / JSON lỗi ở 3 đường

| Đường API | Cách gọi `readJsonBody` | Body rỗng `""` | Body `"null"` | Body JSON lỗi `{bad` |
|---|---|---|---|---|
| `POST /api/bookings` | `readJsonBody(request)` (`allowEmpty = false`) | `400 {"error":"Dữ liệu không hợp lệ"}` | `400 {"error":"Thông tin chưa hợp lệ"}` | `400 {"error":"Dữ liệu không hợp lệ"}` |
| `PATCH\|POST /api/bookings/:id/cancel` | `readJsonBody(request, {allowEmpty: true})` | `200` (coi như `{scope: 'single'}`) | `200` (coi như `{scope: 'single'}`) | `400 {"error":"Dữ liệu không hợp lệ"}` |
| `PATCH /api/bookings/:id/reschedule` | `readJsonBody(request, {allowEmpty: true})` | `400 {"error":"Giờ kết thúc phải sau giờ bắt đầu"}` | `400 {"error":"Giờ kết thúc phải sau giờ bắt đầu"}` | `400 {"error":"Dữ liệu không hợp lệ"}` |
