# Cong's Studio cho Windows và macOS

[Tải bộ cài mới nhất](https://github.com/nhadat24h/QuyDaoStudio-Releases/releases/latest) · [Hướng dẫn Codex và Claude qua MCP](https://github.com/nhadat24h/QuyDaoStudio-Releases/releases/latest/download/HUONG-DAN-CODEX-MCP.pdf) · [Mã SHA-256](https://github.com/nhadat24h/QuyDaoStudio-Releases/releases/latest/download/SHA256SUMS.txt)

| Máy tính | Bộ cài |
| --- | --- |
| Windows x64 | [Windows 1.4.1 · ZIP](https://github.com/nhadat24h/QuyDaoStudio-Releases/releases/download/v1.4.1/CongsStudio-1.4.1-Windows-x64.zip) |
| Mac Apple Silicon | [macOS 1.4.0 · DMG](https://github.com/nhadat24h/QuyDaoStudio-Releases/releases/download/v1.4.0/CongsStudio-1.4.0-arm64.dmg) |
| Mac Intel | [macOS 1.4.0 · DMG](https://github.com/nhadat24h/QuyDaoStudio-Releases/releases/download/v1.4.0/CongsStudio-1.4.0-x86_64.dmg) |

Các tệp `update-…json` dành cho trình cập nhật tự động trên Windows và macOS. Bạn chỉ cần tải một bộ cài phù hợp với máy.

Trước khi nâng cấp, chờ tác vụ kết thúc, sao lưu dữ liệu rồi thoát phiên bản cũ. Không chạy đồng thời hai bản Studio trên cùng cổng.

## Windows

**Từ 1.4.1**, Studio tự kiểm tra và tải bản mới khi khởi động. Vào **Cấu hình → Kiểm tra cập nhật** để kiểm tra ngay. Khi tải xong, đợi các tác vụ hoàn tất, nhấn **Ctrl+C** trong cửa sổ Studio và mở lại `Cong's Studio.exe`. Giữ cửa sổ mở trong khi trình cập nhật kiểm tra chữ ký và khởi động thử.

**Cài lần đầu hoặc nâng cấp từ 1.4.0 trở về trước**

Giải nén ZIP vào thư mục có quyền ghi. Nếu nâng cấp trên cùng máy, sao chép `.env`, `.studio` và `services/MuseImport/data` từ bản cũ sang thư mục mới trước lần mở đầu tiên. Nhấp đúp `Cong's Studio.exe`, giữ cửa sổ mở trong khi làm phim. Chi tiết có trong `HUONG-DAN.txt`.

## macOS

Sao chép HUONG-DAN-CODEX-MCP.pdf và HUONG-DAN-CODEX-MCP.html vào
Documents trước khi tháo ổ đĩa cài đặt. Bản HTML có các câu lệnh mẫu
để sao chép vào Codex. Xem thêm KET-NOI-AI.md và VEO2API.md.

1. Dừng bản Studio cũ. Nếu có dữ liệu, sao lưu thư mục
   ~/Library/Application Support/QuyDaoStudio-Public/QuyDao-Studio-macOS/
2. Kéo Cong's Studio (QuyDaoStudio.app) vào Applications rồi mở ứng dụng từ đó.
   Khi không có quyền ghi tại /Applications, dùng ~/Applications.
   Bản này chưa được Apple công chứng. Chỉ mở khi tin cậy nguồn tải
   và đã đối chiếu SHA-256 với trang phát hành. Nếu macOS chặn lần đầu,
   vào System Settings > Privacy & Security > Open Anyway cho Cong's Studio.
3. Mở menu Cong's Studio trên thanh trên cùng màn hình. Studio chạy tại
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

7. Để dùng Codex, Claude Desktop hoặc Claude Code, mở Kết nối AI trong
   Studio và chọn Kết nối cạnh ứng dụng. Thoát hẳn rồi mở lại ứng dụng AI.
   Giữ Studio chạy trên cùng máy. Yêu cầu AI liệt kê profile để kiểm tra.
   Viết kịch bản sẽ lưu bản nháp. Mặc định bạn duyệt trước khi tạo video.
   Nội dung đọc qua công cụ có thể được gửi tới nhà cung cấp AI.

8. Trong Profile, chọn Tạo Profile từ video mẫu rồi chọn Codex hoặc Claude
   qua MCP để phân tích mà không cần OpenAI API Key. Nếu dùng Whisper,
   cài Python 3.12 hoặc 3.13 có pip và đặt STUDIO_WHISPER_PYTHON trong
   .env trỏ tới đường dẫn tuyệt đối của python3. Lần đầu cần mạng để tải
   khoảng 100 MB. Bạn có thể bỏ chọn Whisper để chỉ dùng mẫu có sẵn.

Nhạc nền cho video Affiliate
Vào Người bán → Sửa → Nhạc nền. Chọn nhạc có sẵn hoặc tải MP3/WAV
từ 1 giây đến 10 phút, tối đa 25 MB. Chỉ dùng nhạc bạn có quyền sử dụng.
Điều chỉnh âm lượng và bật tự giảm nhạc khi nói. Nhấn Lưu hồ sơ.
Khi tạo video mới, bạn có thể đổi nhạc riêng cho video đó.
Voice Cloning tùy chọn cần Python riêng có pip và mạng để tải mô hình lần đầu.
