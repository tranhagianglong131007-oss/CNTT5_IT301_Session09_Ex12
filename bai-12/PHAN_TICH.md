# Phân tích và thiết kế: sản phẩm đã xem gần đây

## 1. Input / Output

| Phương thức | Đầu vào | Trả về / tác dụng | Trong các bẫy |
|---|---|---|---|
| RecentlyViewed(limit) | limit (int) | Khởi tạo danh sách rỗng có giới hạn tối đa limit phần tử | Nếu limit là 0, âm, số thực (2.5) hoặc chuỗi ("3") thì báo ValueError("Giới hạn phải là số nguyên dương") |
| view(product) | product (str) | Không trả về (None); chuẩn hóa mã và đưa lên đầu danh sách | Chuỗi rỗng hoặc chỉ có khoảng trắng thì bỏ qua; mã trùng ("sp01", " SP01 ") được đưa lên đầu không lặp; giới hạn 1 chỉ giữ mã mới nhất |
| items() | Không có | Trả về list mã sản phẩm theo thứ tự mới nhất đứng trước | Khi chưa xem gì hoặc vừa xóa lịch sử thì trả về [] |
| set_limit(limit), clear() | limit (int) / Không có | Đổi giới hạn lưu trữ / Xóa sạch lịch sử xem | Giảm giới hạn chỉ giữ các mã mới nhất; tăng giới hạn giữ nguyên danh sách hiện tại; truyền limit sai báo ValueError và giữ nguyên trạng thái cũ |

## 2. Đầu nào là mới nhất; maxlen bỏ phía nào
- Đầu bên trái của deque được chọn là vị trí mới nhất (thêm bằng appendleft), đầu bên phải là vị trí cũ nhất.
- Khi deque đã đạt đủ số phần tử tối đa (maxlen) và gọi appendleft để thêm mã mới vào bên trái, deque sẽ tự động đẩy và loại bỏ phần tử ở ngoài cùng bên phải. Điều này hoàn toàn khớp với yêu cầu nghiệp vụ vì phần tử bên phải chính là sản phẩm được xem cũ nhất.

## 3. Các bước của view; chạy tay
Các bước xử lý trong view(product):
1. Chuẩn hóa chuỗi đầu vào bằng cách cắt khoảng trắng hai đầu và chuyển sang chữ in hoa (product.strip().upper()). Nếu kết quả là chuỗi rỗng thì thoát hàm ngay.
2. Kiểm tra xem mã đã chuẩn hóa có nằm trong deque hiện tại chưa. Nếu đã có thì xóa vị trí cũ đi bằng remove(code).
3. Chèn mã vào đầu bên trái bằng appendleft(code) (nếu deque đầy và mã chưa từng tồn tại, phần tử cũ nhất bên phải sẽ tự động bị đẩy ra).

Chạy tay ví dụ ở mục 2.3 (giới hạn 3):

| Lượt xem | Danh sách sau lượt (trái → phải) |
|---|---|
| Xem SP01 | ['SP01'] |
| Xem sp02 | ['SP02', 'SP01'] |
| Xem ' SP03 ' | ['SP03', 'SP02', 'SP01'] |
| Xem SP04 | ['SP04', 'SP03', 'SP02'] |
| Xem tiếp SP02 | ['SP02', 'SP04', 'SP03'] |

## 4. set_limit
- Thuộc tính maxlen của deque trong Python là chỉ đọc, không thể gán lại trực tiếp sau khi khởi tạo.
- Cách xử lý của set_limit(limit):
  1. Kiểm tra tính hợp lệ của limit (phải là số nguyên dương, nếu sai báo ValueError ngay để giữ nguyên danh sách cũ).
  2. Lấy các phần tử hiện có từ trái sang phải (mới nhất trước) cắt tối đa limit phần tử đầu tiên: list(self._items)[:limit].
  3. Tạo mới một deque(danh_sach_moi, maxlen=limit) và gán lại cho self._items. Nhờ đó giảm giới hạn sẽ giữ đúng N sản phẩm mới nhất bên trái, còn tăng giới hạn sẽ giữ nguyên toàn bộ sản phẩm cũ và mở rộng sức chứa.

So sánh cách kiểm tra trùng và dùng list.insert(0, ...):
- Kiểm tra mã đã có (code in self._items) và xóa (remove) trên deque tốn tối đa N phép so sánh (O(N)). Với giới hạn phổ biến N = 20, mỗi lượt xem chỉ tốn tối đa vài chục phép so sánh nên 200.000 lượt xem chạy xong trong vài phần trăm giây (nhanh hơn nhiều so với mức trần 2 giây).
- Nếu dùng list thông thường và insert(0, ...), mỗi lần chèn vào đầu danh sách Python phải dịch chuyển toàn bộ N phần tử sang phải trong bộ nhớ, đồng thời phải tự cắt đuôi thủ công khi vượt giới hạn. Dùng deque hỗ trợ appendleft ở đầu và tự động cắt đuôi nhờ maxlen bằng mã C nên gọn và hiệu quả hơn hẳn.

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| Bẫy 1 (Xem lại mã cũ): limit=3, xem A, B, C, A | ['A', 'C', 'B'] | ['A', 'C', 'B'] |
| Bẫy 2 (Chuẩn hóa và mã rỗng): limit=3, xem "sp01", " SP01 ", "   ", "" | ['SP01'] | ['SP01'] |
| Bẫy 3 (Giới hạn 1): limit=1, xem A rồi xem B | ['B'] | ['B'] |
| Bẫy 4 (Giảm rồi tăng giới hạn): limit=4 xem A, B, C, D → set_limit(2) → set_limit(3) xem E, F | ['D', 'C'] sau khi giảm; ['F', 'E', 'D'] sau khi tăng và xem thêm | ['D', 'C'] và ['F', 'E', 'D'] |
| Bẫy 5a (Giới hạn sai): RecentlyViewed(0), RecentlyViewed(-1), RecentlyViewed(2.5), RecentlyViewed("3"), set_limit(0) | Đều báo ValueError và giữ nguyên danh sách cũ khi set_limit lỗi | Đều báo ValueError và giữ nguyên danh sách cũ |
| Bẫy 5b (200.000 lượt xem): limit=20, xem vòng lặp SP0..SP49 đủ 200.000 lần | Chạy xong dưới 2 giây, 2 phần tử đầu là ['SP49', 'SP48'] | Chạy xong trong ~0.08 giây, trả về ['SP49', 'SP48'] |

## 6. Độ phức tạp
Gọi N là giới hạn số sản phẩm (limit):
- view(product): O(N) — tốn tối đa N phép so sánh khi kiểm tra trùng (in) và dịch chuyển cục bộ khi gọi remove(code), thao tác appendleft(code) là O(1).
- items(): O(N) — sao chép tối đa N phần tử từ deque sang list.
- set_limit(limit): O(N) — cắt tối đa N phần tử đầu và khởi tạo lại deque mới với maxlen mới.
- clear(): O(N) (hoặc O(1) tùy cấp phát bộ nhớ) — dọn sạch tối đa N phần tử trong deque.

Lý do chấp nhận được: Trên ứng dụng thực tế, danh sách "Đã xem gần đây" chỉ hiển thị cho người dùng một số lượng nhỏ sản phẩm (mặc định N = 20, tối đa vài chục mục). Khi N là một hằng số nhỏ, chi phí O(N) thực tế tương đương thời gian hằng số O(1), đảm bảo phản hồi tức thì mỗi khi khách mở trang sản phẩm.