---
description: Summarize a sprint or release into a structured document. Retains Vietnamese trigger cues for auto-detection.
---

[//]: # (Mục đích: Tổng kết sprint hoặc release thành tài liệu có cấu trúc)
[//]: # (Auto-detect triggers: "tổng kết sprint", "release note", "đã ship gì", "sprint vừa rồi", "kết thúc sprint")

# PO Sprint Summary

## What

A concise, structured summary of a completed sprint: what shipped, what is still in progress, what is blocked, highlights, and a rough plan for the next sprint. Business-friendly language — no technical jargon, each Done item explained in terms of value delivered.

## Why

A sprint summary creates a shared record of what was accomplished and communicates progress to stakeholders who were not in the daily standup. It also surfaces blockers that need escalation and seeds planning for the next sprint.

## When

Use at the close of each sprint, or after a release, to document what happened and set up the next cycle.

## Usage example

> "Tổng kết Sprint 12 cho tôi, từ 01/05 đến 14/05/2025."

→ Claude collects the 7 data points, reads the sprint summary template, and saves the document to `output/sprint-summary/SPRINT-12-2025.md`.

---

## Procedure

Read `.claude/rules/client/po-output.md` before executing any step.

### Step 1 — Collect basic information

Ask the PO (one pass, all questions):

1. **Sprint number?** (e.g. Sprint 12)
2. **Period:** Start date to end date? (format DD/MM/YYYY)
3. **Done items:** List all features/tasks completed this sprint. One item per line.
4. **In Progress items:** What is still being worked on but not done? ETA for each item?
5. **Blocked items:** Is anything blocked? What is the reason, and what is the expected resolution?
6. **Highlights:** Was any milestone reached, any demo successful, or any notable achievement made this sprint?
7. **Next sprint plan:** Does the PO have a rough idea of priorities for the next sprint?

### Step 2 — Read the template

Read `template/template-sprint-summary.md` to get the standard structure.

### Step 3 — Render the Sprint Summary

Based on the collected information, produce the following document:

```
# Sprint {N} Summary — {DD/MM/YYYY} → {DD/MM/YYYY}

## ✅ Done
[Danh sách features/tasks đã hoàn thành]
- **{Tên feature/task}** — {Mô tả ngắn 1-2 câu về feature và impact}
- ...

## 🔄 In Progress
[Những gì đang thực hiện]
- **{Tên task}** — {Mô tả ngắn} | ETA: {ngày}
- ...

## 🚧 Blocked
[Items bị block — nếu không có thì bỏ section này]
- **{Tên task}** — {Lý do block} | Hướng xử lý: {biện pháp dự kiến}

## 📋 Next Sprint — Kế hoạch sơ bộ
[Những ưu tiên dự kiến cho sprint tiếp theo]
- {Item 1}
- {Item 2}

## 🎯 Highlights
[Thành tựu nổi bật — nếu không có thì bỏ section này]
- {Highlight 1}
```

### Step 4 — Save the file

Save to:
```
output/sprint-summary/SPRINT-{N}-{YYYY}.md
```

Example: `output/sprint-summary/SPRINT-12-2025.md`

Create `output/sprint-summary/` if it does not exist.

### Writing guidelines

- Keep language **business-friendly** — no technical jargon.
- Every Done item must have a **clear brief description** so stakeholders understand the value delivered.
- Every Blocked item must include a **specific resolution path** — not just a reason.
- Follow all formatting conventions in `.claude/rules/client/po-output.md`.
