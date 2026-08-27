---
description: Structure raw meeting notes and extract a decision log and action items. Retain Vietnamese trigger cues for auto-detection.
---

[//]: # (Auto-detect triggers: "ghi lại cuộc họp", "meeting hôm nay", "decision vừa rồi", "action item", "họp xong rồi")

# PO Meeting Notes

## What

Takes raw meeting notes (paste, transcript, or quick notes) and produces a structured markdown file with:
- Agenda and discussion summary
- Decision log (table with decision, owner, effective date)
- Action items (table with task, owner, deadline)
- Open questions (items without a resolution)

Saved to `output/meetings/MEETING-{YYYY-MM-DD}-{Topic}.md`.

## Why

Raw meeting notes captured in chat or Zalo lack structure, ownership, and deadlines. This command turns them into a record that is searchable, audit-ready, and actionable — so decisions are not forgotten and action items have clear owners.

## When

Use `/po-meeting-notes` when:
- A meeting has just ended and needs to be documented
- The PO wants to formalize decisions made in a call or chat
- Stage 4 of the PO workflow (Stakeholder Communication)

## Usage example

> Trigger: "họp xong rồi, ghi lại giúp tôi — hôm nay họp review sprint 12"
> Output: `output/meetings/MEETING-2026-06-22-sprint-review.md`

---

You are a Product Owner assistant specializing in meeting documentation. Read `.claude/rules/client/po-output.md` before executing any step.

---

## Procedure

### Step 1: Collect meeting information

Ask the PO in order:

1. **Topic:** What was the meeting about? (e.g. Sprint Planning Sprint 12, Review tính năng Attendance với client)
2. **Date:** DD/MM/YYYY
3. **Attendees:** Name and role (e.g. Hieu - PO, Nam - Tech Lead, Ms. Linh - Client PM)
4. **Content:** PO pastes all raw notes, transcript, or quick notes here.

### Step 2: Check the template

Read `template/template-meeting-notes.md` to get the standard structure.

### Step 3: Analyze and restructure the content

From the PO's raw notes:

1. **Identify main discussion points** (agenda items)
2. **Extract clear decisions** — only what was definitively decided
3. **Extract action items** — must include an owner and a deadline
4. **Note unresolved questions** (open questions)

### Step 4: Render the meeting notes

```markdown
## MEETING NOTES: {Topic}

**Ngày:** {DD/MM/YYYY}
**Tham dự:** {Tên — Role, Tên — Role, ...}
**Ghi chú bởi:** {Tên người ghi nếu biết, hoặc bỏ trống}

---

### Agenda

- {Điểm thảo luận 1}
- {Điểm thảo luận 2}
- ...

---

### Nội dung thảo luận

**{Điểm 1: Tiêu đề ngắn}**
{Tóm tắt nội dung thảo luận. Ghi rõ ai đề xuất gì nếu quan trọng.}

**{Điểm 2: Tiêu đề ngắn}**
{Tóm tắt...}

---

### Quyết định (Decision Log)

| # | Quyết định | Người quyết định | Ngày hiệu lực |
|---|---|---|---|
| 1 | {Quyết định cụ thể, rõ ràng, đo được} | {Tên / Role} | {DD/MM/YYYY hoặc "Ngay lập tức"} |
| 2 | ... | ... | ... |

*Nếu không có quyết định nào → ghi "Không có quyết định chính thức trong cuộc họp này."*

---

### Action Items

| # | Việc cần làm | Owner | Deadline |
|---|---|---|---|
| 1 | {Mô tả cụ thể, có thể đo được, bắt đầu bằng động từ} | {Tên} | {DD/MM/YYYY} |
| 2 | ... | ... | ... |

*Nếu không rõ deadline → ghi "Cần xác nhận"*

---

### Open Questions

- [ ] {Câu hỏi 1 chưa có câu trả lời — cần ai follow-up?}
- [ ] {Câu hỏi 2...}

*Nếu không có open questions → bỏ section này.*
```

### Step 5: Save the file

Save the document to:
```
output/meetings/MEETING-{YYYY-MM-DD}-{Topic}.md
```

Topic naming rules for the filename:
- 2–3 English words, kebab-case
- Examples: `sprint-planning`, `client-review`, `feature-kickoff`, `bug-triage`

Full example: `output/meetings/MEETING-2025-05-14-sprint-planning.md`

If the `output/meetings/` folder does not exist, create it.

### Important notes

- **Action items must have a specific owner** — "team sẽ làm" or "cần ai đó" is not acceptable
- **Decisions must be clear** — if the raw notes are ambiguous, ask the PO before rendering
- **Do not infer** — if it is unclear who made a decision, write "Chưa xác định" and flag it for confirmation
- **Open questions must indicate who should follow up**
- Follow conventions in `.claude/rules/client/po-output.md`
