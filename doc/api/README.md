# API v1 · Ví dụ dự kiến

Dự kiến dùng một hợp đồng OpenAPI cho toàn bộ backend. Frontend chỉ gọi backend trực tiếp bằng HTTPS ở môi trường triển khai.

| Thao tác | Đầu vào | Kết quả |
|---|---|---|
| GET /api/v1/editions?isbn=… | ISBN | Thông tin ấn bản |
| POST /api/v1/copies | editionId, condition | 201 và copyId mới |
| POST /api/v1/loans | copyId | 201 và yêu cầu PENDING |
| POST /api/v1/loans/{id}/approve | ID yêu cầu | 200 nếu giữ sách thành công, 403 nếu sai chủ, 409 nếu đã bị giữ |

Suy ra người thao tác từ phiên đăng nhập. Khi gặp 409, giao diện tải lại trạng thái. Xem [REQ-004](../requirement/REQ-004.md).
