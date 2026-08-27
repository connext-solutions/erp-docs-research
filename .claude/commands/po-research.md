---
description: Research external information (regulations, competitors, best practices) for the PO before validating an idea. Retains Vietnamese trigger cues for auto-detection.
---

[//]: # (Mục đích: Research thông tin bên ngoài cho PO trước khi validate idea)
[//]: # (Auto-detect triggers: "research giúp tôi về...", "tìm hiểu xem SAP làm gì với...", "luật lao động quy định...", "competitor làm thế nào...")

# PO Research

## What

A fact-gathering exercise that pulls external information into a structured research report: industry best practices, competitor approaches (SAP, Odoo, Workday), Vietnamese legal/regulatory requirements, and UX benchmarks. Output is a saved report the PO can reference when writing a BRIEF or validating an idea.

## Why

Before investing time in a BRIEF or spec, the PO needs grounding in what already exists — what the law requires, how leading products solve the same problem, and what UX patterns users already expect. This command does the legwork so the PO can decide with evidence.

## When

Use at Stage 0 of the PO pipeline, before `/po-validate-idea` or `/rnd`. Run it whenever a topic requires external fact-checking — regulations, competitor features, industry patterns.

> **Boundary with the `rnd` skill:** `/po-research` only **collects external facts** (best practices / competitors / regulations / UX) — it does not compare options or recommend a direction. When you need to **compare ≥ 2 solution approaches and propose a direction**, feed this report into the `rnd` skill.

## Usage example

> "Research giúp tôi về cách SAP và Odoo xử lý tính lương khoán cho lao động mùa vụ."

→ Claude identifies the topic, asks the PO to confirm scope, searches external sources, and saves a report to `output/research/luong-khoan-lao-dong-mua-vu-2025-06-22.md`.

---

## Procedure

Read `.claude/rules/client/po-output.md` before executing any step.

### Step 1 — Identify the topic

Ask the PO: **What topic needs to be researched?** Brief description of the problem or feature to investigate.

### Step 2 — Confirm research scope

Ask the PO to select one or more scopes (can choose "all"):

- [ ] Best practice / Industry standard
- [ ] Competitor: SAP, Odoo, Workday (how they solve the same problem)
- [ ] Quy định pháp lý Việt Nam (Luật Lao động, Thuế, BHXH, BHYT)
- [ ] UX pattern / UI benchmark (common interface design approaches)
- [ ] Tất cả các scope trên

### Step 3 — Execute the research

For each selected scope, use `WebSearch` and `WebFetch` to gather information:

- Search multiple sources (official documentation, specialist publications, legal texts).
- Prioritize high-credibility sources (gov.vn, official SAP/Odoo/Workday docs, Nielsen Norman Group, Baymard Institute, etc.).
- Record the source for each finding.

### Step 4 — Synthesize findings

Render results in the following structure:

```
# Research: {Topic}

**Ngày thực hiện:** {YYYY-MM-DD}
**Scope:** {danh sách scope đã chọn}

---

## Context

> Tại sao cần research topic này? Bối cảnh dẫn đến nhu cầu tìm hiểu.

## Findings

### Best Practice / Industry Standard
{Nếu scope được chọn}

### Competitor Analysis
{Nếu scope được chọn — SAP / Odoo / Workday làm gì}

### Quy định pháp lý Việt Nam
{Nếu scope được chọn — trích dẫn điều khoản cụ thể, số văn bản pháp luật}

### UX Pattern / UI Benchmark
{Nếu scope được chọn}

## Implications cho ERP Connext

> Insight có thể áp dụng vào sản phẩm — không phải mô tả lại finding, mà là kết luận hành động.

- [Insight 1]
- [Insight 2]
- ...

## Nguồn tham khảo

- [Tên nguồn](URL)
```

### Step 5 — Save the file

Save the report to: `output/research/{Topic-Kebab-Case}-{YYYY-MM-DD}.md`

Notify the PO of the file path and summarize the 2–3 most important insights.
