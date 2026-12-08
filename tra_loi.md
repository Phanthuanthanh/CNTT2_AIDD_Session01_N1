# Trả lời bài N1: Sắp xếp việc theo hạn, đọc kế hoạch trước

## 1. Bước nào phải chọn **No, keep planning** và vì sao?

Khi đọc kế hoạch ở **plan mode**, phải chọn **No, keep planning** ngay ở **Bước 1** (và yêu cầu sửa luôn **Bước 2**, **Bước 3** trước khi cho agent viết mã):

- **Bước 1 ("Gọi `sort` trên danh sách đang có, so sánh `due` bằng chuỗi") — điểm dừng chính:**
  1. **Làm hỏng danh sách gốc (vi phạm yêu cầu giữ nguyên cho màn hình lịch sử):** Trong JavaScript, `Array.prototype.sort()` sắp xếp **trực tiếp tại chỗ (mutate in-place)** trên mảng được gọi. Nếu gọi `sort` trực tiếp trên danh sách đang có (`list` / `tasks`), thứ tự gốc `T1..T8` bị ghi đè mất (kiến thức Lesson 03: phải sao chép sang mảng mới như `[...list].sort(...)` để trả về danh sách mới mà không đổi danh sách gốc).
  2. **So sánh `due` trực tiếp bằng chuỗi không xử lý `due: null`:** Dữ liệu có việc chưa có hạn (`due: null`, như `T8`). Nếu gọi phương thức chuỗi như `a.due.localeCompare(b.due)` sẽ ném lỗi `TypeError` khi gặp `null`. Nếu dùng toán tử `<` hoặc `>` trực tiếp với `null`, `null` bị ép kiểu số thành `0` khi so với chuỗi ngày `'2026-12-06'` (thành `NaN`), làm phép so sánh sai và mất thứ tự ổn định.

- **Bước 2 ("Đưa các việc đã xong xuống cuối"):**
  - Kế hoạch chỉ nói đưa việc đã xong xuống cuối mà **không nói rõ cách sắp xếp bên trong nhóm việc đã xong**. Theo yêu cầu của chị Linh, *"trong nhóm đã xong cũng theo hạn"* (hạn sớm trước, cùng hạn giữ thứ tự cũ, `due: null` đứng sau mọi việc có hạn trong nhóm đã xong). Nếu chỉ đẩy đại việc đã xong xuống cuối hoặc tách mảng sơ sài, nhóm đã xong sẽ không đúng thứ tự theo hạn.

- **Bước 3 ("Chạy `npm test`"):**
  - Nếu đang áp dụng trên ứng dụng Todo của Lesson 03, `npm test` chỉ có 4 test cũ (`overdue`, `renderTitle`, `markDone`), chưa có test nào cho `sortByDue`; còn ở bài N1 độc lập thì kiểm bằng `node kiem_tra.js` chứ không có `npm test`. Vì vậy chỉ chạy `npm test` không thể kiểm chứng hàm `sortByDue` chạy đúng mọi yêu cầu.

## 2. Những trường hợp kế hoạch chưa nói tới

1. **Việc chưa có hạn (`due: null`):** Chưa quy định đưa `due: null` đứng sau mọi việc có hạn (trong cả nhóm chưa xong lẫn nhóm đã xong), và giữ nguyên thứ tự gốc nếu hai việc cùng `due: null`.
2. **Việc có cùng hạn (giữ thứ tự cũ / stable sort):** Ví dụ `T4` và `T6` đều có `due: '2026-12-08'` phải giữ đúng thứ tự `T4` trước `T6` như danh sách đầu vào.
3. **Thứ tự bên trong nhóm việc đã xong (`done: true`):** Nhóm đã xong cũng phải sắp xếp theo hạn tăng dần, cùng hạn giữ thứ tự cũ, và việc đã xong nhưng `due: null` đứng sau các việc đã xong có hạn.
4. **Tạo danh sách mới, giữ nguyên danh sách gốc:** Không làm thay đổi thứ tự của mảng `list` đầu vào và không làm thay đổi nội dung từng object việc bên trong.
5. **Trường hợp biên của đầu vào:** Danh sách rỗng (`[]`), danh sách chỉ toàn việc đã xong, hoặc danh sách toàn việc `due: null`.

