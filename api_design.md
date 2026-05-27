================================================================================
GIẢI THÍCH QUYẾT ĐỊNH THIẾT KẾ - HỆ THỐNG ĐẶT VÉ XE KHÁCH
================================================================================

1. LÝ DO CHỌN METHOD CHO TỪNG ENDPOINT

- GET /api/v1/trips
  Dùng GET vì đây là thao tác đọc danh sách dữ liệu, không làm thay đổi trạng thái hệ thống.

- GET /api/v1/trips/{tripId}
  Dùng GET + path variable vì tripId là định danh của một resource cụ thể.

- GET /api/v1/trips/search?from=&to=
  Dùng GET + query params vì đây là thao tác lọc/tìm kiếm trên tập dữ liệu.

- POST /api/v1/tickets
  Dùng POST vì đây là thao tác tạo mới vé. Vé được sinh mới hoàn toàn, thường server tạo `ticketId`.

- DELETE /api/v1/tickets/{ticketId}
  Dùng DELETE vì đây là thao tác xóa/hủy một resource đã tồn tại.

- PATCH /api/v1/tickets/{ticketId}
  Dùng PATCH vì chỉ cập nhật một phần thông tin của vé: họ tên và số điện thoại.


2. ENDPOINT NÀO DỄ GÂY PHÂN VÂN?

### a) Đặt vé mới: POST hay PUT?
Chọn POST.

Lý do:
- Đây là tạo resource mới, chưa có `ticketId` trước.
- Server thường tự sinh mã vé.
- POST phù hợp với hành vi tạo mới trong REST.

PUT chỉ phù hợp nếu client đã biết trước toàn bộ định danh resource và gửi thay thế toàn bộ resource đó.

### b) Cập nhật thông tin hành khách: PUT hay PATCH?
Chọn PATCH.

Lý do:
- Chỉ cập nhật 2 trường: tên và số điện thoại.
- Không cần thay thế toàn bộ vé.
- PATCH đúng với cập nhật một phần.

Nếu nghiệp vụ yêu cầu gửi lại toàn bộ thông tin vé thì có thể dùng PUT, nhưng ở bài này PATCH hợp lý hơn.

### c) Hủy vé: DELETE hay POST /cancel?
Chọn DELETE.

Lý do:
- Hủy vé là xóa resource `ticket` khỏi hệ thống.
- DELETE ngắn gọn, chuẩn RESTful hơn.
- Không nên tạo endpoint dạng hành động như `/cancel` nếu không bắt buộc.


3. TỔNG KẾT RESTFUL DESIGN

- GET: đọc dữ liệu
- POST: tạo mới
- PUT: thay thế toàn bộ
- PATCH: cập nhật một phần
- DELETE: xóa resource

Thiết kế này giúp API rõ nghĩa, dễ bảo trì và đúng chuẩn RESTful cho ứng dụng mobile kết nối.
================================================================================

