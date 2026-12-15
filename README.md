<div align="center">

<img src="assets/icons/vucad_logo.png" alt="VuCad 2027 Logo" width="84" />

# VuCad 2027 — Phần Mềm Vẽ Kỹ Thuật CAD 2D & 3D Hiệu Năng Cao

**Nhẹ, mượt trên GPU (`DirectX 12` / `Vulkan` / `OpenGL`) • Đọc & ghi trực tiếp `.dwg` (2000–2027) • Dựng khối 3D & Điêu khắc 3D Organic • Xuất In 3D (`.stl` / `.3mf` / `.obj`) • Tích hợp AI MCP • Song ngữ Việt / Anh**

[![Tải Về Windows x64](https://img.shields.io/badge/Tải%20Về%20Windows%20x64-Setup%20.exe-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/LaiDaiVuong/VuCad-App/releases/latest/download/VuCad-2027-Setup-x64.exe)
[![Tải Về Linux DEB](https://img.shields.io/badge/Tải%20Về%20Linux%20x64-Ubuntu%2FDebian%20.deb-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)](https://github.com/LaiDaiVuong/VuCad-App/releases/latest/download/vucad-2027_0.3.0_amd64.deb)
[![Tải Về Linux TAR.GZ](https://img.shields.io/badge/Tải%20Về%20Linux%20x64-Universal%20.tar.gz-FCC624?style=for-the-badge&logo=linux&logoColor=black)](https://github.com/LaiDaiVuong/VuCad-App/releases/latest/download/VuCad-2027-0.3.0-linux-x64.tar.gz)
[![Phiên Bản Mới Nhất](https://img.shields.io/badge/Phiên%20Bản-v0.3.0%20Releases-24292F?style=for-the-badge&logo=github)](https://github.com/LaiDaiVuong/VuCad-App/releases/latest)

</div>

---

### 🖼️ Giao Diện Phần Mềm (`v0.3.0`)

**Chế độ 3D Modeling (Dựng khối đặc, Booleans CSG, Shaded GPU & Gizmo 3 trục)**
![Giao diện VuCad 2027 - Chế độ 3D Modeling](GiaoDien/1.png)

**Chế độ 2D Drafting (Triển khai bản vẽ kỹ thuật, Layer, Dim & Hatch)**
![Giao diện VuCad 2027 - Chế độ 2D Drafting](GiaoDien/2.png)

**VuCad 2027** là phần mềm CAD **2D, 3D CAD & 3D Organic** đa nền tảng (**Windows 64-bit** & **Linux x86_64**), viết bằng **Rust** với tăng tốc phần cứng **GPU `wgpu`** (DirectX 12 trên Windows; Vulkan/OpenGL qua X11/Wayland trên Linux) và độ chính xác tọa độ kép **`f64`** — mang lại trải nghiệm pan/zoom, dựng hình 2D, thiết kế khối đặc 3D và điêu khắc khối hữu cơ mượt mà.

---

## 📥 Tải Về & Cài Đặt Nhanh (Windows & Linux)

| Hệ điều hành | Gói cài đặt | Tải trực tiếp (`v0.3.0`) |
| --- | --- | --- |
| **Windows 10 / 11 (x64)** | Bộ cài chuẩn (`Setup .exe`, ~8,5 MB) | [**VuCad-2027-Setup-x64.exe**](https://github.com/LaiDaiVuong/VuCad-App/releases/latest/download/VuCad-2027-Setup-x64.exe) |
| **Linux — Ubuntu / Debian / Mint (x64)** | Gói `.deb` (`amd64`, ~12,6 MB) | [**vucad-2027_0.3.0_amd64.deb**](https://github.com/LaiDaiVuong/VuCad-App/releases/latest/download/vucad-2027_0.3.0_amd64.deb) |
| **Linux — Fedora / Arch / Đa distro (x64)** | Gói `.tar.gz` kèm `install.sh` (~12,6 MB) | [**VuCad-2027-0.3.0-linux-x64.tar.gz**](https://github.com/LaiDaiVuong/VuCad-App/releases/latest/download/VuCad-2027-0.3.0-linux-x64.tar.gz) |

> Xem toàn bộ danh sách file tại trang [**Releases**](https://github.com/LaiDaiVuong/VuCad-App/releases/latest). Cả bộ cài Windows và Linux đều đóng gói sẵn **3 bộ Skill AI** (`vucad-drafting`, `vucad-3d-print-engineering`, `vucad-3d-organic`) tự động cài sang `~/.gemini/config/skills/`.

### Windows (10/11 64-bit)
1. Tải [**VuCad-2027-Setup-x64.exe**](https://github.com/LaiDaiVuong/VuCad-App/releases/latest/download/VuCad-2027-Setup-x64.exe) và chạy cài đặt (tùy chọn tạo biểu tượng Desktop và liên kết mở nhanh file **`.dwg` / `.dxf` / `.dwt`**).
   > **Lưu ý về Windows SmartScreen:** Do bộ cài đặt chưa gắn chứng chỉ ký số thương mại, nếu Windows hiển thị thông báo *"Windows protected your PC"*, hãy bấm **More info (Thông tin thêm)** → **Run anyway (Vẫn chạy)** để tiến hành cài đặt bình thường.
2. Mở **VuCad 2027** và bắt đầu vẽ hoặc mở trực tiếp bản vẽ `.dwg` / `.dxf` / `.stl` có sẵn.

### Linux (x86_64)
- **Ubuntu / Debian / Linux Mint (`.deb`)**:
  ```bash
  sudo apt install ./vucad-2027_0.3.0_amd64.deb
  ```
- **Fedora / Arch / Các distro Linux khác (`.tar.gz`)**:
  ```bash
  tar -xzf VuCad-2027-0.3.0-linux-x64.tar.gz
  cd VuCad-2027-0.3.0-linux-x64
  ./install.sh
  ```
  *(Chạy `./install.sh` để cài theo user vào `~/.local`, hoặc `sudo ./install.sh` để cài toàn hệ thống vào `/usr/local`; tự động thêm menu ứng dụng, nhận diện file `.dwg/.dxf/.dwt` và chép 3 bộ skill vào `~/.gemini/config/skills/`.)*

---

## ✨ Tính Năng Nổi Bật (`v0.3.0`)

- **📂 Tương Thích Cao Với AutoCAD & In 3D (`.dwg` / `.dxf` / `.dwt` / `.stl` / `.3mf` / `.obj`)**
  - Đọc và lưu trực tiếp file nhị phân **`.dwg`** từ phiên bản **2000 đến 2027 (`AC1015` → `AC1032`)**.
  - Hỗ trợ **`.dxf`**, mẫu bản vẽ **Acadiso (mm)**, template **`.dwt`**, xuất vector **`.svg`** và **`.pdf`**.
  - Nhập/xuất mô hình 3D **`.stl`**, xuất **`.3mf`** (chuẩn milimet cho máy in 3D) và **`.obj`**.
- **🧊 Chế Độ Dựng Hình 3D Modeling & Kiểm Tra Lưới In 3D (`CHECK3D`)**
  - Dựng khối cơ bản (`BOX`, `CYLINDER`, `CONE`, `SPHERE`, `WEDGE`, `TORUS`, `POLYSOLID`), `EXTRUDE`, `PRESSPULL`, `REVOLVE`, `SWEEP`, `LOFT`, `HELIX`, `THICKEN`.
  - Phép toán khối CSG (`UNION`, `SUBTRACT`, `INTERSECT`), `SLICE`, `SHELL`, `FILLETEDGE`, `CHAMFEREDGE`, `INTERFERE`, `SECTIONPLANE` và Gizmo di chuyển/xoay/tỷ lệ 3 trục.
  - Kiểm tra độ kín khối in 3D (`CHECK3D`: watertight, manifold, overhang, diện tích tiếp xúc bàn in).
- **🤖 Tích Hợp Trợ Lý AI (Google Antigravity + Local MCP Server)**
  - Ghim cửa sổ AI song song ngay trong giao diện với nút **AI** trên thanh tiêu đề (Windows); hỗ trợ **40 công cụ MCP** vẽ 2D, 3D CAD, điêu khắc **3D Organic** và kiểm tra xoay toàn bộ góc nhìn (`inspect_3d_views`) kèm **3 bộ skill** đi kèm sẵn trong bộ cài.
- **⚡ Hiệu Năng GPU Mượt Mà & Bắt Điểm Chính Xác**
  - Dựng hình trực tiếp bằng GPU (`DirectX 12` trên Windows; `Vulkan`/`OpenGL` trên Linux), hỗ trợ font tiếng Việt động chuẩn dấu trên Ubuntu/Linux, lưới vô hạn 2D/3D, nét đứt shader (`DASHED`, `CENTER`, `HIDDEN`, `DASHDOT`, ...), độ chính xác **`f64`** không rung giật trên bản vẽ tọa độ lớn.
  - Hệ thống **OSNAP** (`END`, `MID`, `CEN`, `QUA`, `INT`, `PER`, `NOD`), **OTrack**, Grip Editing, Dynamic Input, Ortho (`F8`), Polar (`F10`), Grid (`F7`), Snap (`F9`).
- **🛠️ Hệ Thống Lệnh CAD Quen Thuộc & Giao Diện Thuần Việt Tối Giản (`VIE / ENG`)**
  - Giao diện tiếng Việt tinh gọn (hiển thị tên tiếng Anh qua tooltip khi rê chuột), hỗ trợ chuyển nhanh `VIE / ENG`; đo bán kính (`DRA`) & đường kính (`DDI`) khi kéo ra mặc định có nét gạch ngang đặt chữ ở trên.
  - **Vẽ:** `L`, `PL`, `C`, `A`, `REC`, `POL`, `EL`, `H`, `XL`, `PO` (`POINT`).
  - **Hiệu chỉnh:** `M`, `CO`, `RO`, `MI`, `SC`, `O`, `TR`, `EX`, `F`, `CHA`, `BR`, `J`, `AR`, `E`, `X`, `MA`, `DIV`, `ME`.
  - **Ghi chú & Quản lý:** `T`, `MT`, `DLI`, `DAL`, `DAN`, `DRA`, `DDI`, `DCO`, `DBA`, `D`, `B`, `I`, `DDPT`, `LA`, `QSELECT`, `OP`, `OS`, `ZE`, `U`, `REDO`.

---

## 💻 Yêu Cầu Hệ Thống

- **Windows:** Windows 10 / Windows 11 (64-bit), GPU hỗ trợ **DirectX 12** (hầu hết GPU tích hợp Intel/AMD hoặc card rời).
- **Linux:** Nhân x86_64 (Ubuntu 20.04+ / Debian 11+ / Fedora / Arch...), X11 hoặc Wayland, GPU hỗ trợ **Vulkan** hoặc **OpenGL**.

---

## 👤 Tác Giả & Liên Hệ

**Lại Đại Vương** — [vuonglai.290501@gmail.com](mailto:vuonglai.290501@gmail.com)
