# MouseHWheel — Công cụ tùy chỉnh lăn ngang chuột cho Windows

Ứng dụng Windows C++ Win32 gọn nhẹ (~280 KB, chạy trực tiếp không cần cài runtime, chạy nền ở khay hệ thống), hỗ trợ mọi chuột có con lăn ngang (UGREEN, Logitech, Razer, v.v.).

## Tải bản mới nhất

- Vào mục **[Releases (latest)](https://github.com/tba150990/MouseHWheel-Release/releases/tag/latest)** để tải `MouseHWheel-v1.0.0.exe`.
- Chạy trực tiếp `MouseHWheel-v1.0.0.exe` (có sẵn tính năng tự động kiểm tra và cập nhật phiên bản mới từ GitHub).

## Tính năng nổi bật

- **Bật / tắt toàn cục** & **tự khởi động cùng Windows**.
- **Độ nhạy mặc định (10% – 300%)** và **đảo chiều lăn ngang (Invert)**.
- **Engine cuộn ngang 4 tầng**:
  - **Trình duyệt / VS Code / UWP**: pass-through nguyên bản hoặc scale mượt.
  - **Microsoft Excel (2007–365)**:
    - Hover trên bảng tính: cuộn ngang bảng tính (`SmallScroll`).
    - Hover vào thanh tab Worksheet phía dưới hoặc giữ `Shift + Lăn ngang`: lăn ngang danh sách các sheet (`ScrollWorkbookTabs`).
  - **File Explorer & Win32 Scrollbar**: tự đo tốc độ pixel cho `WM_HSCROLL` / `CtrlNotifySink`.
  - **PDF & EDA/CAD (Altium, OrCAD, Allegro, KiCad, AutoCAD...)**: UI Automation & Atomic `Shift + Wheel` (không kẹt phím Shift, không gửi phím `0xE8`).
- **Tùy chỉnh riêng từng ứng dụng**: thêm từ `.exe`, chọn từ app đang chạy, hoặc nhập tên `.exe`; chọn chế độ `Auto / Native / WM_HSCROLL / Shift + Wheel / Excel COM / Off`, độ nhạy riêng và đảo chiều riêng.