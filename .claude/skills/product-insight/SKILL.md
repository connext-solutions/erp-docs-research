---
name: product-insight
description: "Synthesize actionable product insights from Connext's own internal specs and roadmap artifacts — coverage against the customer pain points (từ BRD), gaps vs roadmap, thin-doc/thin-code hotspots, and opportunities. Typical Vietnamese triggers: 'bức tranh sản phẩm', 'độ phủ tính năng đến đâu', 'còn thiếu gì', 'product insight', 'feature gap analysis', 'đánh giá module so với roadmap'."
---

# Product Insight — Connext BA

## What

Turns Connext's **own internal artifacts** (specs + roadmap + glossary) into **actionable product insight**: which pain points are covered and how well, what is missing vs the roadmap phases, where documentation or implementation is thin, and what the highest-value opportunities are next.

Output file: `output/insights/{Topic-Kebab-Case}-{YYYY-MM-DD}.md`.

## Why

Product decisions made without grounding in the actual spec corpus are guesses. This skill makes the coverage map explicit — by scoring each pain point against real doc citations — so the PO can prioritize with evidence rather than intuition. Because findings are anchored to internal artifacts, the report does not rot the way a web-research summary would.

Distinct from `/po-research` (collects external facts) and `/rnd` (compares solution options): this skill **looks inward at the product itself** and grades it.

## When

Use when the PO needs a product overview, is preparing a roadmap, presenting to BOD, or deciding where to invest next. Scope can be the whole product or a single module.

**When NOT to use:**
- Need external facts (regulations, competitors, UX patterns) → use `/po-research`.
- Need to compare ≥ 2 solution approaches for a specific problem → use `/rnd`.
- Need to write a new spec → use `/write-srs-spec`.
- Need to know whether the code matches the docs → out of scope for this workspace (BA/PO/PM); code-vs-spec verification belongs to the tester.

## Usage example

Trigger: "Đánh giá độ phủ tính năng của module HRM Attendance so với roadmap."
Output: `output/insights/hrm-attendance-coverage-2026-06-22.md` — coverage map pain points, gap table vs roadmap scope, thin-doc hotspots, competitor pattern delta, and 3–5 prioritized opportunities.

---

## PROCEDURE

### Principles (MANDATORY)

- **Pain-point anchored:** every finding maps back to the customer pain points named in the module BRDs (§2 Business Background / §3 Objectives) and the current roadmap (`output/roadmap/`).
- **Evidence from docs:** every finding cites a specific doc/ID (`SRS.ERP.ATT.001 §4`, `BRD.ERP.AM`, …) — no subjective scoring.
- **Three gap types distinguished:** (a) **no doc** (not yet specced), (b) **thin doc** (spec exists but is sparse — missing AC / Data Dictionary / diagrams), (c) **doc-behind-code / code-behind-doc** (implementation divergence — only when reconciliation is run).
- **Balanced:** report strengths (well-covered) alongside gaps; never only list what is missing.
- **Flag assumptions** with `[Giả định]`; flag prioritization decisions that belong to PO with `[Cần PO review]`.
- **Language:** Vietnamese business prose.

### Step 1 — Scope definition

Ask the user: **entire product** or a **specific module / submodule** (e.g. HRM Attendance, AM, APV)? What is the insight objective (roadmap planning / BOD presentation / identifying next features)? → determines depth of analysis.

### Step 2 — Read the corpus

| Source | What to extract |
|---|---|
| Module BRDs (§2 pain points, §3 objectives) + `output/roadmap/` | Pain points + phase scope — the scoring framework |
| Specs in `modules/AM/`, `modules/APV/`, `modules/HRM/` (BRD / SRS / US / LOGIC) | Specced features, detail level, assigned IDs |
| [`glossary/README.md`](../../../glossary/README.md) + module glossaries | Term definitions, concept boundaries |
| `changelogs/v0.X.md` | What has shipped recently |

### Step 3 (optional) — Implementation status

Insight stays at the documentation layer — this workspace does not compare specs against code (tester's job). If implementation status matters to a gap, note it as an open question for the dev/tester team instead of verifying it here.

### Step 4 — Score coverage & synthesize

1. **Coverage map pain points:** for each pain point (từ BRD) → which module/feature addresses it, coverage level (Tốt / Một phần / Hở), supporting doc citation.
2. **Gap vs roadmap:** compare specced features against each phase's scope → what is missing from the current phase, what is over-specced for later phases while the current one is incomplete.
3. **Thin-doc / thin-code hotspots:** list sparse docs or unspecced submodules; (if Step 3 ran) list doc ↔ code divergence points.
4. **Competitor + pattern delta:** compare against known ERP patterns in the customer's domain (general-purpose ERPs like SAP/Odoo + domain-specific tools) — which patterns do they cover that Connext has not addressed yet? Web-search to confirm when needed.
5. **Opportunities:** 3–5 prioritized proposals, each anchored to a pain point + roadmap phase + rough effort (S / M / L).

### Step 5 — Save file

Save to `output/insights/{Topic-Kebab-Case}-{YYYY-MM-DD}.md` (rule [`client/po-output.md`](../../rules/client/po-output.md) auto-applies). Report the file path to the user along with the 3 most important insights.

---

## Output structure

```
1. Thông tin — ngày, phạm vi, mục tiêu insight
2. Tóm tắt điều hành — 3–5 bullet: độ phủ tổng, khoảng trống lớn nhất, cơ hội hàng đầu
3. Coverage map pain points — bảng pain point × module × độ phủ × bằng chứng
4. Gap vs roadmap (theo giai đoạn)
5. Hotspot doc/code mỏng
6. So đối thủ + pattern ngành
7. Cơ hội ưu tiên (neo pain point + phase + effort)
8. Open Questions [Cần PO review]
9. Nguồn (doc/ID đã đọc)
```
