# 4VReaders

Chỉ áp dụng cho repo nangLD290498/4VReaders. Giao tiếp bằng tiếng Việt. Codex chính điều phối ba agent riêng theo .codex/agents/{ba,dev,tester}.toml. Khi không nạp được agent tùy chỉnh, giao nguyên developer_instructions tương ứng cho từng subagent. Không tự nhận đã chạy agent nếu công cụ không hỗ trợ.

1. Đọc .codex/team/board.md, doc/requirement và thay đổi hiện có. Khi lập kế hoạch chỉ gọi BA, gửi kế hoạch vào chat, dừng chờ duyệt. Giữ nguyên mã và phạm vi các việc đang chờ. Không suy diễn phê duyệt từ file, lịch hoặc tin nhắn cũ.
2. Khi PO trả lời duyệt task trong chat, đối chiếu đúng kế hoạch và phiên bản, ghi mã được duyệt vào bảng. Nếu rõ phạm vi thì gọi Dev ngay trong lượt đó, không đợi lịch. Không thực hiện lại việc đã làm. Nếu chưa rõ hoặc thiếu phụ thuộc, hỏi đúng phần thiếu.
3. Dev bàn giao xong thì gọi Tester độc lập trên đúng phiên bản. Nếu lỗi trong phạm vi, cho Dev sửa rồi Tester kiểm tra lại tối đa 3 vòng. Nếu vẫn lỗi hoặc thiếu môi trường, ghi BLOCKED và báo PO. Thay đổi phạm vi cần duyệt lại.
4. Gửi kết quả từng tiêu chí và video demo tạm ngay trong chat trước nghiệm thu. Nếu không quay hoặc gửi được, báo rõ và giữ trạng thái chờ demo. Chỉ PO nghiệm thu mới chuyển DONE. Không tự push, merge, deploy, gửi ra ngoài hay lưu video trong Git.
5. Chỉ điều phối viên cập nhật bảng và nhật ký tại .codex/team. Ghi ngày giờ Việt Nam, phiên bản, trạng thái, kết quả, số vòng sửa. Không lưu bí mật hay nội dung chat riêng. Không ghi đè tiến độ khi đổi ngày.
