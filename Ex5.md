## 1. Thiết kế các Endpoint API

Nguyên tắc thiết kế RESTful API: sử dụng danh từ số nhiều (ví dụ `/books`) làm tài nguyên và kết hợp với các phương thức HTTP (GET, POST, PUT, PATCH, DELETE).

Dưới đây là các endpoint chính cho quản lý sách:

- **Danh sách endpoint**

### GET /books
- Mô tả: Lấy danh sách tất cả sách (hỗ trợ filter/query như `?author=...`, pagination nếu cần).
- Success: 200 OK — trả về mảng các đối tượng sách.
- Lỗi có thể có:
  - 400 Bad Request — query không hợp lệ (ví dụ truyền sai cấu trúc pagination).
  - 500 Internal Server Error — lỗi backend / cơ sở dữ liệu.

### GET /books/:id
- Mô tả: Lấy chi tiết một cuốn sách theo ID (ví dụ `/books/1`).
- Success: 200 OK — trả về object chi tiết sách.
- Lỗi có thể có:
  - 400 Bad Request — ID sai định dạng (ví dụ truyền chuỗi khi cần số).
  - 404 Not Found — không tìm thấy sách với ID tương ứng.

### POST /books
- Mô tả: Tạo mới một cuốn sách.
- Success: 201 Created — trả về object sách vừa tạo (kèm ID).
- Lỗi có thể có:
  - 400 Bad Request — thiếu trường bắt buộc hoặc kiểu dữ liệu không hợp lệ.
  - 409 Conflict — trùng lặp (ví dụ trùng ISBN hoặc trùng tiêu đề + tác giả được coi là trùng).

### PUT /books/:id
- Mô tả: Cập nhật toàn bộ thông tin một cuốn sách theo ID (replace toàn bộ tài nguyên).
- Success: 200 OK — trả về object sau khi cập nhật.
- Lỗi có thể có:
  - 400 Bad Request — payload thiếu trường bắt buộc hoặc dữ liệu không hợp lệ.
  - 404 Not Found — ID không tồn tại.

### PATCH /books/:id
- Mô tả: Cập nhật một phần của cuốn sách (chỉ các trường cần thay đổi).
- Success: 200 OK — trả về object sau khi cập nhật.
- Lỗi có thể có:
  - 400 Bad Request — payload không hợp lệ.
  - 404 Not Found — ID không tồn tại.

### DELETE /books/:id
- Mô tả: Xóa một cuốn sách theo ID.
- Success: 200 OK hoặc 204 No Content — xóa thành công.
- Lỗi có thể có:
  - 404 Not Found — ID không tồn tại.
  - 403 Forbidden — không được phép xóa (ví dụ sách đang có người mượn).

### GET /books?author={tên_tác_giả}
- Mô tả: Tìm sách theo tác giả (query parameter `author`).
- Success: 200 OK — trả về mảng sách của tác giả (có thể là mảng rỗng nếu không tìm thấy).
- Lỗi có thể có:
  - 400 Bad Request — query parameter rỗng hoặc chứa ký tự không hợp lệ.
  - 500 Internal Server Error — lỗi khi thực hiện truy vấn tìm kiếm.

## 2. Ví dụ Request / Response (JSON)

### Trường hợp 1: Thêm một sách mới thành công
Request: POST /books

```json
{
  "title": "Lão Hạc",
  "author": "Nam Cao",
  "year": 1943,
  "available": true
}
```

Response (201 Created):

```json
{
  "id": 105,
  "title": "Lão Hạc",
  "author": "Nam Cao",
  "year": 1943,
  "available": true,
  "createdAt": "2026-05-19T12:00:00Z"
}
```

### Trường hợp 2: Tìm sách theo tác giả không có kết quả
Request: GET /books?author=UnknownAuthor
(Không có request body)

Response (200 OK):

> Theo chuẩn REST, tìm kiếm không ra kết quả vẫn là thành công và nên trả về một mảng rỗng.

```json
{
  "success": true,
  "message": "No books found for the given author",
  "data": []
}
```

## 3. Phân biệt PUT và PATCH

| Đặc điểm | PUT | PATCH |
|---|---:|---:|
| Mục đích | Thay thế toàn bộ tài nguyên (replace) | Cập nhật một phần của tài nguyên (partial update) |
| Payload | Thường yêu cầu gửi đầy đủ các trường của đối tượng; nếu thiếu, có thể ghi đè thành null/giá trị mặc định | Chỉ cần gửi các trường cần thay đổi; các trường khác giữ nguyên |
| Tính idempotent | Có (gọi nhiều lần với cùng payload cho kết quả giống nhau) | Không bắt buộc (tùy cách triển khai) |

### Khi nào dùng PUT / PATCH
- Nên dùng PATCH cho các cập nhật nhỏ, ví dụ thay đổi trạng thái `available` khi mượn/trả sách — tiết kiệm băng thông và giảm rủi ro ghi đè dữ liệu.
- Dùng PUT khi cần thay thế toàn bộ tài nguyên (ví dụ nhập lại hoặc sửa lỗi toàn bộ thông tin cuốn sách).

> Lưu ý: trong đề bài bài tập yêu cầu "Cập nhật toàn bộ thông tin sách theo id" nên sử dụng PUT là phù hợp với yêu cầu đó.

---

Tài liệu đã được định dạng lại: tiêu đề rõ ràng, sử dụng các khối mã JSON, bảng so sánh PUT/PATCH và các phần endpoint được tách biệt để dễ đọc.
