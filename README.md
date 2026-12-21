<div align="center">

<img src="assets/icons/vucad_logo.png" alt="VuCad 2027 Logo" width="84" />

# VuCad 2027 — Phần Mềm CAD 2D & 3D Hiệu Năng Cao Bằng Rust

**Đọc & ghi trực tiếp bản vẽ AutoCAD `.dwg` (2000–2027) • Dựng khối 3D & Điêu khắc 3D Organic • Xuất In 3D (`.stl`/`.3mf`/`.obj`) • Tăng tốc GPU (`DirectX 12` / `Vulkan` / `OpenGL`) • Trợ lý AI MCP • Song ngữ Việt / Anh**

[![Download Windows x64](https://img.shields.io/badge/Tải%20Về%20Windows%20x64-Setup%20.exe-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/LaiDaiVuong/VuCad-App/releases/latest/download/VuCad-2027-Setup-x64.exe)
[![Download Linux DEB](https://img.shields.io/badge/Tải%20Về%20Linux%20x64-Ubuntu%2FDebian%20.deb-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)](https://github.com/LaiDaiVuong/VuCad-App/releases/latest/download/vucad-2027_0.5.4_amd64.deb)
[![Download Linux TAR.GZ](https://img.shields.io/badge/Tải%20Về%20Linux%20x64-Universal%20.tar.gz-FCC624?style=for-the-badge&logo=linux&logoColor=black)](https://github.com/LaiDaiVuong/VuCad-App/releases/latest/download/VuCad-2027-0.5.4-linux-x64.tar.gz)
[![GitHub Releases](https://img.shields.io/badge/Phiên%20Bản-v0.5.4%20Releases-24292F?style=for-the-badge&logo=github)](https://github.com/LaiDaiVuong/VuCad-App/releases/latest)

</div>

---

### 🖼️ Giao Diện Phần Mềm (`v0.5.4`)

**Chế độ 3D Organic (Điêu khắc, Tô màu, Vật liệu PBR, Vải/Áo quần & Khớp In 3D)**
![Giao diện VuCad 2027 - Chế độ 3D Organic](GiaoDien/3.jpg)

**Chế độ 3D Modeling (Dựng khối đặc, Booleans CSG, Shaded GPU & Gizmo 3 trục)**
![Giao diện VuCad 2027 - Chế độ 3D Modeling](GiaoDien/1.png)

**Chế độ 2D Drafting (Triển khai bản vẽ kỹ thuật, Layer, Dim & Hatch)**
![Giao diện VuCad 2027 - Chế độ 2D Drafting](GiaoDien/2.png)

**VuCad 2027** là phần mềm vẽ kỹ thuật **2D, 3D CAD & 3D Organic** đa nền tảng (**Windows 64-bit** & **Linux x86_64**) được viết 100% bằng **Rust**, sử dụng tăng tốc đồ họa GPU **`wgpu`** (DirectX 12 trên Windows; Vulkan/OpenGL qua X11/Wayland trên Linux), giao diện Dark Theme chuẩn CAD (hỗ trợ song ngữ **Tiếng Việt / Tiếng Anh**), đọc & lưu trực tiếp định dạng nhị phân **DWG (`AC1015` → `AC1032` / AutoCAD 2000–2027)**, **DXF**, **DWT**, xuất **SVG**, **PDF**, **STL**, **3MF** và **OBJ**.

---

## 📥 Tải Về & Cài Đặt Nhanh (Windows & Linux)

| Hệ điều hành | Gói cài đặt | Tải trực tiếp (`v0.5.4`) |
| --- | --- | --- |
| **Windows 10/11 (x64)** | Bộ cài chuẩn (`Setup .exe`) | [**VuCad-2027-Setup-x64.exe**](https://github.com/LaiDaiVuong/VuCad-App/releases/latest/download/VuCad-2027-Setup-x64.exe) |
| **Linux — Ubuntu / Debian / Mint (x64)** | Gói `.deb` (`amd64`) | [**vucad-2027_0.5.4_amd64.deb**](https://github.com/LaiDaiVuong/VuCad-App/releases/latest/download/vucad-2027_0.5.4_amd64.deb) |
| **Linux — Fedora / Arch / Đa distro (x64)** | Gói `.tar.gz` kèm `install.sh` | [**VuCad-2027-0.5.4-linux-x64.tar.gz**](https://github.com/LaiDaiVuong/VuCad-App/releases/latest/download/VuCad-2027-0.5.4-linux-x64.tar.gz) |

> Xem toàn bộ danh sách file tại trang [**GitHub Releases**](https://github.com/LaiDaiVuong/VuCad-App/releases/latest). Cả bộ cài Windows và Linux đều đã tích hợp sẵn **3 bộ Skill AI** (`vucad-drafting`, `vucad-3d-print-engineering`, `vucad-3d-organic`) tự động cài vào `~/.gemini/config/skills/`.

### Cài đặt trên Windows (64-bit)
1. Tải [**VuCad-2027-Setup-x64.exe**](https://github.com/LaiDaiVuong/VuCad-App/releases/latest/download/VuCad-2027-Setup-x64.exe) và mở để cài đặt (tùy chọn tạo biểu tượng Desktop và liên kết tự động mở file **`.dwg` / `.dxf` / `.dwt`**).
   > **Lưu ý khi Windows SmartScreen cảnh báo:** Vì bộ cài đặt chưa ký chứng chỉ thương mại, nếu Windows hiện hộp thoại *"Windows protected your PC"*, bạn bấm **More info (Thông tin thêm)** → **Run anyway (Vẫn chạy)** để tiếp tục cài đặt.
2. Mở **VuCad 2027** và bắt đầu vẽ hoặc mở trực tiếp bản vẽ `.dwg` / `.dxf` có sẵn.

### Cài đặt trên Linux (x86_64)
- **Ubuntu / Debian / Linux Mint (`.deb`)**:
  ```bash
  sudo apt install ./vucad-2027_0.5.4_amd64.deb
  ```
- **Fedora / Arch / Các distro Linux khác (`.tar.gz`)**:
  ```bash
  tar -xzf VuCad-2027-0.5.4-linux-x64.tar.gz
  cd VuCad-2027-0.5.4-linux-x64
  ./install.sh
  ```
  *(Cài theo user hiện tại vào `~/.local`, hoặc chạy `sudo ./install.sh` để cài toàn hệ thống vào `/usr/local`; tự động thêm menu ứng dụng, nhận diện file `.dwg/.dxf/.dwt` và đồng bộ skill sang `~/.gemini/config/skills/`.)*

---

## ✨ Tính Năng Nổi Bật (`v0.5.4`)

- **Tương Thích Hiển Thị Chuẩn Bản Gốc AutoCAD DWG / DXF (`v0.5.4`)**:
  - **Tự động giải mã tiếng Việt cũ sang Unicode UTF-8**: nhận diện chính xác bảng mã **TCVN3 / ABC** (`.VnArial`, `.VnTime`, `.VnTimeH` in hoa, `vnsimli.shx`...) và **VNI-Windows** (`VNI-Times`, `VNI-Helve`...) từ cả `TextStyle` lẫn thẻ font nội tuyến `{\f...;}` trong `MTEXT`, bảo toàn ký hiệu kỹ thuật `%%c` (Ø), `%%d` (°), `%%p` (±).
  - **Giữ nguyên bố cục chữ, kích thước & mẫu Hatch gốc**: hỗ trợ căn lề 9 điểm cho `TEXT` & `MTEXT`, chữ căng 2 điểm (`Aligned` / `Fit`), dựng chính xác 100% đường mẫu `HatchPatternLine` nhúng trong file DWG/DXF (khử sai số số thực trên tọa độ lớn VN-2000), tô màu `Gradient`, nội suy mượt biên cong `Spline`, đồng bộ chu kỳ nét đứt `LTYPE` & `BYBLOCK`, và kết xuất nguyên bản khối kích thước `*D...` do AutoCAD tạo sẵn.
  - **Hỗ trợ đầy đủ đối tượng phức hợp & Khối động**: đọc toàn bộ thuộc tính khung tên `ATTRIB` (kể cả `MTEXT` nhúng), mảng khối `MINSERT`, lọc đối tượng ẩn của Dynamic Block (`invisible`), hỗ trợ `ACAD_TABLE`, `MLEADER`, `LEADER`, tường kép `MLINE`, vùng che `WIPEOUT`, `PolyfaceMesh`, `PolygonMesh` và `HELIX`.

- **3D Organic Chân Thực, Vải/Áo Quần, Tô Màu & Bộ Icon 3D Riêng Biệt**:
  - **Lõi sửa lưới chuẩn xác & chống nứt/mẻ/dị tật**: tự động vá lỗ biên, cắt mặt non-manifold, kẹp gai nhọn (`REPAIR3D`), chia lưới cục bộ theo vùng (`subdivide_region_3d`), và bảo vệ chống lật mặt khi điêu khắc/tạo vân.
  - **Công cụ Vải, Áo quần & Chi tiết tinh vi**: tách lớp áo ôm thân kín khối (`create_garment_shell`), nếp gấp & nếp rủ vải bất đối xứng (`apply_cloth_folds`), đường chỉ may 3D (`add_stitch_seam_3d`), vân dệt/len/da thuộc (`FabricWeave`, `KnitRib`, `LeatherGrain`).
  - **Công cụ Tô màu, Vật liệu PBR & 22 Icon 3D chuyên biệt**: Cọ tô màu bề mặt (`PAINT` / Vertex Polypaint), bảng 16+ vật liệu PBR (`MAT`) và hệ thống biểu tượng công cụ 3D trực quan không trùng lặp.
  - **Tự động cập nhật ngầm**: tự kiểm tra và tải bản mới trong nền; khi tải xong hiện nút **Restart cập nhật** ở góc trên bên trái để đóng app, cài ngầm không hiện cửa sổ và tự mở lại.

- **Đồ họa GPU tốc độ cao (`vucad-render`)**:
  - Render toàn bộ bản vẽ bằng shader WGSL tùy biến trên DirectX 12 / Vulkan (`wgpu`), bộ đệm đỉnh GPU lưu giữ liên tục (chỉ cập nhật khi bản vẽ thay đổi).
  - Hệ tọa độ chính xác kép **`f64`** kết hợp kỹ thuật **Relative-to-Eye (RTE)** — không rung giật ngay cả trên bản vẽ hạ tầng tọa độ lớn (VN-2000).
  - Lưới tọa độ vô hạn trên GPU, hiển thị nét đứt (`DASHED`, `CENTER`, `HIDDEN`, `DASHDOT`, ...) trực tiếp trong fragment shader.
- **Đọc & Lưu file AutoCAD (`vucad-io`)**:
  - Giải mã và lưu file **`.dwg`** chuẩn nhị phân từ AutoCAD 2000 đến **AutoCAD 2018–2027 (`AC1032`)**.
  - Đọc/ghi **`.dxf`**, hỗ trợ mẫu bản vẽ **Acadiso (mm)** và lưu/mở template **`.dwt`**, xuất vector **`.svg`**, **`.pdf`** và mô hình in 3D **`.stl`**, **`.3mf`**, **`.obj`**.
- **Giao diện trực quan chuẩn CAD (`vucad-ui`)**:
  - Bảng màu Dark Theme độ tương phản cao, Quick Access Toolbar, Ribbon phân nhóm, chuyển nhanh song ngữ **English / Tiếng Việt** (`ENG / VIE`), Document Tabs, ViewCube, Navigation Bar, Dynamic Input, Command Line autocomplete, Bảng Thuộc tính (`Ctrl+1`), Quản lý Lớp (`LA`), Quản lý DimStyle (`D`) và Block Editor (`BEDIT`).

---

## 🧱 Kiến Trúc Cargo Workspace

- `crates/vucad-core`: Nhân CAD 2D/3D (`f64`), Entity, Layer, ACI 256 màu, R*-Tree, OSNAP, SHX & giải mã TCVN3/VNI, SDF/Organic 3D, Undo/Redo.
- `crates/vucad-io`: Bộ đọc/ghi nhị phân DWG/DXF (`acadrust`), xuất SVG, PDF, STL, 3MF và OBJ.
- `crates/vucad-render`: Engine GPU `wgpu` (WGSL Grid + Line + 3D PBR shaders) và lớp phủ HUD.
- `crates/vucad-commands`: Máy trạng thái lệnh CAD 2D/3D tương thích cú pháp AutoCAD.
- `crates/vucad-ui`: Giao diện Dark Theme song ngữ Anh/Việt (`egui` + `eframe`), MCP Server AI (51 công cụ) và Auto-Updater.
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
