# Router R&D nghiệp vụ/module Connext ERP

Repo này chỉ dùng để nghiên cứu và diễn giải khái quát một nghiệp vụ hoặc module mới trước khi
BA viết BRD/SRS trong repo `erp-docs`. Blueprint phải giúp người chưa biết module hiểu được
bức tranh chung; không phải một bản thiết kế kỹ thuật hoặc SRS sơ bộ.

## Entry point

Dùng `/po-rnd-module` cho toàn bộ chuỗi:

1. Thu thập insight và bằng chứng.
2. So sánh các hướng có ý nghĩa.
3. Hỏi PO và ghi ngay quyết định đã xác nhận.
4. Thiết kế module từ các quyết định đó.
5. Lập bảng bàn giao sang một BRD cấp module và các SRS tính năng.

`/po-research` chỉ là alias tương thích cho bước 1.

## Thành phần và quyền sở hữu

| Tầng | File | Sở hữu |
|---|---|---|
| Command | `.claude/commands/po-rnd-module.md` | Thứ tự, checkpoint PO và điều kiện hoàn tất |
| Skill | `business-research` | Research web/pháp lý/hiện trạng nội bộ |
| Skill | `competitor-research` | Khảo sát read-only đối thủ |
| Skill | `rnd` | Option comparison và PO decision |
| Skill | `module-design` | Narrative, luồng tổng quát, capability chính, scope và đầu vào BA |
| Rule | `research/module-rnd-output.md` | Phân loại thông tin, traceability và giới hạn nội dung |
| Template | `template-module-research-blueprint.md` | Cấu trúc source of truth cấp module |

Không có custom agent trong repo này. Command gọi trực tiếp các skill để tránh thêm một tầng
ownership và tránh để quyết định nằm trong context của subagent.

## Source of truth

Mỗi module có đúng một file:

`output/modules/{module-slug}/README.md`

File này sở hữu Decision Register. Meeting, conversation, competitor report, legal report,
option note hoặc delivery plan không được trở thành source of truth thứ hai.

## Ranh giới với `erp-docs`

- Repo này trả lời: vấn đề gì, ai gặp, luồng khái quát ra sao, module gồm những phần chính
  nào, nhận/trả thông tin gì, PO đã chọn hướng nào và BA nên breakdown từ đâu.
- `erp-docs` sở hữu BRD, SRS, LOGIC, persona và diagram delivery.
- Một module chỉ có một BRD. PAY/SI/PIT của Payroll là các khu vực chức năng hoặc nhóm SRS,
  không phải ba BRD độc lập.
- Chỉ đọc `erp-docs` khi cần đối chiếu; không sửa repo đó nếu PO chưa giao một đợt handoff riêng.

## Quy tắc cứng

- Đọc `.claude/rules/research/module-rnd-output.md` trước khi tạo hoặc sửa file dưới
  `output/modules/**`.
- Evidence không được chứa product decision chưa được PO xác nhận.
- Mọi quyết định PO phải có ID, ngày, trạng thái, nguồn và vùng ảnh hưởng.
- Không biến `[Suy luận]`, `[Đề xuất]` hoặc `[Cần xác nhận]` thành requirement đã chốt.
- Không chép toàn bộ research vào blueprint; dùng tóm tắt và link/ID.
- Không viết trước business rule chi tiết, công thức, field, FR, AC, API, database schema,
  validation hoặc UI chi tiết.
- Không commit, push, xóa output lịch sử hoặc sửa `erp-docs` khi PO chưa yêu cầu rõ.
- Chỉ báo hoàn tất sau khi kiểm link, Decision ID, Capability ID, Mermaid và handoff matrix.
