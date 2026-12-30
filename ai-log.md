# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | "Đọc `docs/agent-review.md`, `AGENTS.md`, `docs/reschedule-plan.md` và mã nguồn `server/index.js`, soạn script gửi yêu cầu HTTP thử từng phát hiện trong 8 phát hiện để tôi tự chạy và đọc kết quả." | Agent soạn script Node (`verify_findings.mjs`) dựng server tạm với SQLite riêng và gửi đủ các request thử cho phát hiện #1, #2, #3, #4, #6, #7, #8, đồng thời đối chiếu mã nguồn/tài liệu cho #5. | Chạy trực tiếp script trên máy, đọc từng mã HTTP và body trả về, lưu toàn bộ kết quả vào `evidence/01-verify-findings-before-fix.txt`. Xác nhận 2 lỗi thật (#1, #6), 3 phát hiện sai (#2, #3, #8), 1 đã biết (#5), 2 tùy bối cảnh (#4, #7). |
| 2 | "Chỉ sửa duy nhất phát hiện #1 (`POST /api/bookings` không giới hạn kích thước dữ liệu gửi lên) bằng cách giới hạn kích thước body tối đa 16 KB và trả 413 khi vượt ngưỡng, kèm test tự động trong `tests/safety.api.test.js`. Giữ nguyên toàn bộ các phát hiện và tệp khác." | Agent sửa `server/index.js` (thêm `MAX_BOOKING_BODY_BYTES = 16 * 1024`, kiểm tra `content-length` và tổng byte theo chunk, trả `413`) và thêm 1 test case trong `tests/safety.api.test.js`. | Chạy `npm test` (28/28 test pass, lưu tại `evidence/02-npm-test-after-fix.txt`), chạy lại request 2 MB (trả `HTTP 413`, 0 byte lưu vào DB, lưu tại `evidence/04-verify-after-fix.txt`) và đọc `git diff --stat` (`evidence/03-git-diff-stat.txt`). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch gì:** Trong lần chạy `git diff --stat` đầu tiên sau khi cài gói và sửa lỗi, thấy tệp `package-lock.json` có thay đổi (+3 dòng) nằm ngoài phạm vi sửa lỗi #1 (do `npm install` tự cập nhật lockfile). Ngoài ra, ở danh sách ban đầu `docs/agent-review.md` do agent trước tạo, có tới 3/8 phát hiện là **sai** (#2, #3, #8) dù đều được gắn mức **Cao** (ví dụ báo SQL injection dù mã đã dùng prepared statement `?`, báo không chặn `weeks = 100` và `roomId` không tồn tại dù mã đã kiểm tra và trả `400`).
- **Phát hiện bằng cách nào:** Tự đọc mã nguồn `server/index.js`, chạy request kiểm chứng từng phát hiện (`evidence/01-verify-findings-before-fix.txt`) và chạy `git diff --stat`.
- **Đã xử lý và kiểm lại ra sao:** Phân loại lại chính xác cả 8 phát hiện trong `docs/reviews/review-report.md` (không gõ "sửa hết đi"), khôi phục `package-lock.json` bằng `git checkout -- package-lock.json`, kiểm lại `git diff --stat` xác nhận chỉ còn đúng 2 tệp trong phạm vi (`server/index.js` và `tests/safety.api.test.js`) và chạy lại `npm test` (28/28 pass).
