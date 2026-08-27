---
description: Writing conventions for all PO output documents — audience rules, forbidden words, language policy, and validation checklist.
paths:
  - "**/output/**"
---

# PO Conventions — Connext

## What

Governs every PO output document: roadmap, sprint summary, feature proposal, meeting notes, client report, BOD report. Three core contracts:

1. **Forbidden-word lists** — technical terms and vague words that must never appear in stakeholder-facing output.
2. **Audience rules** — what each audience type (client / BOD / internal brief) can and cannot see.
3. **Validation checklist** — self-check to run before finishing any PO document.

### Forbidden technical words

Do not use these in any document for stakeholders, clients, or leadership:

| Từ bị cấm | Thay bằng |
|-----------|-----------|
| API | kết nối giữa các hệ thống |
| endpoint | điểm tiếp nhận yêu cầu |
| database / DB | cơ sở dữ liệu / nơi lưu trữ |
| schema | cấu trúc thông tin |
| migration | chuyển đổi dữ liệu |
| retry | thử lại tự động |
| timeout | quá thời gian chờ |
| state machine | quy trình trạng thái |
| webhook | thông báo tự động |
| payload | dữ liệu gửi đi |
| cache | lưu tạm |
| queue | hàng đợi xử lý |
| async / sync | xử lý song song / tuần tự |
| bug | lỗi chức năng |
| refactor | cải tiến nội bộ |
| deploy | triển khai lên hệ thống |
| server | máy chủ |
| log | nhật ký hệ thống |
| cascade / cascade delete | "tự động xóa theo" / "tự động cập nhật theo" / "khi xóa X thì Y cũng bị xóa" |
| foreign key / FK | (mô tả mối quan hệ bằng lời, ví dụ "liên kết tới") |

> **Exception:** SRS/BRD documents for the technical team — keep technical terms per `authoring/srs.md`.

### Forbidden vague words

Do not use these without a specific number alongside:

- tối ưu *(thay bằng: "giảm từ X xuống còn Y")*
- nhanh hơn *(thay bằng: "giảm thời gian xử lý 40%")*
- dễ hơn *(thay bằng: "giảm số bước thao tác từ 5 xuống 2")*
- cải thiện *(thay bằng: kết quả cụ thể đo được)*
- nâng cao *(thay bằng: chỉ số trước/sau)*
- hiệu quả hơn *(thay bằng: tiết kiệm X giờ/tuần)*
- tốt hơn *(thay bằng: so sánh định lượng rõ ràng)*

### Language policy

**Default: Vietnamese.** Do not switch to English unless explicitly requested.

**Keep verbatim (do not translate):**
`KPI` · `sprint` · `backlog` · `milestone` · `roadmap` · `feature` · `release` · `Epic` · `Story` · `Must/Should/Could` · `Done/In Progress/Blocked` · `ETA` · `P0/P1/P2` · `AS-IS/TO-BE`

**Sentence length:**
- **Stakeholder docs** (client report, BOD report, feature proposal): câu ≤ 25 từ
- **Internal docs** (sprint summary, meeting notes): câu ≤ 35 từ
- Prefer bullet points over long paragraphs.

**Use real examples, not abstractions:**
- ❌ "Hệ thống cho phép quản lý nghỉ phép hiệu quả"
- ✅ "Nhân viên gửi đơn xin nghỉ phép trực tiếp trên hệ thống — quản lý nhận thông báo và duyệt trong vòng 1 bước, thay vì gửi email qua 3 người như hiện tại"

### Audience rules

**Client-facing docs (Template 8 — Client Report, Template 6 — Feature Proposal)**

Do NOT mention:
- Technical debt
- Internal tooling / công cụ nội bộ team
- Dev process (sprint planning, retrospective, code review)
- Bug count nội bộ / số lượng lỗi chưa fix
- Tên công nghệ cụ thể (NestJS, React, PostgreSQL...)
- Timeline bị trễ do nguyên nhân kỹ thuật — chỉ nêu hướng xử lý

**Tone:** chuyên nghiệp, tích cực, tập trung vào giá trị nhận được.

**BOD docs (Template 9 — BOD Report)**

Focus on:
- Số liệu: % hoàn thành, KPI đạt/chưa đạt, chi phí, tiết kiệm
- Business impact: tác động lên doanh thu, vận hành, nhân sự
- Risk level: Cao / Trung bình / Thấp — và hướng xử lý
- Quyết định cần BOD approve

Do NOT go into: implementation detail, kiến trúc hệ thống, vấn đề kỹ thuật nội bộ.

**Brief (Template 1)**

Business outcome only. No system design, no technical flow.

### File structure and naming

| Loại tài liệu | Template | Output folder |
|---------------|----------|---------------|
| Product Roadmap | `template/template-roadmap.md` | `output/roadmap/` |
| Sprint Summary | `template/template-sprint-summary.md` | `output/sprint-summary/` |
| Feature Proposal (client) | `template/template-proposal.md` — **house format**; section structure + checklist in `client/proposal.md` | `output/proposals/` |
| Internal PRD / RFP | `template/template-feature-proposal.md` — heavier 18-section PRD (internal / product-team audience, NOT the client format) | `output/proposals/` |
| Meeting Notes | `template/template-meeting-notes.md` | `output/meetings/` |
| Client Report | `template/template-report-client.md` | `output/reports/client/` |
| BOD Report | `template/template-report-bod.md` | `output/reports/bod/` |

**Naming convention:**
- Roadmap: `Roadmap-Q{N}-{YYYY}.md`
- Sprint Summary: `Sprint-Summary-S{NN}-{YYYY}.md`
- Feature Proposal: `Proposal-{Feature-Name}.md`
- Meeting Notes: `Meeting-{YYYY-MM-DD}-{Topic}.md`
- Client Report (weekly): `Client-Report-W{NN}-{YYYY}.md`
- Client Report (milestone): `Client-Report-Milestone-{Name}.md`
- BOD Report: `BOD-Report-Q{N}-{YYYY}.md`

## Why

PO documents cross organisational boundaries — they land in front of clients, BOD, and non-technical managers who will not interpret jargon charitably. A single leaked technical term erodes trust; a vague claim without a number erodes credibility. The forbidden-word lists and audience rules make these failures detectable before the document leaves the workspace.

## When

Loads when any file under `**/output/**` is in play. Apply before producing any roadmap, sprint summary, proposal, meeting notes, or report. If unsure which template fits the request — ask the PO before writing.

## Example

A sprint summary for internal review may say:

> "Đã hoàn thành tính năng gửi đơn nghỉ phép — nhân viên gửi đơn trực tiếp trên hệ thống, quản lý duyệt trong 1 bước thay vì gửi email."

The same content in a client report drops any reference to internal issues and focuses only on the delivered value:

> "Tháng này, quy trình xin nghỉ phép được số hoá hoàn toàn — nhân viên gửi đơn và quản lý duyệt ngay trên điện thoại, không cần email hay giấy tờ."

## Review checklist (self-check before finishing any PO document)

```
VALIDATION CHECKLIST — PO DOCUMENT

[ ] 1. Có từ technical nào lọt vào không?
       Tìm: API, DB, schema, migration, retry, webhook, payload, cache, async
       → Nếu có: thay bằng từ business tương đương

[ ] 2. Có từ mơ hồ nào không có số liệu đi kèm không?
       Tìm: tối ưu, nhanh hơn, dễ hơn, cải thiện, nâng cao, hiệu quả hơn
       → Nếu có: thêm số liệu hoặc xóa đi

[ ] 3. Câu nào > 25 từ trong stakeholder/client/BOD docs?
       → Nếu có: tách thành 2 câu hoặc chuyển sang bullet

[ ] 4. CEO hoặc Manager không có background IT có hiểu được không?
       → Đọc lại toàn bộ doc với góc nhìn người không biết IT
       → Nếu phải giải thích thêm: đơn giản hóa

[ ] 5. Tài liệu client có đề cập vấn đề nội bộ không?
       Tìm: bug nội bộ, technical debt, dev process, tên công nghệ
       → Nếu có: xóa hoặc diễn đạt lại theo hướng client-facing
```

## Common mistakes

- ❌ "API kết nối module X và Y được tích hợp" in a client report → ✅ "Module X và Y tự động chia sẻ dữ liệu — không cần nhập lại"
- ❌ "Hệ thống hiệu quả hơn" without a number → ✅ "Giảm thời gian duyệt đơn từ 3 ngày xuống còn 1 giờ"
- ❌ Mentioning sprint retrospective issues in a BOD report → ✅ Surface only the risk level + mitigation direction
- ❌ Paragraph of 60 words in a client report → ✅ Break into 2–3 bullets, each ≤ 25 words
- ❌ "Đã fix bug giao diện" in a client-facing doc → ✅ "Màn hình [tên tính năng] hiển thị chính xác trên điện thoại"

## Related rules

- `client/proposal.md` — section structure + review checklist for client feature proposals (house format + Open Questions); loads on the same `output/proposals/` files.
- `core/doc-naming.md` — file naming convention for PO output files.
- `authoring/srs.md` — technical language IS permitted in SRS/BRD for the dev team (exception to the forbidden-word rule).
- `core/links.md` — cross-link and anchor rules apply to `output/` files too.
