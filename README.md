<div align="center">

<img src="assets/icons/vucad_logo.png" alt="VuCad 2027 Logo" width="84" />

# VuCad 2027 — Phần Mềm Vẽ Kỹ Thuật CAD 2D & 3D Hiệu Năng Cao

**Nhẹ, mượt trên GPU DirectX 12 • Đọc & ghi trực tiếp `.dwg` (2000–2027) • Dựng khối 3D & Xuất In 3D (`.stl` / `.3mf` / `.obj`) • Tích hợp AI MCP • Song ngữ Việt / Anh**

[![Tải Về Windows x64](https://img.shields.io/badge/Tải%20Về%20Windows%20x64-VuCad%202027%20Setup-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/LaiDaiVuong/VuCad-App/releases/latest/download/VuCad-2027-Setup-x64.exe)
[![Phiên Bản Mới Nhất](https://img.shields.io/badge/Phiên%20Bản-v0.3.0%20Releases-24292F?style=for-the-badge&logo=github)](https://github.com/LaiDaiVuong/VuCad-App/releases/latest)

</div>

---

### 🖼️ Giao Diện Phần Mềm (`v0.3.0`)

**Chế độ 3D Modeling (Dựng khối đặc, Booleans CSG, Shaded GPU & Gizmo 3 trục)**
![Giao diện VuCad 2027 - Chế độ 3D Modeling](GiaoDien/1.png)

**Chế độ 2D Drafting (Triển khai bản vẽ kỹ thuật, Layer, Dim & Hatch)**
![Giao diện VuCad 2027 - Chế độ 2D Drafting](GiaoDien/2.png)

**VuCad 2027** là phần mềm CAD **2D & 3D** chạy native trên Windows, viết bằng **Rust** với tăng tốc phần cứng **GPU DirectX 12** và độ chính xác tọa độ kép **`f64`** — mang lại trải nghiệm pan/zoom, dựng hình 2D và thiết kế khối đặc 3D mượt mà.

---

## 📥 Tải Về & Cài Đặt (Windows 10/11 64-bit)

1. Bấm nút **[Tải Về Windows x64 (`VuCad-2027-Setup-x64.exe`)](https://github.com/LaiDaiVuong/VuCad-App/releases/latest/download/VuCad-2027-Setup-x64.exe)** *(hoặc vào trang [Releases](https://github.com/LaiDaiVuong/VuCad-App/releases/latest))*.
2. Chạy file cài đặt vừa tải (dung lượng ~8,4 MB), tùy chọn tạo biểu tượng Desktop và liên kết mở nhanh file **`.dwg` / `.dxf`**.
   > **Lưu ý về Windows SmartScreen:** Do bộ cài đặt chưa gắn chứng chỉ ký số thương mại, nếu Windows hiển thị thông báo *"Windows protected your PC"*, hãy bấm **More info (Thông tin thêm)** → **Run anyway (Vẫn chạy)** để tiến hành cài đặt bình thường.
3. Mở **VuCad 2027** và bắt đầu vẽ hoặc mở trực tiếp bản vẽ `.dwg` / `.dxf` / `.stl` có sẵn.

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
  - Ghim cửa sổ AI song song ngay trong giao diện với nút **AI** trên thanh tiêu đề; hỗ trợ 32 công cụ MCP vẽ 2D & 3D trực tiếp lên bản vẽ kèm bộ skill dựng hình đi kèm sẵn trong bộ cài.
- **⚡ Hiệu Năng GPU DirectX 12 Mượt Mà & Bắt Điểm Chính Xác**
  - Dựng hình trực tiếp bằng GPU, lưới vô hạn 2D/3D, nét đứt shader (`DASHED`, `CENTER`, `HIDDEN`, `DASHDOT`, ...), độ chính xác **`f64`** không rung giật trên bản vẽ tọa độ lớn.
  - Hệ thống **OSNAP** (`END`, `MID`, `CEN`, `QUA`, `INT`, `PER`, `NOD`), **OTrack**, Grip Editing, Dynamic Input, Ortho (`F8`), Polar (`F10`), Grid (`F7`), Snap (`F9`).
- **🛠️ Hệ Thống Lệnh CAD Quen Thuộc & Giao Diện Song Ngữ `VIE / ENG`**
  - **Vẽ:** `L`, `PL`, `C`, `A`, `REC`, `POL`, `EL`, `H`, `XL`, `PO` (`POINT`).
  - **Hiệu chỉnh:** `M`, `CO`, `RO`, `MI`, `SC`, `O`, `TR`, `EX`, `F`, `CHA`, `BR`, `J`, `AR`, `E`, `X`, `MA`, `DIV`, `ME`.
  - **Ghi chú & Quản lý:** `T`, `MT`, `DLI`, `DAL`, `DAN`, `DRA`, `DDI`, `DCO`, `DBA`, `D`, `B`, `I`, `DDPT`, `LA`, `QSELECT`, `OP`, `OS`, `ZE`, `U`, `REDO`.

---

## 💻 Yêu Cầu Hệ Thống

- **Hệ điều hành:** Windows 10 / Windows 11 (64-bit)
- **Đồ họa:** GPU hỗ trợ **DirectX 12** (tích hợp trên hầu hết CPU Intel/AMD hiện đại hoặc card rời)

---

## 👤 Tác Giả & Liên Hệ

**Lại Đại Vương** — [vuonglai.290501@gmail.com](mailto:vuonglai.290501@gmail.com)
