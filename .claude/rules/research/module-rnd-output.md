---
description: "Quy tắc nội dung, ownership và traceability cho Module Research Blueprint cùng evidence/decision appendix dưới output/modules/."
paths:
  - "output/modules/**"
---

# Quy tắc đầu ra R&D module

## Artifact và source of truth

- `output/modules/{module-slug}/README.md` là bản mô tả nghiên cứu khái quát và source of truth
  duy nhất về hướng sản phẩm, quyết định PO, capability chính và scope.
- `evidence/` chỉ chứa nguồn, quan sát, finding và giới hạn nghiên cứu.
- `decisions/` chỉ chứa phân tích phương án dài; quyết định cuối phải ghi lại trong blueprint.
- Không tạo current-state, gap, synthesis, plan hoặc proposal riêng nếu nội dung vừa trong
  blueprint. Chỉ tạo appendix khi có vai trò rõ và được link từ blueprint.

## Nhãn thông tin

| Nhãn | Ý nghĩa | Có thể trở thành requirement? |
|---|---|---|
| `[Nguồn]` | Tài liệu, URL, màn hình hoặc xác nhận gốc | Không |
| `[Quan sát]` | Điều đọc/thấy trực tiếp | Không |
| `[Finding]` | Kết luận tổng hợp từ observation | Không |
| `[Suy luận]` | Cách hiểu chưa được xác nhận | Không |
| `[Đề xuất]` | Hướng do người phân tích đề nghị | Không, cho tới khi PO chốt |
| `[Quyết định PO]` | Lựa chọn đã được người có thẩm quyền xác nhận | Có |
| `[Cần xác nhận]` | Thiếu dữ kiện hoặc quyết định | Không |

Không dùng “đã có căn cứ” để gộp fact và decision. Một product decision phải có Decision ID.

## ID và traceability

- Evidence: `EV-{MODULE}-NNN`.
- Finding: `FN-{MODULE}-NNN`.
- Gap: `GAP-{MODULE}-NNN`.
- Decision: `DEC-{MODULE}-NNN`.
- Capability: `CAP-{MODULE}-NNN`.
- Handoff row: `HND-{MODULE}-NNN`.

Chuỗi chuẩn:

`EV → FN → GAP → DEC → CAP → HND → BRD/SRS`.

Không bắt buộc mọi evidence đi hết chuỗi, nhưng mọi recommendation, decision và capability
phải truy ngược được tới ít nhất một căn cứ hoặc ghi `[Cần xác nhận]`.

## Decision ownership

- Chỉ Decision Register trong blueprint sở hữu trạng thái quyết định hiện hành.
- Option note, meeting note và conversation chỉ là nguồn xác nhận.
- Khi đổi quyết định, không ghi đè lịch sử: chuyển decision cũ thành `Bị thay thế`, tạo ID mới
  và điền `Supersedes`.
- Mỗi decision phải chỉ ra capability, scope và tài liệu handoff bị ảnh hưởng.

## Ngôn ngữ và audience

- Viết tiếng Việt tự nhiên cho PO/BA; giữ thuật ngữ ERP cần thiết khi dịch làm sai nghĩa.
- Đây là tài liệu nội bộ, không áp danh sách từ cấm của report client/BOD.
- Giải thích thuật ngữ kỹ thuật khi cần, nhưng không mô tả implementation trước SRS.
- Dùng câu cụ thể; không dùng “tối ưu”, “linh hoạt”, “hiệu quả” nếu không nói rõ điều gì thay đổi.

## Mức khái quát bắt buộc

- Phần “Module trong 10 phút” phải đứng trước mọi phụ lục quản trị.
- Mạch đọc chính chỉ gồm: vấn đề → actor → luồng → phần chính của module → input/output →
  phạm vi → điểm còn mở.
- Blueprint tóm tắt evidence bằng 1–3 câu và link/ID; không chép nguyên bảng research.
- Decision Register, Evidence Index và handoff chi tiết đặt cuối file hoặc trong khối
  `<details>` để không cắt ngang câu chuyện nghiệp vụ.
- Không dùng bảng field, công thức, data contract, danh sách rule hoặc mô tả màn hình.
- Một section chỉ có một mục đích chính.

## Link và nguồn

- Dùng Markdown link thật và đường dẫn tương đối giữa các file trong repo.
- Dẫn section hoặc stable ID; không chỉ dẫn line number vì dễ hỏng khi file đổi.
- Nguồn ngoài repo ghi tên repo, đường dẫn, Document ID/section và revision/commit khi biết.
- Link hỏng hoặc evidence không còn truy cập được phải được đánh dấu `[Cần xác nhận]`.

## Mermaid

- Chỉ dùng sơ đồ khi làm rõ context, responsibility, workflow, capability, data hoặc lifecycle.
- Mỗi sơ đồ có một câu nêu câu hỏi nó trả lời.
- Ưu tiên `flowchart`, `sequenceDiagram` và `stateDiagram-v2` với label tiếng Việt ngắn.
- Sơ đồ chỉ dùng một lần có thể inline. Sơ đồ lớn hoặc tái sử dụng được lưu dưới
  `output/modules/{module-slug}/diagrams/`.
- Nội dung sơ đồ phải khớp văn bản và decision hiện hành.

## Boundary với BRD/SRS

Blueprint được phép có workflow tổng quát, capability chính, nhóm input/output, scenario tiêu
biểu và gợi ý breakdown. Blueprint không viết:

- Business Rule chi tiết, công thức hoặc thuật toán;
- FR/AC;
- API/endpoint/payload;
- database schema;
- field validation chi tiết;
- layout/component UI cuối;
- technical sequence ở mức triển khai.

Một module chỉ có một BRD. Các khu vực chức năng hoặc capability được tách thành SRS khi BA
breakdown.

## Checklist trước khi hoàn tất

- Entry point trả lời được bài kiểm tra 10 phút.
- Không có product decision trong evidence.
- Không có recommendation bị ghi như decision.
- Decision ID và Capability ID không trùng.
- Mọi decision có status, decider, ngày, căn cứ và vùng ảnh hưởng.
- Mỗi capability có mục đích, actor, vị trí trong luồng và kết quả chính.
- Open Questions có owner và nội dung bị ảnh hưởng.
- Link tồn tại và Mermaid parse được.
