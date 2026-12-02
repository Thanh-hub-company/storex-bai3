# Bài tập 3: Tối ưu hóa biến môi trường và Custom Network

- Tách thông tin nhạy cảm (`DB_HOST`, `DB_USER`, `DB_PASS`) ra file `.env` (đã loại trừ khỏi Git bằng `.gitignore`) và cung cấp mẫu cấu hình tại `.env.example`.
- Xóa ánh xạ cổng `5432:5432` của service `postgres` để ngăn truy cập trực tiếp từ máy host.
- Tạo custom bridge network `storex-net` để cô lập giao tiếp nội bộ giữa `backend` và `postgres`.
