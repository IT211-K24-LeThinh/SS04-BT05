# REST API Spec - Hệ thống Đặt Vé Xe

## 1) Cây thư mục project (phần nộp)

```text
ex/
├── build.gradle
├── gradlew
├── gradlew.bat
├── HELP.md
├── settings.gradle
├── api_spec_bus_ticket_booking.md
├── api_design_decisions.txt
└── src/
    └── main/
        └── resources/
            └── application.properties
```

> Ghi chú: Toàn bộ source code thừa của bài cũ đã được xóa để project chỉ còn phần tài liệu thiết kế API.

## 2) Bảng 6 endpoint RESTful

| HTTP Method | Endpoint URL | Mô tả | Request Body/Param | Response |
|---|---|---|---|---|
| GET | `/api/v1/trips` | Lấy danh sách tất cả chuyến xe có sẵn | Không có | `200 OK` + JSON array danh sách chuyến xe |
| GET | `/api/v1/trips/{tripId}` | Lấy thông tin chi tiết một chuyến xe theo ID | `tripId` trong path | `200 OK` + JSON object chuyến xe; `404 NOT FOUND` nếu không tồn tại |
| GET | `/api/v1/trips/search?from=Hà%20Nội&to=TP.HCM` | Tìm chuyến xe theo tuyến đường | Query params: `from`, `to` | `200 OK` + JSON array các chuyến xe phù hợp |
| POST | `/api/v1/tickets` | Đặt vé mới cho một chuyến xe cụ thể | JSON body: `tripId`, `passengerName`, `phoneNumber`, `seatCount` | `201 CREATED` + JSON vé đã tạo (bao gồm `ticketId`) |
| DELETE | `/api/v1/tickets/{ticketId}` | Hủy vé đã đặt | `ticketId` trong path | `200 OK` hoặc `204 NO CONTENT` khi hủy thành công; `404 NOT FOUND` nếu vé không tồn tại |
| PATCH | `/api/v1/tickets/{ticketId}` | Cập nhật thông tin hành khách trên vé | `ticketId` trong path; JSON body: `passengerName`, `phoneNumber` | `200 OK` + JSON vé đã cập nhật; `404 NOT FOUND` nếu vé không tồn tại |

## 3) Quy ước RESTful đề xuất

- Base URL: `/api/v1/`
- Resource dùng danh từ số nhiều: `trips`, `tickets`
- Response luôn là JSON
- Không trả `String` raw
- Có versioning để dễ bảo trì về sau

## 4) Mẫu request/response ngắn

### Đặt vé mới
**POST** `/api/v1/tickets`

Request body:
```json
{
  "tripId": "TRIP-1001",
  "passengerName": "Nguyễn Văn A",
  "phoneNumber": "0901234567",
  "seatCount": 2
}
```

Response:
```json
{
  "ticketId": "TICKET-20260527-001",
  "tripId": "TRIP-1001",
  "passengerName": "Nguyễn Văn A",
  "phoneNumber": "0901234567",
  "seatCount": 2,
  "status": "CONFIRMED"
}
```

### Cập nhật thông tin hành khách
**PATCH** `/api/v1/tickets/TICKET-20260527-001`

Request body:
```json
{
  "passengerName": "Nguyễn Văn B",
  "phoneNumber": "0912345678"
}
```

Response:
```json
{
  "ticketId": "TICKET-20260527-001",
  "tripId": "TRIP-1001",
  "passengerName": "Nguyễn Văn B",
  "phoneNumber": "0912345678",
  "seatCount": 2,
  "status": "CONFIRMED"
}
```

