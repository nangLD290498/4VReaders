# Bàn giao 4VReaders · 23/12/2026

**Điểm dừng** — [P01 v1](CURRENT_SPRINT.md) đang chờ PO duyệt T01 và T02. Chưa triển khai ứng dụng. Thay đổi tài liệu không phải phê duyệt task.

1. Đọc [quy trình](../../AGENTS.md), [bối cảnh](PROJECT_CONTEXT.md) và [bảng công việc](../../.codex/team/board.md). Kiểm tra nhánh và thay đổi chưa đồng bộ bằng `git status -sb` và `git log -3 --oneline`.
2. Đối chiếu [backlog](BACKLOG.md), [quyết định](DECISIONS.md) và [lịch sử](CHANGELOG.md). Giữ mã task đang chờ, chỉ xử lý phạm vi đã được PO duyệt trong chat.
3. Khi bắt đầu T01, kiểm tra lại javac, Maven và MySQL. Lần trước môi trường có Java 21 nhưng chưa thấy javac và mvn trong PATH. T02 cần API thật để nghiệm thu tích hợp.
4. Tester từng thử quay trang mẫu. Vẫn cần quay ứng dụng thật sau khi kiểm thử đạt.

BA lập kế hoạch lúc 08:00 từ thứ Hai đến thứ Sáu theo giờ Việt Nam. Automation dùng lại chat đã thiết lập. Khi chuyển phiên, kiểm tra nơi nhận báo cáo trước khi tạo lịch mới để tránh trùng.
