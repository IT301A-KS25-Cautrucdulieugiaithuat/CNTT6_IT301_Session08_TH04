# Phân tích và thiết kế: lịch sử xem Galaxy Play

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lịch sử | Menu chính: "1" (str)<br>Menu phụ: "1" hoặc "2" (str) | Chọn 1: <mới nhất> -> ... -> None và <size> mục<br>Chọn 2: <cũ nhất> -> ... -> None và <size> mục | Menu phụ khác "1", "2": Lựa chọn không hợp lệ.<br>Danh sách rỗng: in None và 0 mục |
| 2. Xem một phim | Menu chính: "2" (str)<br>Tên phim: text (str, 1–40 ký tự sau strip()) | Chưa đầy 6 mục: Đã ghi <tên> vào lịch sử.<br>Đã đủ 6 mục: Đã ghi <tên> vào lịch sử. kèm Đã bỏ mục cũ nhất: <tên_cũ>. | Tên rỗng, toàn khoảng trắng hoặc > 40 ký tự: Lỗi: Tên phim phải có từ 1 đến 40 ký tự |
| 3. Xóa mục vừa xem | Menu chính: "3" (str) | Đã xóa <tên> khỏi lịch sử. | Lịch sử đang rỗng (size == 0): Lỗi: Lịch sử xem đang trống |
| 4. Nhập mục cũ | Menu chính: "4" (str)<br>Tên phim cũ: text (str, 1–40 ký tự sau strip()) | Đã nhập <tên> vào đầu lịch sử. | Tên không hợp lệ: Lỗi: Tên phim phải có từ 1 đến 40 ký tự<br>Đã đủ 6 mục: Lỗi: Lịch sử đã đủ 6 mục, không nhập thêm mục cũ |
| 5. Thoát | Menu chính: "5" (str) | Hẹn gặp lại trên Galaxy Play! (kết thúc vòng lặp) | Menu chính nhập ngoài 1..5: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |

## 2. Luồng chương trình

1. Khởi tạo history = make_history() gồm 4 phim mẫu theo thứ tự từ cũ nhất (head) đến mới nhất (tail), size = 4.
2. Lặp vô hạn (while True):
   - Hiển thị menu chính (show_menu()).
   - Đọc lựa chọn choice từ người dùng.
   - Nếu choice == "1": Hiển thị menu phụ (1. Mới nhất trước  2. Cũ nhất trước). Nếu chọn "1" gọi history.to_text_backward(), nếu "2" gọi history.to_text(), sau đó in {history.size} mục. Ngược lại báo Lựa chọn không hợp lệ..
   - Nếu choice == "2": Nhập text, gọi watch(history, text) trong khối try...except ValueError. Hàm kiểm tra độ dài tên; nếu size == 6 thì gọi remove_first() lấy tên phim bị đẩy ra, rồi gọi add_last(title). In thông báo ghi thành công (và tên phim bị bỏ nếu có).
   - Nếu choice == "3": Gọi undo_last(history) trong khối try...except ValueError. Hàm gọi remove_last(); nếu rỗng (IndexError) chuyển thành ValueError để in Lỗi: Lịch sử xem đang trống.
   - Nếu choice == "4": Nhập text, gọi import_old(history, text) trong khối try...except ValueError. Kiểm tra tên trước, sau đó kiểm tra size >= 6; nếu đạt chuẩn thì gọi add_first(title) và in xác nhận.
   - Nếu choice == "5": In Hẹn gặp lại trên Galaxy Play! và break khỏi vòng lặp.
   - Trường hợp khác: In Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5..

## 3. Sơ đồ prev, next

Trường hợp A: Danh sách có 3 node (A, B, C)

Trạng thái ban đầu (size = 3):
head                                                                 tail
 ↓                                                                    ↓
None <-- [prev | A | next] <==> [prev | B | next] <==> [prev | C | next] --> None

Sau khi gọi remove_first() (size = 2, trả về "A"):
- Cập nhật head = head.next (trỏ sang B), gán head.prev = None, giảm size còn 2.
         head                                           tail
          ↓                                              ↓
None <-- [prev | B | next] <==> [prev | C | next] --> None

Sau khi gọi remove_last() từ trạng thái 3 node (size = 2, trả về "C"):
- Cập nhật tail = tail.prev (trỏ sang B), gán tail.next = None, giảm size còn 2.
head                                           tail
 ↓                                              ↓
None <-- [prev | A | next] <==> [prev | B | next] --> None

Trường hợp B: Danh sách có 1 node duy nhất (A)

Trạng thái ban đầu (size = 1):
head, tail
    ↓
None <-- [prev | A | next] --> None

Sau khi gọi remove_first() hoặc remove_last() (size = 0, trả về "A"):
- Vì head is tail, đưa cả head = None và tail = None, giảm size về 0.
head = None
tail = None
size = 0

## 4. Danh sách đơn và danh sách đôi

| Thao tác | Danh sách đơn (Big-O) | Danh sách đôi (Big-O) | Ghi chú |
|---|---|---|---|
| add_first (Thêm đầu) | O(1) | O(1) | Chỉ cập nhật con trỏ head (và head.prev ở danh sách đôi). |
| add_last (Thêm cuối) | O(1) (có tail) / O(n) (không tail) | O(1) | Danh sách đôi cập nhật trực tiếp qua tail và tail.next. |
| remove_first (Xóa đầu) | O(1) | O(1) | Dịch head sang head.next; danh sách đôi đặt thêm head.prev = None. |
| remove_last (Xóa cuối) | O(n) | O(1) | Danh sách đơn buộc phải duyệt từ head để tìm node kế cuối; danh sách đôi lùi trực tiếp bằng tail.prev. |
| In mới nhất trước (to_text_backward) | O(n) (cần đệ quy, stack phụ hoặc đảo danh sách) | O(n) (duyệt thẳng từ tail theo prev) | Danh sách đôi duyệt ngược tự nhiên mà không tốn bộ nhớ phụ hay làm biến đổi cấu trúc danh sách. |

Bộ nhớ thêm mỗi node:
- Danh sách đơn: Lưu thêm 1 con trỏ (next) cho mỗi node.
- Danh sách đôi: Lưu thêm 2 con trỏ (prev và next) cho mỗi node (tốn nhiều hơn danh sách đơn 1 tham chiếu trên mỗi phần tử để đổi lấy khả năng truy xuất hai chiều O(1)).