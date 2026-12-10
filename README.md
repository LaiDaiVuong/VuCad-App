<div align="center">

<img src="assets/icons/vucad_logo.png" alt="VuCad 2027 Logo" width="84" />

# VuCad 2027 — Phần Mềm Vẽ Kỹ Thuật CAD 2D Hiệu Năng Cao

**Nhẹ, mượt trên GPU DirectX 12 • Đọc & ghi trực tiếp file AutoCAD `.dwg` (2000–2027) • Giao diện song ngữ Việt / Anh**

[![Tải Về Windows x64](https://img.shields.io/badge/Tải%20Về%20Windows%20x64-VuCad%202027%20Setup-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/LaiDaiVuong/VuCad-App/releases/latest/download/VuCad-2027-Setup-x64.exe)
[![Phiên Bản Mới Nhất](https://img.shields.io/badge/Phiên%20Bản-v0.1.0%20Releases-24292F?style=for-the-badge&logo=github)](https://github.com/LaiDaiVuong/VuCad-App/releases/latest)

</div>

---

![Giao diện VuCad 2027](GiaoDien.jpg)

**VuCad 2027** là phần mềm CAD 2D chạy native trên Windows, sử dụng tăng tốc phần cứng **GPU DirectX 12** với độ chính xác tọa độ kép **`f64`** — mang lại trải nghiệm pan/zoom mượt mà ngay cả trên các bản vẽ kỹ thuật, kiến trúc, cơ khí hay hạ tầng tọa độ lớn (VN-2000).

---

## 📥 Tải Về & Cài Đặt (Windows 10/11 64-bit)

1. Bấm nút **[Tải Về Windows x64 (`VuCad-2027-Setup-x64.exe`)](https://github.com/LaiDaiVuong/VuCad-App/releases/latest/download/VuCad-2027-Setup-x64.exe)** *(hoặc vào trang [Releases](https://github.com/LaiDaiVuong/VuCad-App/releases/latest))*.
2. Chạy file cài đặt vừa tải (dung lượng ~7,8 MB), tùy chọn tạo biểu tượng Desktop và liên kết mở nhanh file **`.dwg` / `.dxf`**.
   > **Lưu ý về Windows SmartScreen:** Do bộ cài đặt chưa gắn chứng chỉ ký số thương mại, nếu Windows hiển thị thông báo *"Windows protected your PC"*, hãy bấm **More info (Thông tin thêm)** → **Run anyway (Vẫn chạy)** để tiến hành cài đặt bình thường.
3. Mở **VuCad 2027** và bắt đầu vẽ ngay hoặc mở trực tiếp bản vẽ `.dwg` / `.dxf` có sẵn.

---

## ✨ Tính Năng Nổi Bật

- **📂 Tương Thích Cao Với AutoCAD (`.dwg` / `.dxf` / `.dwt`)**
  - Đọc và lưu trực tiếp file nhị phân **`.dwg`** từ phiên bản **2000 đến 2027 (`AC1015` → `AC1032`)**.
  - Hỗ trợ đọc/ghi **`.dxf`**, mẫu bản vẽ chuẩn **Acadiso (mm)**, lưu và mở lại template **`.dwt`**, xuất file vector **`.svg`** và **`.pdf`**.
- **⚡ Hiệu Năng GPU DirectX 12 Mượt Mà**
  - Dựng hình trực tiếp bằng GPU, hỗ trợ lưới tọa độ vô hạn và các kiểu nét đứt kỹ thuật (`DASHED`, `CENTER`, `HIDDEN`, `DASHDOT`, ...).
  - Độ chính xác **`f64`** giúp bản vẽ tọa độ lớn không bị rung hay sai lệch khi phóng to/thu nhỏ.
- **🧲 Bắt Điểm Chính Xác & Thao Tác Trực Quan**
  - Hệ thống **OSNAP** (`END`, `MID`, `CEN`, `QUA`, `INT`, `PER`, `NOD`), **OTrack**, Grip Editing kéo chỉnh trực tiếp điểm nút và quét chọn Window / Crossing.
  - Hỗ trợ nhập tọa độ (`x,y`, `@dx,dy`, `dist<góc`), Dynamic Input ngay tại con trỏ chuột, Ortho (`F8`), Polar (`F10`), Grid (`F7`), Snap (`F9`).
- **🛠️ Hệ Thống Lệnh CAD Quen Thuộc**
  - **Vẽ hình:** `L`, `PL`, `C` (`2P`/`3P`/`Ttr`), `A`, `REC` (nhập chiều ngang/Tab sang chiều dọc/`@x,y`), `POL` (nội tiếp/ngoại tiếp/cạnh), `EL`, `H` (tô vật liệu với nhiều mẫu Hatch & bảng tùy chỉnh riêng), `XL`, `PO` (`POINT`).
  - **Hiệu chỉnh:** `M`, `CO`, `RO`, `MI`, `SC`, `O`, `TR`, `EX`, `F` (`Radius`/`Polyline`/`Trim`), `CHA`, `BR`, `J`, `AR` (`Path`/`Rect`/`Polar`), `E`, `X`, `MA`, `DIV` (`DIVIDE`), `ME` (`MEASURE`).
  - **Ghi chú & Kích thước:** `T`, `MT` (nhập trực tiếp trên bản vẽ), `DLI`, `DAL`, `DAN`, `DRA`, `DDI`, `DCO`, `DBA`, `D` (quản lý DimStyle), `B` / `I` (tạo & chèn Block), `DDPT` (`DDPTYPE`).
  - **Quản lý Layer & Tiện ích:** `LA`, `LAYFRZ`, `LAYLCK`, `LAYMCUR`, `LAYMCH`, `LAYUNISO`, `LAYTHW`, `LAYULK`, `QSELECT`, `OP` (`OPTIONS`), `OS`, `DI`, `AA`, `ZE`, `U`, `REDO`.
- **🎨 Giao Diện Tối Chuẩn CAD — Song Ngữ `VIE / ENG`**
  - Ribbon trực quan, thanh lệnh nổi có gợi ý tự động, Bảng Thuộc Tính (`Ctrl+1`), tự động khóa nền tối độ tương phản cao trên cả Windows Dark Mode và Light Mode.

---

## 💻 Yêu Cầu Hệ Thống

- **Hệ điều hành:** Windows 10 / Windows 11 (64-bit)
- **Đồ họa:** GPU hỗ trợ **DirectX 12** (tích hợp trên hầu hết CPU Intel/AMD hiện đại hoặc card rời)

---

## 👤 Tác Giả & Liên Hệ

**Lại Đại Vương** — [vuonglai.290501@gmail.com](mailto:vuonglai.290501@gmail.com)
