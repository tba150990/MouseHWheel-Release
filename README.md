# MouseHWheel — Horizontal Mouse Wheel Customizer for Windows (EN / VI)

Lightweight standalone Windows C++ Win32 utility (~295 KB, zero runtime dependencies, runs in the system tray) supporting any mouse with a horizontal scroll wheel (UGREEN, Logitech, Razer, etc.).

Công cụ Windows C++ Win32 gọn nhẹ (~295 KB, chạy trực tiếp không cần cài runtime, chạy nền ở khay hệ thống), hỗ trợ mọi chuột có con lăn ngang (UGREEN, Logitech, Razer, v.v.).

---

## English

### Download
- Download the latest **`MouseHWheel-v1.0.6.exe`** from **[Releases (latest)](https://github.com/tba150990/MouseHWheel-Release/releases/tag/latest)**.
- Built-in auto-updater checks `tba150990/MouseHWheel-Release` and updates in place.
- **First-run SmartScreen note**: If Windows Defender SmartScreen shows "Windows protected your PC", click **More info** -> **Run anyway** (or right-click the .exe -> **Properties** -> check **Unblock**).

### Features
- **EN / VI Language Support** (defaults to **English** on first launch; switchable anytime).
- **Global Enable/Disable**, **Default Sensitivity (10% – 300%)**, **Default Invert**, **Start with Windows**.
- **`Ctrl + Horizontal Wheel`**: instant **2x speed boost**.
- **4-Tier Scroll Engine**:
  - **Browsers / VS Code / UWP**: Native pass-through or smooth DPI scaling.
  - **Microsoft Excel (2007–365)**:
    - Hover worksheet table: COM `SmallScroll`.
    - Hover bottom worksheet tab bar or hold `Shift + Horizontal Wheel`: COM `ScrollWorkbookTabs`.
    - Mice without a horizontal wheel: `Shift + Vertical Wheel` (worksheet tabs) / `Alt + Vertical Wheel` (table).
  - **File Explorer & Win32 Scrollbars**: pixel-calibrated `WM_HSCROLL` (`WS_HSCROLL`, `ScrollBar`, `CtrlNotifySink`).
  - **PDF & EDA/CAD (Altium, OrCAD, Allegro, KiCad, AutoCAD...)**: UI Automation & atomic `Shift + Wheel` (no stuck Shift, no `0xE8`).
- **Per-Application Rules**: Add from `.exe`, running apps, or process name; choose `Auto / Native / WM_HSCROLL / Shift + Wheel / Excel COM / Off`, custom sensitivity, and per-app invert.
- **About & Open License**: Displays author `@tba150990`, build version, build date, and MIT License.

---

## Tiếng Việt

### Tải bản mới nhất
- Tải **`MouseHWheel-v1.0.6.exe`** mới nhất tại **[Releases (latest)](https://github.com/tba150990/MouseHWheel-Release/releases/tag/latest)**.
- Tích hợp sẵn tính năng tự động kiểm tra và cập nhật phiên bản mới từ `tba150990/MouseHWheel-Release`.
- **Lưu ý lần chạy đầu (SmartScreen)**: Nếu Windows hiện bảng xanh "Windows protected your PC", bấm **More info** -> **Run anyway** (hoặc chuột phải vào file .exe -> **Properties** -> tích **Unblock**).

### Tính năng nổi bật
- **Hỗ trợ song ngữ EN / VI** (mặc định khởi động lần đầu là **English**, chuyển đổi trực tiếp trong Cài đặt).
- **Bật / tắt toàn cục**, **Độ nhạy mặc định (10% – 300%)**, **Đảo chiều mặc định (Invert)**, **Tự khởi động cùng Windows**.
- **Giữ `Ctrl + Lăn ngang`**: tăng gấp đôi (`2x`) tốc độ lăn tức thì.
- **Engine cuộn ngang 4 tầng**:
  - **Trình duyệt / VS Code / UWP**: pass-through nguyên bản hoặc scale mượt theo DPI.
  - **Microsoft Excel (2007–365)**:
    - Hover trên bảng tính: COM `SmallScroll` cuộn cột.
    - Hover vào thanh tab Worksheet phía dưới hoặc giữ `Shift + Lăn ngang`: COM `ScrollWorkbookTabs` lăn ngang danh sách sheet.
    - Chuột không có lăn ngang: giữ `Shift + Cuộn lên/xuống` (lăn tab Worksheet) / `Alt + Cuộn lên/xuống` (lăn ngang bảng tính).
  - **File Explorer & Win32 Scrollbar**: tự đo tốc độ pixel cho `WM_HSCROLL` (`WS_HSCROLL`, `ScrollBar`, `CtrlNotifySink`).
  - **PDF & EDA/CAD (Altium, OrCAD, Allegro, KiCad, AutoCAD...)**: UI Automation & Atomic `Shift + Wheel` (không kẹt phím Shift, không gửi phím `0xE8`).
- **Tùy chỉnh riêng từng ứng dụng**: thêm từ `.exe`, chọn từ app đang chạy hoặc nhập tên `.exe`; chọn chế độ `Auto / Native / WM_HSCROLL / Shift + Wheel / Excel COM / Off`, độ nhạy riêng và đảo chiều riêng.
- **About & Giấy phép nguồn mở**: hiển thị tác giả `@tba150990`, số phiên bản, ngày build và giấy phép MIT.

---

## License / Giấy phép
MIT License — see [LICENSE](LICENSE). Copyright © 2026 [@tba150990](https://github.com/tba150990).