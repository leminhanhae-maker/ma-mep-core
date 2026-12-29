---
name: bim-revit-qaqc
description: Quy chuẩn QA/QC mô hình BIM trên Revit 2027 và bản vẽ AutoCAD 2022 cho hệ thống MA-MEP-CORE. Ưu tiên tự động hóa Tier 0 (Python/pyRevit) trước khi gọi Tier 2 (MCP), kiểm soát retry tối đa 3 lần, dừng hỏi xác nhận khi chạm stop condition và xuất báo cáo `03_QAQC_Report.md`.
---

# BIM Revit QA/QC (Revit 2027 / AutoCAD 2022)

Skill chuẩn hóa quy trình kiểm tra, rà soát chất lượng mô hình Revit 2027 và dữ liệu nền AutoCAD 2022 theo chuẩn đặt tên và tham số ISO 19650 (xem [iso19650_params.md](references/iso19650_params.md)).

## 1. Phạm vi áp dụng
- **Revit 2027**: Kiểm tra View, Sheet, Level, Grid, Family, System, Warnings, tham số dùng chung (`BIM_BoMon`, `BIM_MucDich`) và kết nối MEP.
- **AutoCAD 2022**: Kiểm tra đơn vị, hệ tọa độ, layer rác, xref đứt gãy, block lỗi trước khi link/import vào Revit.

## 2. Thứ tự ưu tiên công cụ thực thi (Tiering)
1. **Tier 0 — Python / pyRevit (Ưu tiên số 1)**:
   - Xử lý hàng loạt dữ liệu tĩnh (DWG/DXF, CSV, Excel, JSON, log, script kiểm tra nhanh).
   - Chạy script pyRevit / RevitPythonShell đọc/ghi trực tiếp model khi có thể tự động hóa lặp lại để giảm rủi ro và tiết kiệm quota.
2. **Tier 2 — MCP (Chỉ dùng khi cần tương tác trực tiếp)**:
   - Gọi `revit-model-mcp`, `dscons-revit-mcp` hoặc `autocad` MCP khi cần truy vấn ngữ cảnh đang mở, thao tác hình học trực quan, chụp ảnh view hoặc verify kết quả ngay trong Revit/AutoCAD.

> **Nguyên tắc**: Không gọi MCP vòng lặp cho tác vụ đọc/tổng hợp hàng loạt nếu Tier 0 làm được.

## 3. Quy trình QA/QC chuẩn
1. **Thu thập & Kiểm tra đầu vào**:
   - Đọc thông tin tài liệu, phiên bản, đơn vị (mm), tọa độ chung (Shared Coordinates) và trạng thái link CAD/Revit.
   - Ghi nhận danh sách cảnh báo (`Warnings`) và phần tử bất thường.
2. **Đối chiếu chuẩn ISO 19650**:
   - Áp dụng quy tắc tại `references/iso19650_params.md`.
   - Kiểm tra đầy đủ `BIM_BoMon`, `BIM_MucDich`, cấu trúc tên View `[BoMon]_[Tang]_[MucDich]_[MoTa]` và trạng thái CDE hiện tại.
3. **Sửa lỗi có kiểm soát**:
   - Tách riêng danh sách lỗi tự sửa an toàn (như chuẩn hóa tên View, điền tham số còn trống có quy luật) và lỗi cần người dùng duyệt (xóa phần tử, đổi Type hệ thống, sửa cao độ/tọa độ, tách/gộp nối ống).
4. **Xuất báo cáo & Ghi log**:
   - Xuất kết quả ra file `03_QAQC_Report.md` theo mẫu mục 6.
   - Cập nhật dòng mới vào `logs/05_Run_Log.csv` sau mỗi lần chạy.

## 4. Chính sách Retry (Tối đa 3 lần)
- Khi một lệnh script hoặc tool call gặp lỗi tạm thời (timeout, khóa transaction, API trả lỗi có thể khắc phục):
  - **Lần 1**: Kiểm tra nguyên nhân gốc, điều chỉnh tham số/dữ liệu đầu vào rồi chạy lại.
  - **Lần 2**: Thử phương án thay thế an toàn (ví dụ chuyển từ thao tác batch sang từng nhóm nhỏ).
  - **Lần 3**: Xác minh trạng thái model/file hiện tại và chạy lần cuối.
- Sau **3 lần thất bại liên tiếp**: **DỪNG NGAY**, không tự lặp vô hạn; ghi lại lỗi đầy đủ vào báo cáo và hỏi người dùng hướng xử lý.

## 5. Stop Conditions (Bắt buộc dừng và hỏi xác nhận)
Phải dừng lại và xin xác nhận rõ ràng của người dùng trước khi thực hiện bất kỳ hành động nào sau đây:
1. **Xóa hoặc ghi đè dữ liệu gốc**: Xóa View/Sheet/Family/Element hàng loạt, ghi đè file `.rvt`/`.dwg` gốc hoặc force-push Git.
2. **Thay đổi hệ tọa độ / Level / Grid**: Dịch chuyển Shared Coordinates, Align Datum hoặc đổi cao độ tầng hàng loạt.
3. **Xung đột thông tin nguồn**: CAD và Revit sai lệch kích thước/vị trí hoặc thiếu dữ liệu thiết kế để kết luận.
4. **Vượt ngưỡng lỗi**: Quá 3 lần retry không thành công hoặc phát sinh Warnings nghiêm trọng tăng đột biến.
5. **Chuyển trạng thái CDE**: Đẩy mô hình/bản vẽ từ `WIP` sang `Shared`, `Published` hoặc `Archived`.

## 6. Mẫu báo cáo `03_QAQC_Report.md`
Mỗi đợt QA/QC phải xuất file `03_QAQC_Report.md` gồm các mục:

```markdown
# 03_QAQC_Report

- **Ngày kiểm tra**: YYYY-MM-DD HH:mm
- **Dự án / Mô hình**: <Tên file .rvt / .dwg>
- **Phiên bản phần mềm**: Revit 2027 / AutoCAD 2022
- **Trạng thái CDE**: WIP | Shared | Published | Archived
- **Công cụ đã dùng**: Tier 0 (Python/pyRevit) / Tier 2 (MCP)

## 1. Tóm tắt kết quả
| Hạng mục | Số lượng | Đạt | Lỗi | Ghi chú |
|---|---:|---:|---:|---|
| Tên View (`[BoMon]_[Tang]_[MucDich]_[MoTa]`) | 0 | 0 | 0 | |
| Tham số `BIM_BoMon` | 0 | 0 | 0 | |
| Tham số `BIM_MucDich` | 0 | 0 | 0 | |
| Warnings mô hình | 0 | 0 | 0 | |
| Link CAD / Revit | 0 | 0 | 0 | |

## 2. Danh sách lỗi chi tiết
- [Mức độ: Cao / Trung bình / Thấp] <ID / Tên đối tượng> — <Mô tả lỗi> — <Đề xuất xử lý>

## 3. Các mục đã tự sửa (nếu có)
- <Mô tả ngắn thay đổi đã thực hiện>

## 4. Điểm cần xác nhận (Stop Conditions)
- <Liệt kê các hạng mục chờ người dùng duyệt>
```
