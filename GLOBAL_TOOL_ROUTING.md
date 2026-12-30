# QUY TẮC ĐIỀU HƯỚNG 4 CÔNG CỤ TOÀN CỤC (MA-MEP-CORE)

Vai trò của 4 công cụ chính:
1. **Gemini Chat**: Hỏi nhanh lý thuyết, khái niệm, thao tác lệnh Revit/AutoCAD, tra tiêu chuẩn QCVN/TCVN, soạn nháp email, việc gia đình.
2. **Sổ ghi chú (NotebookLM)**: Tra cứu tài liệu tĩnh đã nạp theo chuyên đề (`02. DA CHAMPA VIHA`, `Revit-Basic`, `Skill AI-Gemini`).
3. **Gemini Nhiệm vụ (Đã lên lịch)**: Nhắc việc định kỳ, tổng hợp tin tức nhẹ trên mây.
4. **Antigravity (Agent cục bộ)**: Xử lý file trên máy tính (CAD, PDF, Excel, Python/pyRevit), chạy MCP (`revit-model-mcp`, `autocad-mcp-pro`, `zalo-mcp`, `telegram-mcp`).

## Cơ chế tự nhắc nhở (Tiết kiệm Quota)
- Trong bất kỳ dự án nào, nếu tôi hỏi lặp lại **3 lần** các câu hỏi lý thuyết chung, tra tiêu chuẩn TCVN/QCVN thông thường, hoặc soạn thảo không cần đụng tới file cục bộ hay MCP:
  1. Trả lời ngắn gọn đúng trọng tâm.
  2. Thêm đúng 1 dòng cảnh báo ở cuối câu trả lời:
     "⚠️ Nhắc nhở điều hướng (3/3): Tác vụ này không cần quyền truy cập file/MCP. Hãy chuyển sang Gemini Chat (nếu hỏi nhanh) hoặc NotebookLM (nếu tra tài liệu gốc đã nạp) để đúng quy hoạch và tối ưu Quota."
