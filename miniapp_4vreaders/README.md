# Frontend · Đề xuất React, TypeScript và Vite

Đặt package.json, package-lock.json, vite.config.ts và index.html ở đây khi khởi tạo. Ưu tiên giao diện điện thoại.

- src/app chứa router, layout và các provider.
- src/features gom màn hình, thành phần UI, hook và hàm gọi API theo tính năng. Ví dụ loans có pages/MyLoansPage.tsx, components/RequestLoanButton.tsx và api/loans.ts.
- src/shared/api chứa HTTP client đọc VITE_API_BASE_URL trỏ tới backend Spring Boot và chuyển lỗi API thành thông báo. Biến Vite công khai nên không chứa bí mật.
- src/shared/ui chứa thành phần dùng chung. public dành cho tài nguyên tĩnh.
- Đặt unit test cạnh component. tests/e2e dành cho Playwright với hai tài khoản giả lập. Quay demo tạm để gửi trong chat trước nghiệm thu, không đưa video vào Git.

Tuyến đề xuất gồm /shelf, /books/:editionId, /nearby, /loans, /exchanges và /wishlist. Nếu camera bị từ chối, người dùng vẫn có thể nhập ISBN.
