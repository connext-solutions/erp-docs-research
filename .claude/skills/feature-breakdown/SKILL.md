---
name: feature-breakdown
description: "Decompose a feature or module into ordered VERTICAL slices (each an end-to-end thin path that delivers something testable) with a dependency graph and phased ordering — the PO-side delivery plan that sits between the SRS/roadmap and Jira work-item creation. Typical Vietnamese triggers: 'chia nhỏ tính năng', 'lộ trình triển khai', 'cắt lát tính năng', 'phụ thuộc giữa các phần', 'breakdown tính năng', 'nên làm phần nào trước'."
---

# Feature Breakdown — Connext BA

## What

Produces a **delivery-slicing plan** (`output/plans/{Feature-Kebab}-{YYYY-MM-DD}.md`) that breaks
one feature or module into **ordered vertical slices** — each slice a thin, end-to-end path that
delivers something demonstrable on its own — plus a **dependency graph** (Mermaid `flowchart`) and
a **phased ordering** so the team builds the MVP path first and does not over-build a later phase.

It is a **PO/BA thinking tool**, not code and not a Jira action. It sits **between**:
- upstream — the SRS / `/po-roadmap` / an `idea-shaper` MVP;
- downstream — `work-item-author`, which (after merge) turns the *merged SRS* into Jira
  Epic → `[Dev]`/`[Test]` Tasks → FR Subtasks.

The two slice **differently, on purpose**: `feature-breakdown` slices by **delivery increment**
(vertical, demo-able); `work-item-author` slices the finished spec by **document + role**
(Dev / QA / Design). This skill produces the *plan of attack*; `work-item-author` produces the
*tickets*. This skill **never creates Jira issues.**

## Why

Features handed to dev as one lump get built horizontally — all data model, then all endpoints,
then all UI — so nothing is demonstrable until the end and integration risk lands last. Vertical
slicing delivers a working sliver early and surfaces the risky cross-module handover first. A
PO who can show the dependency graph and the slice order can sequence a roadmap, spot the
critical path, and hand dev a plan instead of a wish. This is the biggest planning gap the
toolkit had — `/po-roadmap` and `/po-next-step` order at *feature/action* level, not at
implementable-slice level, and neither draws the graph.

## When

Use `/feature-breakdown` when:
- A feature/module is too large to start and you need it cut into shippable increments.
- You need to see the dependency order / critical path before roadmap-ing or handing to dev.
- A feature spans a module boundary (e.g. Work Shift → Timetable) and the handover order matters.

Typical sequence: `/write-srs-spec` (or `/idea-shaper` MVP) → **`/feature-breakdown`** →
`/po-roadmap` (slice deps inform feature ordering) → … → after merge, `work-item-author`.

**When NOT to use:**
- You need Jira tickets from a merged spec → `work-item-author` (the only task-creation path).
- You are comparing solution approaches → `/rnd`.
- You are sequencing whole features across a quarter → `/po-roadmap`.

## Usage example

Trigger: "chia nhỏ module tiến độ dự án WBS thành các phần làm được".
Output: `output/plans/wbs-progress-tracking-2026-07-30.md` — 5 vertical slices (S1 create the
`hạng mục` tree → S2 attach daily `nghiệm thu` records → S3 weighted % rollup → S4 progress
dashboard → S5 late-alerts), a Mermaid dependency graph (S3 ← S2 ← S1; S4 ← S3; S5 ← S3), phasing
(S1–S3 first cut, S4–S5 later), and a checkpoint after S3.

## Read these rules first

- `.claude/rules/client/po-output.md` — language + audience standard for `output/`.
- Watch for the auto-handover principle: every cross-module data crossing should be a
  slice's explicit output, not left implicit.
- `.claude/rules/authoring/srs.md` — Mermaid syntax + the `.mmd` convention, **if** you
  attach the dependency graph to a spec folder (see Output). Inline Mermaid is fine for a
  pre-spec `output/` plan.

## PROCEDURE

### Step 1 — Confirm the scope & source

Confirm the feature and its source of truth: an SRS (read its FRs), an `idea-shaper` MVP, or a
described feature. If it's an SRS, the slices should trace back to FRs. Ask at most 2–3 questions
only if scope is genuinely unclear.

### Step 2 — Build the dependency graph

Identify the natural build order **bottom-up** (master data → the entity → the action on it →
the view → the alerts/rollups on top). Draw it as a Mermaid `flowchart` where each node is a
*slice* and each edge is *"must exist before"*. This graph drives Step 4's ordering.

### Step 3 — Slice vertically (not horizontally)

Cut the feature into slices where **each slice is a complete thin path** that delivers something
a user or PO can see/test — not a horizontal layer.

- ❌ Horizontal: "build the whole data model" → "build the whole API" → "build all screens".
- ✅ Vertical: "create + view **one** `hạng mục`" → "attach `nghiệm thu` to it" → "roll % up the tree".

For **each slice** record:

```
### Slice [N]: [Tên ngắn]
- **Mô tả:** [1 câu — luồng đầu-cuối slice này giao]
- **Giá trị giao được:** [thứ demo/test được sau slice này]
- **Phụ thuộc:** [Slice # | "Không"]
- **Phạm vi:** XS (1 phần) / S / M / L  — (nếu **XL** → quá lớn, chia tiếp)
- **Ghi chú tích hợp:** [handover cross-module: dữ liệu slice này tự đẩy sang module nào]
```

**Sizing rule:** a slice is too large (split it) if it touches 2+ subsystems at once, its value
can't be stated in one line, or its name contains "and / và". Aim for S–M slices.

### Step 4 — Order & checkpoint

- Order slices so every dependency is satisfied before its dependents; pull **high-risk /
  cross-module** slices earlier (fail fast on the risky handover).
- Group slices into phases — the **first operational cut** (the MVP path) vs later phases — in
  your reasoning framed by customer priority.
- Add a **verification checkpoint every 2–3 slices** ("sau S[n]: demo được X, dữ liệu đẩy sang Y").
- List **rủi ro & giảm thiểu** for the slices that carry integration or data risk.

## Output structure

```
# Kế hoạch chia nhỏ — {Tên tính năng}

## Nguồn & phạm vi
[SRS/idea nào; slice trace về FR nào nếu có]

## Sơ đồ phụ thuộc
```mermaid
flowchart LR
  S1[Slice 1: …] --> S2[Slice 2: …]
  S2 --> S3[Slice 3: …]
```

## Danh sách slice (theo thứ tự làm)
[Slice 1..N — mỗi slice theo khuôn ở Step 3]

## Phân pha & checkpoint
[Bản chạy đầu (MVP path) vs pha sau; checkpoint mỗi 2–3 slice]

## Rủi ro & giảm thiểu
| Rủi ro | Slice | Mức độ | Giảm thiểu |
|---|---|---|---|

## Bàn giao
[Slice nào ready cho dev; nhắc: Jira tạo bằng work-item-author SAU khi docs merge]
```

## Output file path

`output/plans/{Feature-Kebab-Case}-{YYYY-MM-DD}.md` — e.g.
`output/plans/wbs-progress-tracking-2026-07-30.md`,
`output/plans/work-schedule-timetable-link-2026-07-30.md`.

If the graph is tied to a specific spec folder and you want it versioned with the spec, save it
as a `.mmd` under `diagrams/{PRODUCT}.{MODULE}.{NNN}/` per `authoring/srs.md` instead of
inline; otherwise inline Mermaid in the `output/` plan is correct for pre-spec thinking.

## Handoff

- Slices ready → *"Đưa thứ tự slice này vào `/po-roadmap` để xếp lịch không?"*
- Docs not merged yet → remind that work items (`work-item-author`) are created **only after
  merge**; this is just the PO-side delivery plan — **this skill does not create Jira issues**.
