---
description: "Alias tương thích cho bước lấy insight của /po-rnd-module. Không tự tạo product decision hoặc thiết kế module."
---

# Nghiên cứu nghiệp vụ — alias tương thích

Command này chỉ giữ để các lời gọi `/po-research` cũ không bị mất đường đi.

1. Đọc `.claude/commands/po-rnd-module.md`.
2. Thực hiện riêng **Giai đoạn 1 — Lấy insight và bằng chứng** bằng skill
   `business-research`; dùng `competitor-research` khi cần khảo sát một hệ thống đối thủ.
3. Lưu kết quả dưới `output/modules/{module-slug}/evidence/`.
4. Dừng sau khi đã ghi source, observation, finding và câu hỏi còn thiếu.

Không so sánh phương án, không khuyến nghị hướng sản phẩm và không ghi quyết định PO trong
evidence. Khi PO muốn tiếp tục đến bước lựa chọn và thiết kế module, quay lại
`/po-rnd-module`.
