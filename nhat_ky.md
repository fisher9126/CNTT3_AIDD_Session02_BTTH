# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | 4f7f18c | Hỏi trước (Manual) | src/filters.js | tests 14, pass 7, fail 7 | Giữ | Diff chỉ sửa thân hàm `filterByStatus` ở `src/filters.js`; 3 test phần A và 4 test cũ qua; thử `' Done '` ra `['T3']`, `filterByStatus(tasks)` trả mảng mới 6 phần tử, dữ liệu `done: 'false'`, `1`, `undefined` đều coi là chưa xong. |
| 2 | B | 98412a6 | Hỏi trước (Manual) | src/report.js | tests 14, pass 9, fail 5 | Giữ | Diff chỉ sửa thân hàm `countOverdueByAssignee` ở `src/report.js`; 2 test phần B và các test trước đều qua; thử `00:30` ngày `08/12` ra `{ Nam: 2, Linh: 1, 'Chưa giao': 1 }`, `now` không hợp lệ ném `Thời điểm không hợp lệ`, tên thừa khoảng trắng được trim và `done: 'false'` vẫn tính chưa xong. |
| 3 | C | 0721647 | Hỏi trước (Manual) | src/tasks.js | tests 14, pass 12, fail 2 | Giữ | Diff chỉ sửa thân hàm `renameTask` ở `src/tasks.js`; 3 test phần C và các test trước đều qua; thử `'   '` / `null` / `123` báo `Tiêu đề phải là chuỗi khác rỗng`, >60 ký tự báo `Tiêu đề tối đa 60 ký tự`, `'T9'` báo `Không có việc T9`, danh sách gốc giữ nguyên. |
| - | D | 099596a | Không dùng agent | src/tabs.js | tests 14, pass 14, fail 0 | Giữ | Tự viết hàm `renderTabs` ở `src/tabs.js`; toàn bộ 14 test qua; thử `'ACTIVE'` ra `Tất cả (6) · [Đang làm (5)] · Đã xong (1)`, giá trị lạ chọn `Tất cả`. |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1
Chỉ sửa `src/filters.js`, viết hàm `filterByStatus(tasks, status)` để lọc việc theo trạng thái: `'all'` lấy mọi việc, `'active'` lấy việc chưa xong (`done !== true`), `'done'` lấy việc đã xong (`done === true`). Chuẩn hóa `status` bằng cách bỏ khoảng trắng hai đầu và không phân biệt hoa thường (`' Done '` như `'done'`); nếu `status` không phải chuỗi hoặc không thuộc 3 giá trị trên thì trả mọi việc, không báo lỗi. Luôn trả mảng mới, giữ nguyên thứ tự và không làm thay đổi mảng/đối tượng đầu vào.

### Lượt 2
Chỉ sửa `src/report.js`, viết hàm `countOverdueByAssignee(tasks, now)` đếm số việc quá hạn theo người phụ trách tại thời điểm `now`. Chỉ đưa vào kết quả những người có ít nhất 1 việc quá hạn (không ai thì `{}`). Việc quá hạn là việc có `done !== true` và `due` (dạng `YYYY-MM-DD`) nhỏ hơn ngày của `now` theo giờ máy; `due` trống (`null`, rỗng, thiếu trường) hoặc đúng hôm nay thì bỏ qua. Tên `assignee` bỏ khoảng trắng hai đầu, nếu trống hoặc không có thì ghi `'Chưa giao'`. Nếu `now` không phải `Date` hợp lệ thì ném `Error('Thời điểm không hợp lệ')`. Không làm thay đổi mảng hay phần tử đầu vào.

### Lượt 3
Chỉ sửa `src/tasks.js`, viết hàm `renameTask(list, id, newTitle)` trả về danh sách mới với việc có mã `id` mang `title` đã bỏ khoảng trắng hai đầu, giữ nguyên danh sách và phần tử gốc. Kiểm tra dữ liệu nhập theo thứ tự: nếu `newTitle` không phải chuỗi hoặc rỗng sau khi trim thì ném `Error('Tiêu đề phải là chuỗi khác rỗng')`; nếu dài hơn 60 ký tự sau khi trim thì ném `Error('Tiêu đề tối đa 60 ký tự')`; nếu không tìm thấy `id` trong `list` thì ném `Error('Không có việc ' + id)`.
