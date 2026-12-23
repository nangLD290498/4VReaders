# Danh mục yêu cầu · Bản nháp

Mục tiêu là giúp người đọc tìm và luân chuyển sách giấy trong cộng đồng gần nơi ở. Các dòng dưới đây chờ chủ sản phẩm duyệt.

| Mã | Module | Kết quả cần kiểm tra |
|---|---|---|
| REQ-001 | identity | Thành viên đăng nhập và chỉ sửa được hồ sơ của mình. |
| REQ-002 | catalog, shelf | Quét hoặc nhập ISBN, thêm hai bản cùng ấn bản và quản lý riêng từng bản. |
| REQ-003 | discovery | Tìm sách theo khu vực, ẩn địa chỉ chính xác và sách riêng tư. |
| [REQ-004](REQ-004.md) | loans | Đề nghị mượn, duyệt, giao và nhận lại đúng bản sách. |
| REQ-005 | exchanges | Sau trao đổi được xác nhận, cập nhật cả hai tủ sách trong cùng giao dịch. |
| REQ-006 | wishlist | Lưu hoặc bỏ một ấn bản khỏi danh sách mong muốn, tránh trùng lặp. |

BA tạo tài liệu theo [mẫu](template.md). Dev chỉ triển khai task đã duyệt trong chat. Tester đối chiếu từng tiêu chí, báo kết quả và gửi demo trước khi chủ sản phẩm nghiệm thu.

Cần chốt cách xác nhận giao nhận, hạn mượn, phạm vi tìm kiếm và cơ chế đổi sách trực tiếp hay bằng điểm. Các ý tưởng thu phí, bán sách và chiến dịch cộng đồng để xem xét riêng.
