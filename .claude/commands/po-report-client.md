---
description: Progress report for the client — weekly update or milestone report. Retains Vietnamese trigger cues for auto-detection.
---

[//]: # (Mục đích: Báo cáo tiến độ cho khách hàng — weekly update hoặc milestone report)
[//]: # (Auto-detect triggers: "báo cáo cho khách hàng", "weekly update", "client report", "tiến độ cho client", "update client")

# PO Report — Client

## What

A client-facing progress report in one of two formats:
- **Weekly Update** — a concise week-by-week progress summary.
- **Milestone Report** — a structured report delivered at a significant delivery point.

Both formats are professional, positive in tone, and describe work from the user's perspective — never exposing internal issues or technical jargon.

## Why

Clients need regular, clear visibility into what has been delivered, what is in flight, and what is coming next. A well-written client report builds trust and surfaces any actions or decisions the client needs to make.

## When

Use every week for routine updates, or when a major milestone has been reached and a summary report is warranted.

## Usage example

> "Viết weekly update cho client tuần này, từ 12/05 đến 16/05."

→ Claude asks the 4 collection questions, reads the client report template, and renders the Weekly Update, saved to `output/reports/client/2025-05-16-weekly.md`.

---

## Procedure

Read `.claude/rules/client/po-output.md` before executing any step.

### Step 1 — Identify report type

Ask the PO:

1. **Report type:**
   - A) **Weekly Update** — weekly progress update
   - B) **Milestone Report** — report at a significant delivery milestone
2. **Period:**
   - If Weekly: which week number, and what are the start/end dates?
   - If Milestone: what is the name of the milestone?
3. **Progress information:** PO provides completed features/tasks, work in progress, and next steps.
4. **Is there anything requiring client feedback or a decision?**

### Step 2 — Read the template

Read `template/template-report-client.md` to get the standard structure.

### Step 3A — Render Weekly Update

If the PO selects Weekly Update:

```
## Weekly Update — Tuần {N}, {Tháng} {YYYY}
**Period:** {DD/MM} — {DD/MM/YYYY}

---

### Đã hoàn thành

- **{Tên feature/task}** — {Mô tả ngắn: tính năng này giúp người dùng làm được gì, impact cụ thể}
- ...

### Đang thực hiện

- **{Tên feature/task}** — {Mô tả ngắn} | Dự kiến hoàn thành: {ngày}
- ...

### Kế hoạch tuần tới

- {Item 1}
- {Item 2}

### Lưu ý / Cần phản hồi từ phía {Tên Client}

{Nếu có câu hỏi hoặc thông tin cần client xác nhận, liệt kê rõ ràng}

*Nếu không có thì bỏ section này*
```

### Step 3B — Render Milestone Report

If the PO selects Milestone Report:

```
## Milestone Report — {Tên Milestone}
**Ngày báo cáo:** {DD/MM/YYYY}

---

### Tổng quan

{1-2 câu tóm tắt: milestone này đạt được gì, tình trạng chung như thế nào.}

---

### Features đã ship

| # | Tính năng | Mô tả | Ngày hoàn thành |
|---|---|---|---|
| 1 | {Tên tính năng} | {Mô tả ngắn, benefit cho user} | {DD/MM/YYYY} |

---

### Features đang thực hiện

| # | Tính năng | Tiến độ | ETA |
|---|---|---|---|
| 1 | {Tên tính năng} | {X%} | {DD/MM/YYYY} |

---

### Timeline các mốc tiếp theo

| Mốc | Ngày dự kiến |
|---|---|
| {Tên mốc} | {DD/MM/YYYY} |

---

### Điểm cần {Tên Client} lưu ý

- {Rủi ro hoặc dependency từ phía client nếu có}

*Nếu không có thì bỏ section này*
```

### Step 4 — Save the file

Save to:
```
output/reports/client/{YYYY-MM-DD}-{weekly|milestone}.md
```

Examples:
- `output/reports/client/2025-05-14-weekly.md`
- `output/reports/client/2025-05-14-milestone.md`

Create `output/reports/client/` if it does not exist.

### Writing guidelines

- **Professional and positive tone** — emphasize what has been achieved.
- **Never mention technical debt, internal issues, or team conflicts** in a client report.
- **Describe features from the user's perspective** — "Người dùng có thể..." rather than "Chúng tôi đã implement...".
- **No technical jargon** — the client does not need to know service names or endpoints.
- If there is a delay, describe it briefly and focus on the **recovery plan** — do not over-explain.
- Follow all formatting conventions in `.claude/rules/client/po-output.md`.
