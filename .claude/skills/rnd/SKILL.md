---
name: rnd
description: "Research and compare solution options for a new feature or module, then recommend an approach. Invoke when the user needs to evaluate alternatives, assess feasibility, or decide 'which way to go' before writing an SRS. Typical Vietnamese triggers: 'so sánh phương án', 'nghiên cứu giải pháp', 'đánh giá khả thi', 'nên chọn cách nào'."
---

# R&D Research Skill — Connext BA

## What

Produces an **R&D report** that frames the problem, presents 2–3 solution options with a side-by-side comparison, recommends one approach with rationale, and closes with a Risk Log and Open Questions. Output file: `output/rnd/{Topic-Kebab-Case}-{YYYY-MM-DD}.md`.

R&D is **not an SRS** — it clarifies "what to build and why" without specifying implementation.

## Why

Decisions made without a documented comparison are hard to revisit and audit. This skill makes the trade-off analysis explicit: every claim is sourced, every option is scored against the same criteria, and the recommendation is traceable back to the comparison table rather than opinion.

## When

Use `rnd` when the team needs to choose between ≥ 2 solution approaches before committing to spec writing. Typical sequence: `/po-research` (gather external facts) → `/rnd` (compare options + recommend) → `/write-srs-spec`.

**Boundary with `/po-research`:** `/po-research` collects external facts (best practices / competitors / regulations / UX) without making a decision. `rnd` consumes those facts, compares ≥ 2 solution options, and recommends. If no external facts have been gathered yet, run `/po-research` first.

**When NOT to use:**
- A decision is already made and only an SRS is needed → use `/write-srs-spec`.
- The task is to summarize existing data without comparing options → use `/write-report`.
- The task is UI design → use `/ui-wireframe`.

## Usage example

Trigger: "So sánh phương án tích hợp cân điện tử cho module kho — nên chọn cách nào?"
Output: `output/rnd/scale-integration-2026-06-22.md` — problem framing, three options (direct serial, middleware broker, manual scan fallback) with effort/risk/fit table, recommendation, Risk Log.

---

## PROCEDURE

### Principles (MANDATORY)

- **Objectivity:** present at least 2–3 options before recommending; no pre-selected winner.
- **Evidence:** every claim cites a source (Confluence page, Jira ticket, internal doc, external link).
- **Consistent criteria:** compare options on the same set of dimensions (cost, complexity, timeline, risk, scalability).
- **Flag assumptions:** mark `[Giả định]` to distinguish facts from inferences.
- **Language:** Vietnamese business prose; technical terms only when necessary and explained.

### Step 1 — Problem Framing

Confirm with the user before researching:
- **Problem to solve** (one-liner)
- **Beneficiary** (PO, end-user, Dev, Ops, …)
- **Constraints** (timeline, budget, required technology)
- **Success criteria** (how will we measure success?)

If any point is unclear → **stop and ask** before proceeding.

### Step 2 — Discovery

| Source | What to find |
|---|---|
| `erp-docs/`, existing module specs | Similar features already specced or built |
| Confluence (read-only) | Survey notes, meeting minutes, decision logs |
| Jira (read-only) | Related tickets, issue history |
| `template/`, `rules/` | Project standards to comply with |
| Web search (if needed) | Industry best practices, reference implementations |

List every source consulted in the "Nguồn tham khảo" section of the report.

### Step 3 — Comparative Analysis

Generate at least 2–3 options. Each option must include:
- **Name** (short, memorable)
- **Description** (one paragraph)
- **How it works** (Mermaid diagram if helpful)
- **Pros / Cons / Risks** (bullet list)
- **Estimated effort** (S / M / L / XL)
- **Fit rating** (Cao / Trung bình / Thấp + reason)

Summarize in a **comparison table** using consistent criteria:

| Tiêu chí | Phương án A | Phương án B | Phương án C |
|---|---|---|---|
| Effort | … | … | … |
| Rủi ro | … | … | … |
| Khả năng mở rộng | … | … | … |
| Phù hợp ràng buộc | … | … | … |

### Step 4 — Recommendation

- **Recommended option:** [Name]
- **Rationale:** 3–5 bullets derived from the comparison table.
- **When it fits / when it does not.**
- **Next steps:** concrete actions if approved (write SRS, prototype, POC, additional research, …).

### Step 5 — Open Questions & Risk Log

- **Open Questions:** questions for PO / Tech Lead / customer that must be answered before the option is confirmed.
- **Risk Log:**

| Rủi ro | Khả năng xảy ra | Mức tác động | Cách giảm thiểu |
|---|---|---|---|

---

## Output structure

```
1. Thông tin nghiên cứu — ngày, người nghiên cứu, bài toán
2. Tóm tắt (Executive Summary) — 3–5 bullet: bài toán, phương án, đề xuất
3. Bối cảnh & Bài toán — mô tả, ràng buộc, tiêu chí thành công
4. Nguồn tham khảo
5. Các phương án (Options Analysis) — A, B, C… (mô tả + ưu/nhược + effort)
6. Bảng so sánh
7. Đề xuất & Lý do
8. Next Steps
9. Rủi ro
10. Open Questions
```

## Output file path

`output/rnd/{Topic-Kebab-Case}-{YYYY-MM-DD}.md` — e.g. `output/rnd/cold-chain-tracking-2026-06-22.md`, `output/rnd/payroll-engine-2026-06-22.md`.

Files saved under `output/` automatically fall under rule [`client/po-output.md`](../../rules/client/po-output.md) (scoped to `**/output/**`), applying the same language and audience standards as all other PO deliverables.
