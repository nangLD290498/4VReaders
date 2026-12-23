# 4VReaders · Bảng công việc

## Kế hoạch P01 v1 · Chờ PO duyệt

| Mã | Kết quả | Tiêu chí nghiệm thu | Trạng thái |
|---|---|---|---|
| T01 | Spring Boot Java 21, Maven, MySQL, Flyway | Build thành công, chạy migration hai lần không trùng, GET /api/v1/health trả 200 khi DB sẵn sàng | PENDING_APPROVAL |
| T02 | React, TypeScript, Vite, trang chủ | Build thành công, hiển thị trên điện thoại và desktop, báo kết nối API, thử lại và phục hồi sau lỗi | PENDING_APPROVAL |

T02 cần T01 để kiểm thử tích hợp thật. Nếu chỉ duyệt T02, báo rõ giới hạn kiểm thử. Các yêu cầu REQ-001 đến REQ-006 vẫn là bản nháp tại [danh mục](../../doc/requirement/README.md).

## Nhật ký

Chưa có task được phê duyệt. Luồng dự kiến PENDING_APPROVAL → APPROVED → IN_PROGRESS → READY_FOR_QA → TESTING → WAITING_DEMO → WAITING_PO → DONE. Ghi BLOCKED kèm lý do nếu không thể tiếp tục.
