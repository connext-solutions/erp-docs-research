---
name: write-report
description: "Gather inputs (survey notes, interviews, Confluence, Jira, local files) and synthesize an executive-level report for BOD or clients. Typical Vietnamese triggers: 'viết báo cáo khảo sát', 'phân tích hiện trạng', 'trình Ban Lãnh Đạo', 'báo cáo cho khách hàng', 'tổng kết giai đoạn', 'báo cáo gap analysis'."
---

# Write Executive Report — Connext BA

## What

Synthesizes scattered information from multiple sources (survey minutes, Confluence pages, Jira tickets, local files, interview notes) into a **professional executive-level report** addressed to BOD or clients, suitable for strategic decision-making.

## Why

Scattered raw data — field surveys, Jira history, meeting notes — cannot be handed to leadership directly. This skill structures and elevates that data into a report that a non-technical executive can read in 5 minutes, act on, and approve. Every finding comes with a sourced recommendation; every recommendation includes a business impact estimate.

## When

Use whenever a polished stakeholder-facing document is needed: after a field survey, before proposing a new solution, at the end of a phase, or when leadership needs a gap or feasibility analysis. The report is always written for an executive audience — BOD, client management, or a specific named stakeholder.

**When NOT to use:**
- Need to compare solution options with a recommendation → use `/rnd`.
- Need to write a feature spec → use `/write-srs-spec`.
- Need to produce a product insight from internal specs → use `/product-insight`.

## Usage example

Trigger: "Viết báo cáo khảo sát hiện trạng khách hàng sau buổi làm việc."
Output: a complete executive report with cover, Executive Summary, findings, risk table, recommendations with ROI estimates, and an appendix — ready to share with the client's leadership team.

---

## PROCEDURE

### Writing principles (MANDATORY)

- **Formal executive tone:**
  - Formal address forms: *Quý Công ty, Ban Lãnh Đạo, Quý Khách hàng* — never casual ("khách", "sếp", "anh/chị").
  - Complete sentences with a subject. Standard phrasing: *"Căn cứ vào…", "Trên cơ sở khảo sát…", "Chúng tôi đề xuất…", "Kính trình Quý Lãnh Đạo xem xét…"*
- **Business + strategic vocabulary:**
  - Business terms are allowed: *ROI, KPI, OKR, SLA, governance, roadmap, milestone, stakeholder, time-to-market*.
  - Avoid raw technical jargon (API, schema, cascade, foreign key, …) in executive sections — move those to an appendix if required.
- **Clear, presentation-ready structure:** prefer tables, Mermaid diagrams, and layered bullets.
- **Sourced claims:** every assertion cites a source (Confluence page, file name, interview date).
- **Every problem paired with a recommended action**, quantified where possible (cost, timeline, expected ROI).
- **Positive, advisory tone:** present problems alongside improvement opportunities — never purely critical.

### Report types supported

| Type | When to use | Audience |
|---|---|---|
| Báo cáo khảo sát khách hàng | After a field interview or survey | Internal BOD + Client |
| Báo cáo phân tích hiện trạng | Before proposing a new solution | BOD + Client PM |
| Báo cáo đề xuất giải pháp | Presenting options to a client | Client leadership |
| Báo cáo tổng kết giai đoạn/module | After completing a phase | BOD + Stakeholders |
| Báo cáo phân tích chênh lệch (Gap Analysis) | Current state vs target | BOD + PM |
| Báo cáo nghiên cứu khả thi (Feasibility) | Investment / deployment decision | BOD |

### Step 1 — Identify type & gather information

- Confirm with the user: **report type**, **target audience** (internal BOD / client leadership / named stakeholder), **objective** (seek approval / progress update / investment recommendation).
- Confluence/Jira → read via read-only tools (per CLAUDE.md). Local files → read from workspace.
- List all sources in the "Cơ sở lập báo cáo" section.

### Step 2 — Analyze & structure content

Before writing, produce an **internal analysis note** (for the BA only — not part of the final report):
- Key information gathered.
- Contradictions or data gaps.
- Confidence level per source.
- Proposed outline.

### Step 3 — Draft the report (standard executive structure)

```
TRANG BÌA
   - Tên báo cáo, mã hiệu, phiên bản
   - Đơn vị lập, đơn vị nhận
   - Ngày phát hành, mức độ bảo mật

1. Thông tin báo cáo
   - Đơn vị thực hiện, người soạn thảo, người duyệt
   - Đối tượng trình, ngày phát hành
   - Cơ sở lập báo cáo (nguồn dữ liệu)

2. Tóm tắt điều hành (Executive Summary) — tối đa 1 trang
   - Bối cảnh trong 2–3 câu
   - 3–5 phát hiện/kết quả chính
   - 2–3 khuyến nghị ưu tiên
   - Tác động tài chính/kinh doanh dự kiến (nếu có)

3. Bối cảnh & Mục tiêu báo cáo
   - Lý do thực hiện
   - Phạm vi (in-scope / out-of-scope)
   - Mục tiêu cần đạt

4. Nội dung chính (thay đổi theo loại báo cáo)
   - Hiện trạng / Kết quả khảo sát / Phân tích chênh lệch
   - Trình bày kèm số liệu, bảng, biểu đồ Mermaid

5. Phân tích Vấn đề & Rủi ro
   - Bảng: Vấn đề | Mức độ ảnh hưởng (Cao/TB/Thấp) | Nguyên nhân gốc rễ | Tác động kinh doanh

6. Khuyến nghị & Lộ trình triển khai
   - Bảng: Khuyến nghị | Ưu tiên | Giai đoạn | Effort/Chi phí dự kiến | Lợi ích kỳ vọng (ROI)
   - Roadmap dạng timeline (Mermaid gantt nếu phù hợp)

7. Phụ lục
   - 7.1. Dữ liệu chi tiết
   - 7.2. Phụ lục kỹ thuật (nếu cần — đặt thuật ngữ tech ở đây)
   - 7.3. Open Questions

8. Kết luận & Kiến nghị
   - Tóm lại 3 ý chính
   - Kiến nghị cụ thể trình BOD/Khách hàng phê duyệt
   - Lời cảm ơn (đối với báo cáo gửi khách hàng)
```

### Step 4 — Editorial review before output

- Re-read from the perspective of a BOD member or client — they have 5 minutes; does the Executive Summary give them enough to decide?
- **Tone:** formal address forms; complete sentences; standard phrasing (*"Trên cơ sở…", "Chúng tôi đề xuất…"*).
- **Content:** every problem has a recommendation; every recommendation has a source; numbers are consistent across sections.
- **Terminology:** raw tech terms (API, schema, cascade, …) moved to the technical appendix; business terms (ROI, KPI, roadmap, …) used in the right context.
- Tag `[Cần xác nhận]` on any unconfirmed data point so the BA can verify before sending.

## Output file naming

Follow `rules/core/doc-naming.md`. Examples:

- `RPT.CDB.survey-round1.md` — client CDB survey report, round 1
- `RPT.ERP.AM.gap-analysis.md` — gap analysis report for module AM
- `RPT.ERP.HRM.phase1-summary.md` — phase 1 summary report for HRM

Save in the appropriate workspace folder (client folder or `Connext_data/Output/`).
