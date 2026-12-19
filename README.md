<div align="center">

<img src="assets/icons/vucad_logo.png" alt="VuCad 2027 Logo" width="84" />

# VuCad 2027 — Phần Mềm CAD 2D & 3D Hiệu Năng Cao Bằng Rust

**Đọc & ghi trực tiếp bản vẽ AutoCAD `.dwg` (2000–2027) • Dựng khối 3D & Điêu khắc 3D Organic • Xuất In 3D (`.stl`/`.3mf`/`.obj`) • Tăng tốc GPU (`DirectX 12` / `Vulkan` / `OpenGL`) • Trợ lý AI MCP • Song ngữ Việt / Anh**

[![Download Windows x64](https://img.shields.io/badge/Tải%20Về%20Windows%20x64-Setup%20.exe-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/LaiDaiVuong/VuCad-App/releases/latest/download/VuCad-2027-Setup-x64.exe)
[![Download Linux DEB](https://img.shields.io/badge/Tải%20Về%20Linux%20x64-Ubuntu%2FDebian%20.deb-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)](https://github.com/LaiDaiVuong/VuCad-App/releases/latest/download/vucad-2027_0.5.3_amd64.deb)
[![Download Linux TAR.GZ](https://img.shields.io/badge/Tải%20Về%20Linux%20x64-Universal%20.tar.gz-FCC624?style=for-the-badge&logo=linux&logoColor=black)](https://github.com/LaiDaiVuong/VuCad-App/releases/latest/download/VuCad-2027-0.5.3-linux-x64.tar.gz)
[![GitHub Releases](https://img.shields.io/badge/Phiên%20Bản-v0.5.3%20Releases-24292F?style=for-the-badge&logo=github)](https://github.com/LaiDaiVuong/VuCad-App/releases/latest)

</div>

---

### 🖼️ Giao Diện Phần Mềm (`v0.5.3`)

**Chế độ 3D Organic (Điêu khắc, Tô màu, Vật liệu PBR, Vải/Áo quần & Khớp In 3D)**
![Giao diện VuCad 2027 - Chế độ 3D Organic](GiaoDien/3.jpg)

**Chế độ 3D Modeling (Dựng khối đặc, Booleans CSG, Shaded GPU & Gizmo 3 trục)**
![Giao diện VuCad 2027 - Chế độ 3D Modeling](GiaoDien/1.png)

**Chế độ 2D Drafting (Triển khai bản vẽ kỹ thuật, Layer, Dim & Hatch)**
![Giao diện VuCad 2027 - Chế độ 2D Drafting](GiaoDien/2.png)

**VuCad 2027** là phần mềm vẽ kỹ thuật **2D, 3D CAD & 3D Organic** đa nền tảng (**Windows 64-bit** & **Linux x86_64**) được viết 100% bằng **Rust**, sử dụng tăng tốc đồ họa GPU **`wgpu`** (DirectX 12 trên Windows; Vulkan/OpenGL qua X11/Wayland trên Linux), giao diện Dark Theme chuẩn CAD (hỗ trợ song ngữ **Tiếng Việt / Tiếng Anh**), đọc & lưu trực tiếp định dạng nhị phân **DWG (`AC1015` → `AC1032` / AutoCAD 2000–2027)**, **DXF**, **DWT**, xuất **SVG**, **PDF**, **STL**, **3MF** và **OBJ**.

---

## 📥 Tải Về & Cài Đặt Nhanh (Windows & Linux)

| Hệ điều hành | Gói cài đặt | Tải trực tiếp (`v0.5.3`) |
| --- | --- | --- |
| **Windows 10/11 (x64)** | Bộ cài chuẩn (`Setup .exe`) | [**VuCad-2027-Setup-x64.exe**](https://github.com/LaiDaiVuong/VuCad-App/releases/latest/download/VuCad-2027-Setup-x64.exe) |
| **Linux — Ubuntu / Debian / Mint (x64)** | Gói `.deb` (`amd64`) | [**vucad-2027_0.5.3_amd64.deb**](https://github.com/LaiDaiVuong/VuCad-App/releases/latest/download/vucad-2027_0.5.3_amd64.deb) |
| **Linux — Fedora / Arch / Đa distro (x64)** | Gói `.tar.gz` kèm `install.sh` | [**VuCad-2027-0.5.3-linux-x64.tar.gz**](https://github.com/LaiDaiVuong/VuCad-App/releases/latest/download/VuCad-2027-0.5.3-linux-x64.tar.gz) |

> Xem toàn bộ danh sách file tại trang [**GitHub Releases**](https://github.com/LaiDaiVuong/VuCad-App/releases/latest). Cả bộ cài Windows và Linux đều đã tích hợp sẵn **3 bộ Skill AI** (`vucad-drafting`, `vucad-3d-print-engineering`, `vucad-3d-organic`) tự động cài vào `~/.gemini/config/skills/`.

### Cài đặt trên Windows (64-bit)
1. Tải [**VuCad-2027-Setup-x64.exe**](https://github.com/LaiDaiVuong/VuCad-App/releases/latest/download/VuCad-2027-Setup-x64.exe) và mở để cài đặt (tùy chọn tạo biểu tượng Desktop và liên kết tự động mở file **`.dwg` / `.dxf` / `.dwt`**).
   > **Lưu ý khi Windows SmartScreen cảnh báo:** Vì bộ cài đặt chưa ký chứng chỉ thương mại, nếu Windows hiện hộp thoại *"Windows protected your PC"*, bạn bấm **More info (Thông tin thêm)** → **Run anyway (Vẫn chạy)** để tiếp tục cài đặt.
2. Mở **VuCad 2027** và bắt đầu vẽ hoặc mở trực tiếp bản vẽ `.dwg` / `.dxf` có sẵn.

### Cài đặt trên Linux (x86_64)
- **Ubuntu / Debian / Linux Mint (`.deb`)**:
  ```bash
  sudo apt install ./vucad-2027_0.5.3_amd64.deb
  ```
- **Fedora / Arch / Các distro Linux khác (`.tar.gz`)**:
  ```bash
  tar -xzf VuCad-2027-0.5.3-linux-x64.tar.gz
  cd VuCad-2027-0.5.3-linux-x64
  ./install.sh
  ```
  *(Cài theo user hiện tại vào `~/.local`, hoặc chạy `sudo ./install.sh` để cài toàn hệ thống vào `/usr/local`; tự động thêm menu ứng dụng, nhận diện file `.dwg/.dxf/.dwt` và đồng bộ skill sang `~/.gemini/config/skills/`.)*

---

## ✨ Tính Năng Nổi Bật (`v0.5.3`)

- **Nâng cấp 3D Organic Chân Thực, Vải/Áo Quần & Tô Màu (`v0.5.3`)**:
  - **Lõi sửa lưới chuẩn xác & chống nứt/mẻ/dị tật**: tự động vá lỗ biên, cắt mặt non-manifold, kẹp gai nhọn (`REPAIR3D`), chia lưới cục bộ theo vùng (`subdivide_region_3d`), và bảo vệ chống lật mặt khi điêu khắc/tạo vân.
  - **Công cụ Vải, Áo quần & Chi tiết tinh vi**: tách lớp áo ôm thân kín khối (`create_garment_shell`), nếp gấp & nếp rủ vải bất đối xứng (`apply_cloth_folds`), đường chỉ may 3D (`add_stitch_seam_3d`), vân dệt/len/da thuộc (`FabricWeave`, `KnitRib`, `LeatherGrain`).
  - **Công cụ Tô màu & Vật liệu trên Thanh công cụ**: Cọ tô màu bề mặt (`PAINT`), bảng 16+ vật liệu PBR (`MAT`: Vải, Lụa, Da, Denim, Kim loại, Da sinh học...) và hỗ trợ Vertex Polypaint.
  - **Tự động cập nhật ngầm**: tự kiểm tra và tải bản mới trong nền; khi tải xong hiện nút **Restart cập nhật** ở góc trên bên trái để đóng app, cài ngầm không hiện cửa sổ và tự mở lại.

- **Đồ họa GPU tốc độ cao (`vucad-render`)**:
  - Render toàn bộ bản vẽ bằng shader WGSL tùy biến trên DirectX 12 (`wgpu`), bộ đệm đỉnh GPU lưu giữ liên tục (chỉ cập nhật khi bản vẽ thay đổi).
  - Hệ tọa độ chính xác kép **`f64`** kết hợp kỹ thuật **Relative-to-Eye (RTE)** — không rung giật ngay cả trên bản vẽ hạ tầng tọa độ lớn (VN-2000).
  - Lưới tọa độ vô hạn trên GPU, hiển thị nét đứt (`DASHED`, `CENTER`, `HIDDEN`, `DASHDOT`, ...) trực tiếp trong fragment shader.
- **Đọc & Lưu file AutoCAD (`vucad-io`)**:
  - Giải mã và lưu file **`.dwg`** chuẩn nhị phân từ AutoCAD 2000 đến **AutoCAD 2018–2027 (`AC1032`)**.
  - Đọc/ghi **`.dxf`**, hỗ trợ mẫu bản vẽ **Acadiso (mm)** và lưu/mở template **`.dwt`**, xuất vector **`.svg`** và **`.pdf`**.
- **Giao diện trực quan chuẩn CAD (`vucad-ui`)**:
  - Bảng màu Dark Theme độ tương phản cao (độc lập với chế độ Sáng/Tối của Windows), Quick Access Toolbar, Ribbon phân nhóm (`Trang chủ`, `Chèn`, `Ghi chú`, `Tham số`, `Hiển thị`, `Quản lý`, `Xuất bản & In`, ...).
  - Hỗ trợ **Tiếng Việt** mặc định và chuyển nhanh sang **English** (`VIE / ENG`).
  - Document Tabs (`Start`, mở nhiều bản vẽ cùng lúc), ViewCube, Navigation Bar, UCS Icon tại gốc tọa độ, Dynamic Input ngay cạnh con trỏ, Floating Command Line có gợi ý autocomplete, Bảng Thuộc tính (`Ctrl+1`), Quản lý Lớp (`LA`), Quản lý DimStyle (`D`), Status Bar.
- **Hệ thống lệnh & Bắt điểm (`vucad-commands` + `vucad-core`)**:
  - Chỉ mục không gian **R*-Tree** cho chọn đối tượng (Click, Window xanh dương, Crossing xanh lá), Grip Editing kéo điểm xanh trực tiếp, và truy bắt điểm **OSNAP / OTrack** (`END`, `MID`, `CEN`, `QUA`, `INT`, `PER`, `NOD`).
  - Hỗ trợ nhập tọa độ (`x,y`, `@dx,dy`, `dist<góc`), Ortho (`F8`), Polar (`F10`), Grid (`F7`), Snap (`F9`).
  - Bộ lệnh phong phú chuẩn AutoCAD:
    - **Vẽ:** `L`, `PL`, `C` (`2P`/`3P`/`Ttr`), `A`, `REC`, `POL`, `EL`, `H`, `XL`, `PO` (`POINT`)
    - **Hiệu chỉnh:** `M`, `CO`, `RO`, `MI`, `SC`, `O`, `TR`, `EX`, `F`, `CHA`, `BR`, `J`, `AR`, `E`, `X`, `MA`, `DIV`, `ME`
    - **Ghi chú & Kích thước:** `T`, `MT`, `DLI`, `DAL`, `DAN`, `DRA`, `DDI`, `DCO`, `DBA`, `D`, `B`, `I`, `DDPT`
    - **Quản lý & Chọn lọc:** `LA`, `LAYFRZ`, `LAYLCK`, `LAYMCUR`, `LAYMCH`, `LAYUNISO`, `LAYTHW`, `LAYULK`, `QSELECT`, `OP`, `OS`, `DI`, `AA`, `ZE`, `U`, `REDO`

---

## 🧱 Kiến Trúc Cargo Workspace

- `crates/vucad-core`: Nhân CAD 2D (`f64`), Entity, Layer, ACI 256 màu, R*-Tree, OSNAP, SHX fonts, Undo/Redo.
- `crates/vucad-io`: Bộ đọc/ghi nhị phân DWG/DXF (`acadrust`), xuất SVG và PDF.
- `crates/vucad-render`: Engine GPU `wgpu` (WGSL Grid + Line shaders) và lớp phủ HUD.
- `crates/vucad-commands`: Máy trạng thái lệnh CAD tương thích cú pháp AutoCAD.
- `crates/vucad-ui`: Giao diện Dark Theme song ngữ Việt/Anh (`egui` + `eframe`).
- `crates/vucad-app`: Điểm khởi chạy desktop native trên Windows (`vucad.exe`) & Linux (`vucad`).
- `installer/`: Kịch bản đóng gói cho cả Windows (`installer/inno/vucad.iss` & `installer/build_installer.ps1`), Linux (`installer/linux/`) và build gộp đa nền tảng (`installer/build_all_installers.ps1`).

---

## 🛠️ Build Từ Mã Nguồn (Dành Cho Lập Trình Viên)

```powershell
# Chạy chế độ phát triển
cargo run --bin vucad

# Chạy toàn bộ unit & integration tests
cargo test --workspace

# Build bản phát hành tối ưu & đóng gói bộ cài Windows (.exe)
.\installer\build_installer.ps1

# Build & đóng gói đủ cho cả Windows (.exe) và Linux (.deb + .tar.gz)
.\installer\build_all_installers.ps1
```

---

## 👤 Tác Giả

**Lại Đại Vương** — [vuonglai.290501@gmail.com](mailto:vuonglai.290501@gmail.com)
