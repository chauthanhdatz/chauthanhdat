# thanhdat_CMS
Hướng Dẫn Khởi Chạy Dự Án
Dự án này bao gồm hai phần chính: Backend (Server-side) và Frontend (Client-side). Dưới đây là các bước chi tiết để chạy dự án trên môi trường local.

1. Khởi chạy Backend
Backend của dự án được cấu hình để chạy dễ dàng thông qua IDE (như Visual Studio).

Các bước thực hiện:

Mở thư mục gốc của dự án hoặc file Solution (.sln) bằng Visual Studio.
Đợi IDE tải xong các thư viện (dependencies/NuGet packages).
Cài đặt project Backend làm Startup Project (nếu có nhiều project trong Solution).
Nhấn phím F5 (hoặc nút Start/▶ trên thanh công cụ) để build và chạy Backend ở chế độ Debug.
Cửa sổ terminal hoặc trình duyệt sẽ tự động mở ra (thường hiển thị trang Swagger API hoặc localhost với port tương ứng).
Lưu ý: Hãy đảm bảo rằng bạn đã cập nhật chuỗi kết nối cơ sở dữ liệu (Connection String) trong file appsettings.json (nếu có) trước khi chạy.

2. Khởi chạy Frontend
Frontend được xây dựng bằng ReactJS / Node.js. Bạn cần sử dụng terminal (Command Prompt, PowerShell, hoặc Terminal trong VS Code) để khởi chạy.

Các bước thực hiện:

Mở terminal và di chuyển (cd) vào thư mục chứa code Frontend (ví dụ: cms.frontend).
cd đường_dẫn_tới_thư_mục_frontend
