# Backend Spring Boot · Modular Monolith

Một ứng dụng Java 21, một dự án Maven và một database MySQL. Dự kiến đặt pom.xml và Dockerfile tại ms_4vreaders/, lớp khởi động tại vn.booklibrary, migration Flyway tại src/main/resources/db/migration và kiểm thử tại src/test/java/vn/booklibrary.

| Package | Nghiệp vụ |
|---|---|
| identity | Tài khoản và phân quyền |
| catalog | Ấn bản và ISBN |
| shelf | Tủ sách, chủ sở hữu và trạng thái bản vật lý |
| discovery | Tìm sách công khai theo khu vực |
| loans | Mượn và trả |
| exchanges | Đổi sách và chuyển quyền sở hữu |
| wishlist | Danh sách muốn đọc |

config quản lý bảo mật và CORS. common chứa xử lý lỗi chung. Các module gọi nhau qua phương thức Java công khai và tự quản lý repository.

Khi duyệt mượn, loans gọi shelf để kiểm tra chủ sách và chuyển AVAILABLE sang RESERVED trong cùng giao dịch với cập nhật khoản mượn. Nếu bản sách đã bị giữ, hoàn tác và trả HTTP 409. Khi đổi sách, khóa hai bản theo thứ tự copyId rồi cập nhật cả hai trong một giao dịch. Kiểm thử cạnh tranh giữa mượn và đổi trên MySQL.
