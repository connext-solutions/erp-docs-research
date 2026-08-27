---
description: Section structure + review checklist for client feature proposals (house format) — Kính trình header + I–VII, including an Open Questions section to gather client requirements.
paths:
  - "**/output/proposals/**"
---

# 📑 PROPOSAL STRUCTURE — Client Feature Proposal (Connext)

## What

The standard section structure for a **client-facing feature proposal** in `output/proposals/` — the persuasive document we hand to the client. This is the **"house format"** the existing client proposals already use; this rule makes it a contract with a gradeable checklist, the way `authoring/srs.md` and `authoring/brd.md` do for specs.

Language, audience rules, forbidden technical/vague words, and the ≤25-word sentence limit are owned by `client/po-output.md` (loads on the same file). This rule owns the **section order + the Open Questions requirement**.

> **This is NOT the 18-section PRD** in `template/template-feature-proposal.md` — that heavier template is an **internal PRD / RFP** artifact (different audience). A client proposal uses the structure below. See `client/po-output.md` (file-structure table) for which template maps to which artifact.

### Section order (required, in this order)

| # | Section | Required? | Content |
|---|---|---|---|
| — | **Header (Kính trình)** | ✅ | `# ĐỀ XUẤT MODULE …` → `## Kính trình: {Khách hàng}` → **Đơn vị tư vấn**, **Ngày phát hành**, **Phiên bản**, **Phạm vi** — **mỗi trường trên một dòng riêng** (cách nhau bằng dòng trống để render thành 4 dòng). |
| I | **Vì sao cần {module} ngay bây giờ?** | ✅ | The client's real pains, in plain business prose (NO `P{N}` codes). A `# / Vấn đề / Hệ quả` table (3–4 rows) + a `> Nhận định chung` synthesis line naming what the system should do. |
| II | **Connext giải quyết khác gì?** | ✅ | 3–4 **Khác biệt** sub-sections (`### Khác biệt N — …`), each a differentiator in prose (the design principles spoken plainly, NO `D{N}` codes). May include a small ASCII data-flow sketch + a `> Lưu ý phạm vi` boundary note. |
| III | **Chi tiết chức năng** | ✅ | `Tính năng | Mô tả` feature table, each row a real capability tied to a pain. **+ a `Không làm (ngoài phạm vi …)` block** (≥2 items) to lock scope. |
| IV | **Dashboard theo persona** | ⬜ (module proposals; umbrella/overview omits → renumber) | Per involved persona (link to `personas/`): a 3-column table `Ô thông tin (widget) | Chỉ số / Nội dung | Bấm vào xem` + a wireframe reference line. **No `Vấn đề` / `GĐ` code columns**. |
| V | **Lộ trình triển khai** | ✅ | Phased rollout in **plain client language** — `Đợt 1 / Đợt 2 / …` (NOT `GĐ{N}` codes, NOT the internal phase codenames). + a **Phụ thuộc giữa các module** block (data-flow, plain words). |
| VI | **Tóm tắt giá trị mang lại** | ✅ | `Hiện tại | Sau khi có {module}` before/after table (4–6 rows). The persuasive closer. |
| VII | **Câu hỏi cần làm rõ với Quý Công ty** (Open Questions) | ✅ | Requirements-gathering section — see below. The last numbered section. |
| — | **Footer** | ✅ | Tagline + `**Liên hệ tư vấn:**` + `*Tài liệu đề xuất — Phiên bản X — dd/mm/yyyy*`. |

### §VII Open Questions — gather the requirement from the client (required)

Every client proposal ends with **"VII. Câu hỏi cần làm rõ với Quý Công ty"** — a short, polite list of the things we still need the client to confirm so scope and requirements are nailed before sign-off. It doubles as a **requirements-gathering tool** and a **next-step invitation** (it opens a conversation rather than presuming).

- Frame each as a **real, answerable question** the client can decide on — about scope, data, process, integration, or priority. Group by topic when there are many (e.g. `**Phạm vi & dữ liệu**`, `**Quy trình & phân quyền**`, `**Ưu tiên triển khai**`).
- **≥3 questions**, each ≤ 25 words, no jargon. Phrase respectfully ("Quý Công ty mong muốn…?", "…có cần…không?").
- Each question should reduce a real ambiguity in §III/§IV/§V — not filler. If a feature row or a rollout item rests on an assumption, that assumption becomes a question here.
- This is the client-facing cousin of an SRS's §13 Open Questions: in a spec they're internal; in a proposal they are addressed **to the client**.

## Why

Without a codified structure, each proposal drifts (the referenced 18-section PRD template never matched the 7-part house format we actually ship), and there is no checklist a reviewer can grade against. Fixing the structure keeps every client proposal consistent and on-message. The Open Questions section closes the biggest gap in the old format: a proposal that only *tells* leaves requirements unconfirmed — adding an explicit "what we need you to clarify" section turns the proposal into a two-way requirements-gathering step and shortens the path to a correct scope.

## When

Loads when any file under `**/output/proposals/**` is in play. Read alongside `client/po-output.md` (language / audience / forbidden words / validation). Use the skeleton in `template/template-proposal.md`.

## Example

A module proposal opens `# ĐỀ XUẤT MODULE QUẢN LÝ THUẾ` → `## Kính trình: Công ty TNHH Nông Lâm Sản Xanh` (with Đơn vị tư vấn / Ngày / Phiên bản / Phạm vi) → **I. Vì sao** (pain table, no codes) → **II. Connext giải quyết khác gì** (Khác biệt 1–4) → **III. Chi tiết chức năng** (+ Không làm) → **IV. Dashboard theo persona** (Kế toán / TP Tài chính / BOD) → **V. Lộ trình** (Đợt 1–3) → **VI. Tóm tắt giá trị** → **VII. Câu hỏi cần làm rõ**, e.g.:

> **VII. Câu hỏi cần làm rõ với Quý Công ty**
> - Quý Công ty kê khai thuế theo tháng hay theo quý cho từng sắc thuế?
> - Việc hoàn thuế GTGT hàng xuất khẩu hiện do bộ phận nào phụ trách, theo lô hay theo kỳ?
> - Ai là người ký duyệt tờ khai trước khi nộp — Kế toán trưởng hay Ban Lãnh Đạo?

## Review checklist (reviewer grades Pass/Fail)

- [ ] **Header (Kính trình)** present with Đơn vị tư vấn + Ngày phát hành + Phiên bản + Phạm vi — **each on its own line** (blank line between, so they render as 4 lines).
- [ ] Sections in order: **I → II → III → (IV) → V → VI → VII** (IV present for module proposals; umbrella renumbers).
- [ ] **§I** pains in plain client language; `# / Vấn đề / Hệ quả` table; each pain has a consequence; **no `P{N}` codes**.
- [ ] **§II** differentiators as prose `### Khác biệt N — …`; **no `D{N}` codes**.
- [ ] **§III** has a `Tính năng | Mô tả` table **and** a `Không làm (ngoài phạm vi)` block (≥2 items).
- [ ] **§IV** (when present) dashboard table is `Ô thông tin | Chỉ số / Nội dung | Bấm vào xem` — **no `Vấn đề` / `GĐ` code columns**; each persona links to `personas/`.
- [ ] **§V** rollout uses plain `Đợt N` language — **no `GĐ{N}` codes, no internal phase codenames**; has a module-dependency block.
- [ ] **§VI** `Hiện tại | Sau khi có …` before/after table.
- [ ] **§VII Open Questions present**, addressed to the client, **≥3 real answerable questions**, grouped when many, each ≤ 25 words.
- [ ] No forbidden technical / vague-without-number language; sentences ≤ 25 words (per `client/po-output.md`).

## Common mistakes

- ❌ Using the 18-section internal PRD (`template-feature-proposal.md`) for a client proposal. ✅ The house format above.
- ❌ A dashboard table with `Vấn đề` / `GĐ` columns. ✅ `Ô thông tin | Chỉ số / Nội dung | Bấm vào xem`.
- ❌ `## VII. Câu hỏi cần làm rõ` left empty or `{TBD}`. ✅ ≥3 real questions that resolve a genuine ambiguity in §III/§IV/§V.
- ❌ Ending on questions that read as "we don't know what to build." ✅ Frame as confirming scope + inviting the client's input.

## Related rules

- `client/po-output.md` — language / audience / forbidden words / ≤25-word rule / validation checklist (loads on the same file).
- `template/template-proposal.md` — the fill-in skeleton for this structure.
- `template/template-feature-proposal.md` — the **heavier 18-section internal PRD / RFP** variant (different audience — not the client house format).
- `core/links.md` — link/anchor conventions; trình bày theo template + ví dụ chuẩn của loại doc.
