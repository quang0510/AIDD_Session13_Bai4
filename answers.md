# Câu trả lời bài tập 04 — Tám phát hiện, không phải cái nào cũng đúng

## 1. Bảng phân loại 8 phát hiện
Xem đầy đủ trong [docs/reviews/review-report.md](docs/reviews/review-report.md).

Tóm tắt kết quả phân loại:
- **Đã xác nhận (2):** #1 (`POST /api/bookings` không giới hạn kích thước dữ liệu gửi lên), #6 (đặt được lịch cho ngày đã qua).
- **Sai (3):** #2 (`weeks = 100` đã bị chặn trả `400`), #3 (`GET /api/bookings?owner=...` dùng prepared statement `?`, không bị SQL injection), #8 (`roomId` không tồn tại đã bị chặn trả `400` và có test sẵn).
- **Đúng nhưng đã biết (1):** #5 (nút đổi giờ trên màn `Lịch của tôi` đã ghi ở `docs/reschedule-plan.md` Task 4 là "Chưa làm, để đợt sau").
- **Tùy bối cảnh (2):** #4 (hủy lịch của người khác — `AGENTS.md` quy định ứng dụng không có đăng nhập), #7 (hủy lịch đã hủy vẫn trả `200` với `cancelledIds: []` — thiết kế idempotent, mức ảnh hưởng thấp).

## 2. Lỗi đã xác nhận đáng sửa nhất và lý do chọn
- **Lỗi chọn sửa:** **Phát hiện #1** — `POST /api/bookings` không giới hạn kích thước request body, gửi nội dung 2 MB vẫn trả `201` và lưu thẳng vào SQLite.
- **Lý do chọn #1 thay vì #6:**
  1. Phát hiện #1 có mức độ nghiêm trọng **Cao** (nguy cơ tràn bộ nhớ / làm phình CSDL từ một request duy nhất), trong khi #6 ở mức **Trung bình**.
  2. Sửa #1 gọn trong endpoint `POST /api/bookings` và không làm vỡ bộ test sẵn có. Ngược lại, nếu chặn đặt ngày quá khứ (#6) ngay trong `POST /api/bookings`, 3 test hiện có trong `tests/booking.api.test.js` (tạo lịch ngày quá khứ bằng `POST /api/bookings` để kiểm tra API hủy/đổi giờ lịch đã qua) sẽ bị fail.

## 3. Sửa lỗi và kiểm thử
- **Thay đổi trong `server/index.js`:** Thêm hằng số `MAX_BOOKING_BODY_BYTES = 16 * 1024` (16 KB) và kiểm tra cả header `content-length` lẫn tổng số byte đọc theo từng chunk trên `POST /api/bookings`. Nếu vượt giới hạn, trả HTTP `413` với `{"error":"Dữ liệu gửi lên quá lớn"}` và không lưu vào CSDL.
- **Test bổ sung trong `tests/safety.api.test.js`:** Thêm test `rejects an oversized booking payload with 413 without saving it` gửi payload 2 MB tới `POST /api/bookings`, kiểm tra mã `413`, server vẫn sống (`/api/health` trả `200`) và không có bản ghi nào được lưu.
- **Kết quả kiểm thử:** `npm test` chạy 28/28 test đạt (`evidence/02-npm-test-after-fix.txt`), kiểm tra lại trực tiếp bằng request 2 MB trả `HTTP 413` và `Saved title length in DB: 0 bytes` (`evidence/04-verify-after-fix.txt`). Các phát hiện khác (#2–#8) được giữ nguyên đúng phạm vi.

## 4. Kiểm tra `git diff --stat`
Kết quả chạy `git diff --stat` (`evidence/03-git-diff-stat.txt`):

```text
 server/index.js          | 36 ++++++++++++++++++++++++++++++++++--
 tests/safety.api.test.js | 15 +++++++++++++++
 2 files changed, 49 insertions(+), 2 deletions(-)
```

- **Nhận xét:** Ban đầu sau khi chạy `npm install`, `package-lock.json` bị đổi ngoài phạm vi (3 dòng); đã phát hiện khi đọc `git diff --stat` và khôi phục bằng `git checkout -- package-lock.json`. Sau khi khôi phục, chỉ có đúng 2 tệp mã/test thuộc phạm vi sửa lỗi #1 thay đổi (`server/index.js` và `tests/safety.api.test.js`), không có tệp nào đổi ngoài phạm vi.
