---
description: Build a quarterly or annual product roadmap from the PO's feature list. Retains Vietnamese trigger cues for auto-detection.
---

[//]: # (Mục đích: Tạo Product Roadmap theo quý/năm từ danh sách features của PO)
[//]: # (Auto-detect triggers: "roadmap", "kế hoạch quý", "plan Q3", "Q4 mình làm gì", "lên kế hoạch")

# PO Roadmap

## What

A structured quarterly product roadmap that organizes the PO's feature list by month, priority (MoSCoW), and delivery theme — with a backlog section for items that do not fit this quarter and a dependencies/risks callout.

## Why

A roadmap turns a flat feature list into a delivery plan with clear sequencing and load distribution. It gives the team, stakeholders, and leadership a shared view of what ships and when — and makes trade-offs explicit.

## When

Use at the start of a new quarter when planning commitments, or any time the PO needs to communicate the forward plan to the team or leadership.

## Usage example

> "Lên kế hoạch roadmap Q3 2025 cho tôi."

→ Claude collects the feature list, confirms MoSCoW priorities, reads any referenced BRIEF/SRS for scope context, and saves the roadmap to `output/roadmap/ROADMAP-Q3-2025.md`.

---

## Procedure

Read `.claude/rules/client/po-output.md` before executing any step.

### Step 1 — Confirm the time period

Ask the PO: **Which quarter and year is this roadmap for?** (e.g. Q3 2025)

### Step 2 — Collect the feature list

Ask the PO: **List the features or initiatives to include in the roadmap for this quarter.**

Prompt the PO to also provide the module name where known (AM / HRM / FM / WMS / PM).

### Step 3 — Assign MoSCoW priorities

Ask the PO to classify each feature:

- **Must** — must ship this quarter
- **Should** — should ship, but can slip to a later month within the quarter
- **Could** — nice to have if capacity allows

### Step 4 — Read related documents

If the PO references a feature that already has a BRIEF or SRS, read that file to understand scope and dependencies before setting the timeline.

### Step 5 — Organize by timeline

Distribute features across the three months of the quarter based on:
- Priority (Must first, Should next, Could last)
- Dependencies between features (feature A must complete before feature B)
- Even load distribution across months

Group related features into a **theme** where applicable (e.g. "Quản lý nhân sự", "Báo cáo & Analytics").

### Step 6 — Render the roadmap

Read `template/template-roadmap.md` for the exact format and fill in the content.

If the template does not exist, use the default structure:

```
# Product Roadmap — Q{N} {YYYY}

**Cập nhật:** {YYYY-MM-DD}
**Phụ trách:** Product Team

---

## Tổng quan quý

| Tháng | Theme chính | Số features |
|-------|-------------|-------------|
| Tháng X | ... | N |
| Tháng X+1 | ... | N |
| Tháng X+2 | ... | N |

---

## Tháng X — {Theme}

### Must
- [ ] **[Tên feature]** — {Module} — {Mô tả 1 dòng}

### Should
- [ ] **[Tên feature]** — {Module} — {Mô tả 1 dòng}

### Could
- [ ] **[Tên feature]** — {Module} — {Mô tả 1 dòng}

---

## Tháng X+1 — {Theme}
...

## Tháng X+2 — {Theme}
...

---

## Backlog (chưa sắp xếp quý này)
- [Feature chưa có slot]

## Dependencies & Rủi ro
- [Feature A] phải hoàn thành trước [Feature B]
- [Rủi ro hoặc dependency bên ngoài]
```

### Step 7 — Save the file

Save to: `output/roadmap/ROADMAP-Q{N}-{YYYY}.md`

Notify the PO of the file path and summarize the Must/Should/Could distribution across each month.
