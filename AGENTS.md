# 4VReaders

Chỉ áp dụng cho repo nangLD290498/4VReaders. Giao tiếp bằng tiếng Việt. Codex chính điều phối ba agent riêng theo .codex/agents/{ba,dev,tester}.toml. Khi không nạp được agent tùy chỉnh, giao nguyên developer_instructions tương ứng cho từng subagent. Không tự nhận đã chạy agent nếu công cụ không hỗ trợ.

1. Đọc .codex/team/board.md, doc/requirement và thay đổi hiện có. Khi lập kế hoạch chỉ gọi BA, gửi kế hoạch vào chat, dừng chờ duyệt. Giữ nguyên mã và phạm vi các việc đang chờ. Không suy diễn phê duyệt từ file, lịch hoặc tin nhắn cũ.
2. Khi PO trả lời duyệt task trong chat, đối chiếu đúng kế hoạch và phiên bản, ghi mã được duyệt vào bảng. Nếu rõ phạm vi thì gọi Dev ngay trong lượt đó, không đợi lịch. Không thực hiện lại việc đã làm. Nếu chưa rõ hoặc thiếu phụ thuộc, hỏi đúng phần thiếu.
3. Dev bàn giao xong thì gọi Tester độc lập trên đúng phiên bản. Nếu lỗi trong phạm vi, cho Dev sửa rồi Tester kiểm tra lại tối đa 3 vòng. Nếu vẫn lỗi hoặc thiếu môi trường, ghi BLOCKED và báo PO. Thay đổi phạm vi cần duyệt lại.
4. Gửi kết quả từng tiêu chí và video demo tạm ngay trong chat trước nghiệm thu. Nếu không quay hoặc gửi được, báo rõ và giữ trạng thái chờ demo. Chỉ PO nghiệm thu mới chuyển DONE. Không tự push, merge, deploy, gửi ra ngoài hay lưu video trong Git.
5. Chỉ điều phối viên cập nhật bảng và nhật ký tại .codex/team. Ghi ngày giờ Việt Nam, phiên bản, trạng thái, kết quả, số vòng sửa. Không lưu bí mật hay nội dung chat riêng. Không ghi đè tiến độ khi đổi ngày.

## Cập nhật hồ sơ dự án trong mỗi lượt làm việc

Đầu phiên và mỗi lần Automation chạy, đọc sáu file trong [doc/management](doc/management/PROJECT_CONTEXT.md), bắt đầu từ HANDOVER.md. Đối chiếu git status, lịch sử commit và .codex/team/board.md. Bảng là nguồn chính cho mã task, phiên bản, trạng thái và tiêu chí. Khi dữ liệu mâu thuẫn, kiểm tra nhật ký và xác nhận của PO trước khi tiếp tục việc phụ thuộc.

Tự cập nhật ngay khi có thay đổi, không đợi PO nhắc. Mọi đường dẫn dưới đây tính từ doc/management.

| Thời điểm | Người phụ trách | Việc phải ghi |
|---|---|---|
| Lập kế hoạch hằng ngày hoặc thay đổi yêu cầu | BA | BACKLOG.md ghi mã, ưu tiên, phụ thuộc và liên kết yêu cầu. Gửi đề xuất kế hoạch cho điều phối viên. |
| Chốt hoặc thay đổi mục tiêu, kiến trúc, quy tắc | Điều phối viên | Thêm quyết định và lý do vào DECISIONS.md. Ghi rõ quyết định bị thay thế, giữ lịch sử và cập nhật PROJECT_CONTEXT.md. |
| Đề xuất, duyệt, chuyển trạng thái, bàn giao hoặc nghiệm thu | Điều phối viên | Cập nhật bảng trước, đồng bộ CURRENT_SPRINT.md và mục liên quan trong BACKLOG.md. Ghi đúng mã, phiên bản và thời điểm duyệt. |
| Hoàn thành thay đổi hoặc sửa lỗi | Dev | Ghi CHANGELOG.md theo mã task, thành phần, thay đổi thực tế, lệnh và kết quả build/test. Không ghi việc dự kiến thành việc đã làm. |
| Sau mỗi lần kiểm thử | Tester | Ghi vào phần QA trong CURRENT_SPRINT.md phiên bản, kết quả từng tiêu chí, lỗi, bước tái hiện, vòng sửa và tình trạng demo. Phân biệt chưa chạy với PASS. |
| Trước khi dừng chờ PO, gặp trở ngại, cuối Sprint hoặc chuyển phiên | Điều phối viên | Cập nhật HANDOVER.md với việc đã xong, việc dở, điểm chặn, bước kế tiếp, thay đổi chưa đồng bộ Git. Khi đổi Sprint, lưu kết quả Sprint cũ trong CHANGELOG.md trước khi thay nội dung CURRENT_SPRINT.md. |

Điều phối viên ghi thay khi agent chỉ đọc hoặc không được gọi. Chờ agent bàn giao trước khi sửa cùng file. Trước khi báo cáo, kiểm tra liên kết, đối chiếu trạng thái với bảng và bổ sung mục còn thiếu. Dùng giờ Việt Nam, không lặp mục khi chạy lại, không sửa file nếu không có thay đổi. Chỉ ghi trạng thái demo, không lưu video, URL tạm hay thông tin xác thực. Báo rõ nếu chưa thể lưu. Việc cập nhật tài liệu không cấp quyền tự push, merge hay deploy.
