---
name: rnd
description: "Dùng khi đã có evidence và cần so sánh từ hai hướng nghiệp vụ/sản phẩm trở lên, trình trade-off để PO chọn, rồi ghi quyết định vào Decision Register của Module Research Blueprint."
---

# So sánh phương án và ghi nhận quyết định PO

## Trách nhiệm

Chuyển finding/gap thành các phương án có thể lựa chọn, giúp PO ra quyết định và lưu quyết
định ở nơi sở hữu chính. Skill không thu thập evidence mới ở quy mô lớn và không tự thiết kế
toàn bộ module.

## Khi dùng

- Có ít nhất hai hướng thực sự khác nhau.
- Quyết định ảnh hưởng actor, boundary, workflow, dữ liệu, capability, MVP hoặc handoff.
- Cần lưu rationale để kiểm tra lại sau này.

## Khi không dùng

- Chưa có evidence → `business-research` hoặc `competitor-research`.
- Chỉ có một hướng hợp lệ theo luật hoặc quyết định đã chốt → ghi constraint/decision, không
  tạo phương án giả.
- Chỉ cần dựng module từ các quyết định đã có → `module-design`.

## Đầu vào

- Module Research Blueprint hiện hành.
- Evidence ID, Finding ID hoặc Gap ID liên quan.
- Decision hiện có có thể bị thay thế.
- Người có thẩm quyền quyết định.

## Quy trình

1. Viết một câu decision statement: “PO cần chọn … vì lựa chọn này ảnh hưởng …”.
2. Tạo 2–3 phương án khác nhau về outcome hoặc operating model, không chỉ khác cách diễn đạt.
3. So sánh trên cùng tiêu chí:
   - giá trị cho người dùng;
   - phù hợp AS-IS/TO-BE;
   - dependency và khả năng tích hợp;
   - tuân thủ;
   - khả năng giải thích/audit;
   - độ phức tạp vận hành;
   - khả năng mở rộng;
   - effort tương đối khi đã có căn cứ.
4. Nêu `[Đề xuất]` cùng lý do và điều kiện khiến recommendation có thể đổi.
5. Hỏi PO; nhóm tối đa 3–4 quyết định có liên quan trong một lượt.
6. Ghi câu trả lời ngay vào Decision Register của blueprint.

## Output so sánh

| Tiêu chí | Phương án A | Phương án B | Phương án C |
|---|---|---|---|
| Mô tả | | | |
| Giá trị người dùng | | | |
| Ưu điểm | | | |
| Hạn chế | | | |
| Dependency | | | |
| Rủi ro | | | |
| Evidence | `EV-*` | `EV-*` | `EV-*` |

Nếu phân tích ngắn, đặt bảng tại §13 của blueprint. Chỉ tạo
`output/modules/{module-slug}/decisions/option-{topic}-{YYYY-MM-DD}.md` khi cần phụ lục dài.

## Decision Register

Mỗi quyết định có:

| Trường | Yêu cầu |
|---|---|
| ID | `DEC-{MODULE}-NNN` duy nhất, không tái sử dụng |
| Loại | Product / Scope / Workflow / Data / Compliance / Delivery / Research process |
| Trạng thái | Đề xuất / Đã chốt / Bị thay thế / Bác bỏ |
| Nội dung | Một phát biểu rõ, không gộp nhiều quyết định độc lập |
| Người quyết định, ngày | Ghi PO/stakeholder và ngày xác nhận |
| Căn cứ | `EV-*`, `FN-*`, `GAP-*` hoặc option note |
| Ảnh hưởng | `CAP-*`, scenario, scope và tài liệu handoff |
| Supersedes | Decision ID cũ nếu có |

Recommendation không tự động trở thành decision. Khi PO đổi ý, giữ dòng cũ ở trạng thái
`Bị thay thế` và tạo Decision ID mới.

## Điều kiện hoàn tất

- PO đã trả lời hoặc decision giữ trạng thái `Đề xuất`/`Cần xác nhận`.
- Không có quyết định chỉ tồn tại trong hội thoại.
- Mỗi quyết định truy ngược được evidence và chỉ ra vùng ảnh hưởng.
- Blueprint, không phải option note, là source of truth cuối.
