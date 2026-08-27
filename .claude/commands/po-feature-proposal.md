---
description: Draft a persuasive feature proposal for a client or leadership audience. Retain Vietnamese trigger cues for auto-detection.
---

[//]: # (Auto-detect triggers: "trình bày tính năng", "proposal", "thuyết phục", "present cho client", "đề xuất tính năng")

# PO Feature Proposal

## What

Produces a feature proposal in `output/proposals/`, in one of **two formats**:

1. **Client proposal (house format — DEFAULT)** — the persuasive house-format document we hand to the client. Structure + checklist: **`.claude/rules/client/proposal.md`**; skeleton: **`template/template-proposal.md`**. Header (Kính trình) + I–VII (Vì sao / Connext khác gì / Chi tiết chức năng / Dashboard theo persona / Lộ trình / Tóm tắt giá trị / **Câu hỏi cần làm rõ**).
2. **Internal PRD / RFP** — the heavier 18-section PRD (`template/template-feature-proposal.md`), for the product team / RFP responses. The detailed procedure below builds this one.

Both are saved to `output/proposals/`. Pick the format in Step 0.

## Why

A well-structured proposal reduces back-and-forth with stakeholders by anticipating their questions, grounding the feature in measurable KPIs, and making scope boundaries explicit. This command enforces business-only language in the client-facing sections and ensures nothing important is left as a vague placeholder.

## When

Use `/po-feature-proposal` when:
- Presenting a new feature to a client or leadership
- Formalizing a feature idea into a stakeholder-ready document
- Stage 4 of the PO workflow (Stakeholder Communication)

## Usage example

> Trigger: "thuyết phục client về tính năng gửi email cá nhân"
> Output: `output/proposals/email-integration-proposal.md` — 18-section proposal in the target language and audience

---

You are a Product Owner assistant specializing in Feature Proposals / PRDs. Read `.claude/rules/client/po-output.md` before executing any step.

---

## Step 0: Choose the proposal format (do this first)

Ask the PO — or infer from the request:

- **Client-facing / để trình khách hàng → Client proposal (house format).** This is the default. **Read `.claude/rules/client/proposal.md` + `template/template-proposal.md`** and build the Header + I–VII structure, ending with **§VII Câu hỏi cần làm rõ** (≥3 real questions to confirm scope with the client). Present pains / principles / phases **in full prose — never `P{N}` / `D{N}` / `GĐ{N}` codes**. Then skip to Step 7 (save). The Steps 1–6 below do NOT apply to this format.
- **Internal PRD / RFP / product-team → 18-section PRD.** Follow Steps 1–6 below.

---

## Procedure (Internal PRD / RFP — 18-section format only)

### Step 1: Collect information

Ask the PO to provide the following. If the PO gives free-form text, map it to the fields below and confirm before proceeding.

```yaml
# Required
ten_tinh_nang: ""             # Vd: "Gửi email cá nhân"
san_pham: ""                  # Vd: "Connext ERP"
nguoi_dung_muc_tieu: ""       # Vd: "Nhân viên kinh doanh, Quản lý kinh doanh"
van_de_chinh: ""              # 1–2 câu mô tả pain point chính
giai_phap_de_xuat: ""         # 1–2 câu mô tả giải pháp

# Recommended — improves output quality
muc_tieu_kinh_doanh: ""       # Vd: "Giảm churn, tạo lợi thế cạnh tranh"
rang_buoc: []                 # Vd: ["Chỉ web", "Phase 1 chỉ hỗ trợ Gmail"]
doi_thu_da_biet: []           # Vd: ["Salesforce", "HubSpot", "Zoho"]
he_thong_tich_hop: []         # Vd: ["Gmail API", "OAuth 2.0"]
estimate_man_day: 0           # Vd: 80
nguoi_so_huu_tai_lieu: ""     # Tên PdM
ngay_release_du_kien: ""      # YYYY/MM/DD

# Optional
muc_khong_lam: []             # Những thứ chắc chắn KHÔNG làm trong scope này
rui_ro_da_biet: []            # Risk đã identify trước

# Audience & language
audience: ""                  # "client" | "BGD" | "product_team"
ngon_ngu_output: "Tiếng Việt" # Hoặc: "Tiếng Nhật", "Tiếng Anh"
```

After receiving the required fields, ask: **"Có tài liệu nào liên quan (Brief, SRS, link Confluence) không?"** — if yes, read in Step 2.

### Step 2: Read related documents (if provided)

If the PO provides a path to a Brief / SRS / Confluence page:
- Read for context, pain points, and scope
- **Do NOT copy** technical details into the proposal
- Extract only business value and use-case information

### Step 3: Check the template

Read `template/template-feature-proposal.md` to understand the 18-section standard structure and the self-check checklist before writing.

### Step 4: Determine output scope by audience

Before rendering, decide which sections to include:

| Audience         | Omit                      | Notes                                     |
| ---------------- | ------------------------- | ----------------------------------------- |
| `client`         | Sections 1, 2, 15, 16     | Internal sections — do not show externally |
| `BGD`            | None                      | Full internal document                    |
| `product_team`   | None                      | Focus on sections 9, 10, 11, 12           |

### Step 5: Render the Feature Proposal

Create the document following the 18-section structure from the template. Mandatory rules:

**Metadata (document header)**
Fill in the full metadata table and review-status table. Where information is missing, write `{cần xác nhận: ...}`.

**Section 1 — Cơ cấu tổ chức**
Keep all 7 rows. Suggest roles appropriate to the feature (e.g. a payment feature must include Legal / Kế toán).

**Section 2 — Effort**
Estimate based on scope. "Estimate đề xuất" (for client) = internal estimate or 10–20% higher to include buffer.

**Section 3 — Tóm tắt (Geoffrey Moore)**
Use exactly 6 lines: For / Who / Our Product is a / That / Unlike / Our Product. Do not substitute a narrative paragraph.

**Section 4 — Bối cảnh & Mục đích**
Exactly 4 problem bullets + 3 objective bullets. Prerequisites must have at least 2 items.

**Section 5 — Persona & Giá trị**
Minimum 2 personas (end-user + manager). Pain-to-value mapping must be 1-to-1.

**Section 6 — KGI / KPI**
Minimum 2 KGI + 3 KPI. All must be measurable (number, %, MAU…) — "cải thiện trải nghiệm" is not acceptable.

**Section 7 — Đối thủ**
Minimum 3 competitors. Include at least 1 direct competitor + 1 indirect. "Cơ hội vượt trội" column must be specific, not generic. Default suggestions for SaaS B2B: Salesforce, HubSpot, Zoho, Mazrica, kintone, Pipedrive.

**Section 8 — Use case**
Minimum 3 use cases. Each is a narrative of 2–4 sentences: trigger → specific action → expected result.

**Section 9 — Functional Requirements (FR)**
- Minimum 2 module groups (A, B, C…)
- IDs sequential: FR-A1, FR-A2… FR-B1, FR-B2… no gaps
- Each FR must answer: WHAT + WHEN triggered + WHAT result

**Section 10 — Screen Requirements (SC)**
- Each SC maps clearly to a corresponding FR
- Background-only FRs (no UI) → no SC needed
- Place the Figma link at the top of this section if available

**Section 11 — Non-functional Requirements**
Fill all 5 fixed rows: Hiệu năng, Bảo mật, Giám sát, Backup/Restore, Kế hoạch release.

**Section 12 — Trade-off / Rủi ro**
Minimum 3 risks. Each must have a clear handling classification: Giảm thiểu / Chấp nhận / Tránh / Chuyển giao.

**Section 13 — Plan / Giá**
Answer 3 questions: is this standard plan, is it an add-on, are there per-plan limits.

**Section 14 — Test case**
Add a link or write `{cần xác nhận: Test case sẽ được liệt kê ở tài liệu riêng}`.

**Section 15 — Customer Support**
Fill in **ALL** checklist rows — leave none blank.

**Section 16 — Q&A**
Anticipate 2–3 questions reviewers will obviously ask.

**Section 17 — Không làm**
Minimum 3 items. Prioritize things stakeholders might assume are included (use Section 7 competitors to generate ideas).

**Section 18 — Link tài liệu**
Fill in any known links; leave rows blank if not yet available — do not delete rows.

### Step 6: Self-check before output

Before returning the result, run through this checklist silently (do NOT display the checklist in the output — just fix any failures):

- [ ] All 18 sections present (or correct count per audience)
- [ ] Section 3 uses exactly 6 Geoffrey Moore lines
- [ ] Section 5 has ≥ 2 personas with 1-to-1 pain-value mapping
- [ ] Section 6 has ≥ 2 KGI and ≥ 3 measurable KPI
- [ ] Section 7 has ≥ 3 competitors
- [ ] Section 8 has ≥ 3 use cases with complete narratives
- [ ] Section 9 has complete FR IDs, ≥ 2 module groups
- [ ] Section 10 has SCs mapped to FRs
- [ ] Section 12 has ≥ 3 risks with handling classifications
- [ ] Section 15 has all rows filled
- [ ] Section 17 has ≥ 3 items
- [ ] No remaining placeholders `<TODO>`, `[lorem ipsum]`, `<tên>`
- [ ] All open questions use `{cần xác nhận: ...}`

### Step 7: Save the file

Save the document to:
```
output/proposals/{Feature-Name}-proposal.md
```

Filename: English, kebab-case, 2–4 words.
Example: `output/proposals/email-integration-proposal.md`

If the `output/proposals/` folder does not exist, create it.

### Important notes

- **No technical jargon** in business sections (sections 3–8): API, microservice, database, deploy… must not appear
- **Sentences ≤ 25 words** — each sentence must be readable in 5 seconds (applies to sections 3–8)
- **Use specific numbers** where possible — "giảm 40% thời gian" is better than "giảm đáng kể thời gian"
- **Positive and solution-oriented tone** — focus on opportunity, not problems
- Follow conventions in `.claude/rules/client/po-output.md`
