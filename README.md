# Connext ERP — Nghiên cứu và thiết kế module

Repo này chỉ phục vụ R&D cho một nghiệp vụ hoặc module ERP mới. Kết quả chính là một bản mô
tả khái quát giúp PO, BA, Designer, Developer và stakeholder cùng hiểu vấn đề, actor, luồng
nghiệp vụ và phạm vi dự kiến trước khi đi vào BRD/SRS trong repo `erp-docs`.

## Luồng chuẩn

```text
Yêu cầu của PO
  → lấy insight và bằng chứng nghiệp vụ
  → so sánh phương án
  → PO xác nhận hướng đi
  → thiết kế nghiệp vụ/module
  → bàn giao capability sang một BRD cấp module và các SRS tính năng
```

Entry point duy nhất: `/po-rnd-module`.

`/po-research` được giữ như alias tương thích cho bước lấy insight; không phải một pipeline
độc lập.

## Bộ công cụ tối thiểu

| Thành phần | Trách nhiệm |
|---|---|
| `.claude/commands/po-rnd-module.md` | Điều phối toàn bộ chuỗi và các điểm cần PO xác nhận |
| `.claude/skills/business-research/SKILL.md` | Thu thập nguồn web, pháp lý và hiện trạng nội bộ |
| `.claude/skills/competitor-research/SKILL.md` | Khảo sát read-only hệ thống đối thủ |
| `.claude/skills/rnd/SKILL.md` | So sánh phương án và ghi nhận quyết định PO |
| `.claude/skills/module-design/SKILL.md` | Diễn giải module ở mức nghiệp vụ khái quát và chuẩn bị đầu vào cho BA |
| `.claude/rules/research/module-rnd-output.md` | Ranh giới evidence/finding/proposal/decision và quy tắc truy vết |
| `modules/template/template-module-research-blueprint.md` | Template nguồn chuẩn của một module |

Repo không sở hữu proposal khách hàng, report BOD/client, roadmap, sprint summary, meeting
notes, Jira hoặc việc viết BRD/SRS. Những công việc đó phải dùng toolkit tại nơi sở hữu chúng.

## Kiến trúc output cho module mới

```text
output/modules/{module-slug}/
├── README.md
├── evidence/
│   ├── competitor-{name}-{YYYY-MM-DD}.md
│   ├── external-research-{topic}-{YYYY-MM-DD}.md
│   ├── legal-{topic}-{YYYY-MM-DD}.md
│   └── internal-current-state-{YYYY-MM-DD}.md
└── decisions/
    └── option-{topic}-{YYYY-MM-DD}.md
```

- `README.md` là **Module Research Blueprint**: bản tổng hợp nghiên cứu dễ đọc và source of
  truth duy nhất về hướng sản phẩm, quyết định PO, capability chính và phạm vi.
- `evidence/` chỉ giữ nguồn, quan sát, finding và giới hạn nghiên cứu. Không ghi product
  decision.
- `decisions/` chỉ được tạo khi một vấn đề cần phân tích dài hơn mức hợp lý trong blueprint.
  Quyết định cuối vẫn phải được ghi tại Decision Register của `README.md`.
- Mỗi module có một BRD cấp module. Các capability hoặc khu vực chức năng có thể được phân rã
  thành nhiều SRS.

## Thứ tự đọc

1. Mở `output/modules/{module-slug}/README.md`.
2. Đọc phần “Module trong 10 phút”, phạm vi và Decision Register.
3. Đọc workflow/capability khi chuẩn bị viết BRD/SRS.
4. Chỉ mở evidence khi cần kiểm tra căn cứ hoặc lịch sử quyết định.

## Output lịch sử

Các thư mục `output/research/`, `output/rnd/`, `output/plans/` và `output/proposals/` chứa tài
liệu được tạo trước khi có kiến trúc mới. Giữ nguyên để bảo toàn lịch sử. Với module đã có,
tạo `output/modules/{module-slug}/README.md` làm entry point rồi liên kết tới tài liệu cũ;
không sao chép hoặc đổi tên hàng loạt.

## Handoff sang `erp-docs`

Blueprint chỉ mô tả bức tranh nghiệp vụ. Nó không thay BRD/SRS và không viết trước quy tắc
chi tiết, công thức, FR, API, cấu trúc dữ liệu, validation hoặc màn hình.

Handoff bắt buộc phải chỉ rõ:

- một BRD cấp module;
- capability nào đi vào Business Requirement nào;
- feature/SRS dự kiến cho từng capability;
- LOGIC chỉ khi công thức hoặc thuật toán cần tài liệu độc lập;
- Decision ID và Evidence ID làm căn cứ;
- câu hỏi còn mở có thể chặn BRD/SRS.
