# Bài 4 · Lịch sử xem Galaxy Play

## Đầu vào và đầu ra

| Chức năng | Đầu vào | Kết quả và trường hợp biên |
|---|---|---|
| Xem lịch sử | Chọn 1 mới nhất trước hoặc 2 cũ nhất trước | In theo hướng đã chọn và số mục. Rỗng in `None`, 0 mục. Menu phụ sai báo lỗi. |
| Xem một phim | Tên từ 1 đến 40 ký tự sau khi cắt khoảng trắng | Nối vào cuối. Nếu phát sinh mục thứ bảy thì gỡ mục cũ nhất. Tên sai báo lỗi trước khi thêm. |
| Xóa mục vừa xem | Lựa chọn 3 | Gỡ và in tên ở cuối. Rỗng báo “Lịch sử xem đang trống”. |
| Nhập mục cũ | Tên phim hợp lệ | Nối vào đầu. Nếu đã có 6 mục thì từ chối. Kiểm tra tên trước khi kiểm tra sức chứa. |
| Thoát | Lựa chọn 5 | In lời chào. Menu chính sai cho phép nhập lại. |

Luồng CLI tạo lịch sử mẫu, lặp menu, chuyển yêu cầu đến hàm nghiệp vụ và in kết quả. Ở phần xem, chọn đi từ `tail` theo `prev` hoặc từ `head` theo `next`. Xóa ở hai đầu cập nhật `size` và giữ `head.prev`, `tail.next` bằng `None` khi có nút.

## Sơ đồ trước và sau khi xóa

```text
Mũi tên → là next, mũi tên ← là prev

Ba nút trước mỗi phép xóa
  None ← A ⇄ B ⇄ C → None     head = A, tail = C, size = 3
Sau remove_first()
  None ← B ⇄ C → None         head = B, tail = C, size = 2
Sau remove_last() trên ba nút ban đầu
  None ← A ⇄ B → None         head = A, tail = B, size = 2

Một nút trước mỗi phép xóa
  None ← A → None             head = tail = A, size = 1
Sau remove_first() hoặc remove_last()
  head = tail = None, size = 0
```

## So sánh với danh sách đơn có head và tail

| Thao tác | Danh sách đơn | Danh sách đôi |
|---|---|---|
| Thêm đầu | O(1) | O(1) |
| Thêm cuối | O(1) | O(1) |
| Xóa đầu | O(1) | O(1) |
| Xóa cuối | O(n), tìm nút trước cuối từ đầu | O(1), dùng `tail.prev` |
| In mới nhất trước | O(n) thời gian và O(n) chỗ lưu thứ tự tạm khi giữ nguyên liên kết | O(n) thời gian, duyệt ngược trực tiếp và dùng O(1) con trỏ ngoài bộ đệm kết quả in |

Danh sách đôi lưu thêm một tham chiếu `prev` mỗi nút, tức O(n) bộ nhớ thêm cho n nút. Bản CLI gom các phần thành chuỗi, nên vùng tạo kết quả tăng theo tổng độ dài văn bản ở cả hai hướng.

## Kết quả kiểm thử

| Dữ liệu hoặc thao tác | Mong đợi | Chạy thực tế |
|---|---|---|
| A, B, C, D | Xuôi A → B → C → D, ngược D → C → B → A, số lượng 4 | Đúng cả hai hướng và size |
| Xóa đầu, cuối và nút duy nhất | Đầu mới hoặc cuối mới chặn bằng None, xóa hết đưa size về 0 | Đúng |
| Xóa danh sách rỗng | `IndexError` trong lớp, `ValueError` từ chức năng nghiệp vụ | Đúng hai loại lỗi |
| Thêm phim thứ bảy hoặc nhập cũ khi đầy | Gỡ mục cũ nhất khi xem, từ chối khi nhập cũ | Đúng, giữ 6 mục |
| Tên hoặc menu sai | In thông báo và tiếp tục | Đúng theo kịch bản CLI |

Chạy `python -B kiem_tra.py`, đạt **5/5 mục**. Mục cuối chạy `main.py` và kiểm tra các thông báo mẫu.
