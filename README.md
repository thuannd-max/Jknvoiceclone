# JKN VOICE STUDIO

Ứng dụng tạo giọng và voice cloning local cho Windows x64. Đây là kho phát hành bộ cài; mã nguồn và công cụ cấp key được giữ riêng.

[Tải bộ cài mới nhất](https://github.com/thuannd-max/Jknvoiceclone/releases/latest)

## Cài đặt và cập nhật

- **Máy mới:** tải file `Lite.exe`. Không cần cài Python riêng. Sau kích hoạt, chọn model có sẵn hoặc chủ động tải khoảng 4,89 GB model.
- **Máy đã cài:** tải `Update.exe`, đóng app và chọn đúng thư mục đang cài. Model, kích hoạt và dữ liệu được giữ lại.
- **Từ bản 1.4.1:** trong app chọn **Bản quyền & Cập nhật → Kiểm tra bản mới → Tải cập nhật → Cài bản cập nhật**. Bản cũ cần cài Update 1.4.1 một lần để kết nối kênh GitHub.

Tải bộ cài trong **Releases**, không dùng mục Source code để cài app. Windows 10/11 x64, khuyến nghị RAM 16 GB. Bộ cài CPU, không kèm CUDA. Tạo giọng và Whisper chạy offline sau thiết lập; Google Docs và cập nhật cần Internet.

## Kích hoạt

Khách có key: dán vào **Tôi đã có key**. Chưa có key: dùng nút gửi yêu cầu tới **thuannd@atomisystems.com** trong app. Key ngắn cần dịch vụ kích hoạt của nhà phát hành; mã đã cấp theo máy dùng offline.

## Kiểm tra bản tải

Ứng dụng xác minh chữ ký JKN của thông tin cập nhật và SHA256 của bộ cài. `SHA256SUMS.txt` đi kèm mỗi bản phát hành. Hiện chưa có chứng thư Authenticode cho EXE.

Bản thử nghiệm cá nhân. Model OmniVoice có điều kiện phi thương mại; tokenizer có giấy phép riêng. Tách tải model không thay thế quyền thương mại. Các giấy phép thư viện nằm trong THIRD_PARTY của bản cài.
