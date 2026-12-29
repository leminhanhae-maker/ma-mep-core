# Tham số & Quy ước ISO 19650 (MA-MEP-CORE)

Tài liệu tham chiếu cho skill `bim-revit-qaqc` áp dụng trên Revit 2027 và AutoCAD 2022.

## 1. Tham số dùng chung (Shared Parameters)

| Tên tham số | Kiểu dữ liệu | Phạm vi áp dụng | Mô tả | Giá trị gợi ý |
|---|---|---|---|---|
| `BIM_BoMon` | Text | Views, Sheets, MEP Elements | Mã bộ môn quản lý | `ARC`, `STR`, `MEP`, `ELC`, `PLB`, `HVC`, `FPR`, `COM` |
| `BIM_MucDich` | Text | Views, Sheets | Mục đích sử dụng của View/Sheet | `01_WIP`, `02_COORD`, `03_DOC`, `04_QAQC`, `05_SUBMIT` |

> Yêu cầu QA/QC: Mọi View/Sheet đưa vào danh mục phát hành hoặc phối hợp phải điền đầy đủ cả `BIM_BoMon` và `BIM_MucDich` (không để trống, không dùng ký tự tiếng Việt có dấu trong mã).

## 2. Quy tắc đặt tên View

Cú pháp bắt buộc:

```text
[BoMon]_[Tang]_[MucDich]_[MoTa]
```

| Thành phần | Quy ước | Ví dụ |
|---|---|---|
| `[BoMon]` | Mã bộ môn viết hoa (2–4 ký tự) | `MEP`, `HVC`, `PLB`, `ELC`, `FPR`, `ARC`, `STR` |
| `[Tang]` | Mã tầng chuẩn hóa | `B1`, `L01`, `L02`, `RF`, `ALL` |
| `[MucDich]` | Mục đích view khớp `BIM_MucDich` | `WIP`, `COORD`, `DOC`, `QAQC`, `3D` |
| `[MoTa]` | Mô tả ngắn gọn, không dấu, dùng `_` thay khoảng trắng | `MatBangCapNuoc`, `TuyenOngGioChinh`, `KiemTraVaCham` |

**Ví dụ hợp lệ:**
- `PLB_L01_WIP_MatBangCapNuoc`
- `HVC_L02_COORD_TuyenOngGioChinh`
- `MEP_ALL_QAQC_KiemTraKetNoi3D`
- `ELC_B1_DOC_MatBangChieuSang`

**Không hợp lệ:**
- `Level 1 - Copy 1` (tên mặc định Revit)
- `MEP Mặt bằng tầng 1` (có dấu và khoảng trắng, thiếu `[MucDich]`)

## 3. 4 trạng thái CDE (ISO 19650)

| Trạng thái | Mã | Ý nghĩa | Quyền chỉnh sửa / Lưu ý |
|---|---|---|---|
| **Work In Progress** | `WIP` | Dữ liệu đang làm việc nội bộ của từng bộ môn | Được phép chỉnh sửa; **không** dùng để phát hành hoặc trích xuất khối lượng chính thức |
| **Shared** | `SHARED` | Dữ liệu đã qua QA/QC nội bộ, chia sẻ để phối hợp liên bộ môn | Chỉ dùng làm link tham chiếu phối hợp; sửa đổi phải nâng phiên bản |
| **Published** | `PUBLISHED` | Hồ sơ đã được phê duyệt để thi công / nộp chủ đầu tư | Khóa nội dung; mọi thay đổi phải qua quy trình Revise/Issue |
| **Archived** | `ARCHIVED` | Hồ sơ cũ hoặc đã lưu trữ làm lịch sử đối chiếu | Chỉ đọc (Read-only); không chỉnh sửa trực tiếp |

## 4. Quy tắc chuyển trạng thái CDE
- Chỉ chuyển `WIP → SHARED` khi đã hoàn tất kiểm tra cơ bản và có `03_QAQC_Report.md`.
- Mọi bước chuyển sang `SHARED`, `PUBLISHED` hoặc `ARCHIVED` là **Stop Condition** — bắt buộc có xác nhận của người dùng trước khi thực hiện.
