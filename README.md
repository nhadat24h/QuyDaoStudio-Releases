# Quỹ Đạo Studio cho macOS

[Tải bộ cài mới nhất](https://github.com/nhadat24h/QuyDaoStudio-Releases/releases/latest)

Chọn **arm64** cho Mac chip Apple M hoặc **x86_64** cho Mac Intel. Tải tệp **.dmg** ở mục Assets. Tệp JSON dành cho trình cập nhật tự động.

Quỹ Đạo Studio cho macOS

1. Dừng bản Studio cũ. Nếu có dữ liệu, sao lưu thư mục
   ~/Library/Application Support/QuyDaoStudio-Public/QuyDao-Studio-macOS/
2. Kéo QuyDaoStudio.app vào Applications rồi mở ứng dụng từ đó.
   Khi không có quyền ghi tại /Applications, dùng ~/Applications.
   Bản này chưa được Apple công chứng. Chỉ mở khi tin cậy nguồn tải
   và đã đối chiếu SHA-256 với trang phát hành. Nếu macOS chặn lần đầu,
   vào System Settings > Privacy & Security > Open Anyway cho QuyDaoStudio.
3. Mở menu Quỹ Đạo trên thanh trên cùng màn hình. Studio chạy tại
   http://127.0.0.1:4173/ . Hãy dùng “Sửa cấu hình .env” để nhập khóa của bạn.
   Thoát Studio từ menu rồi mở lại sau khi sửa cấu hình.
4. Để dùng Muse, cài Google Chrome, Edge hoặc Chromium trong Applications,
   vào “Import tài khoản” trong Studio rồi đăng nhập tài khoản của bạn.
   Khóa quản trị Muse cục bộ nằm ở dòng MUSE2API_KEY trong
   .studio/muse2api-local/worker.env của thư mục dữ liệu. Giữ bí mật tệp này.
5. Khi mở, Studio kiểm tra và tải bản cập nhật có chữ ký. Bản mới được áp dụng
   khi mở lại ứng dụng. Đợi video đang tạo xong trước khi thoát. Nếu cập nhật lỗi,
   cài đè ứng dụng từ https://github.com/nhadat24h/QuyDaoStudio-Releases/releases/latest
   Không xoá thư mục dữ liệu. Không chạy đồng thời với PublicforMAC.

6. Veo2API dùng Google Chrome và tài khoản Google Flow riêng. Mở Veo2API từ
   thanh bên Studio hoặc http://127.0.0.1:18612/admin, chọn Profile Pool,
   đăng nhập tài khoản Google Flow rồi bấm Kiểm tra toàn Pool.
   Quay lại Studio, chọn Clip AI và VEO2APILOCAL. Nhiều ảnh tham chiếu sẽ
   được dùng để tạo khung đầu bằng Nano Banana 3. Tạo ảnh, clip và nâng cấp
   1080p có thể sử dụng tín dụng Google Flow. Studio tự tạo khóa nội bộ.
