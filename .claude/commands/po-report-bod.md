---
description: Internal quarterly report for the Board of Directors (Ban Giám Đốc): KPIs, business impact, risks, and decisions requiring approval. Retains Vietnamese trigger cues for auto-detection.
---

[//]: # (Mục đích: Báo cáo nội bộ theo quý cho Ban Giám Đốc)
[//]: # (Auto-detect triggers: "báo cáo BOD", "báo cáo quý", "quarterly report", "report cho ban giám đốc", "báo cáo nội bộ quý")

# PO Report — BOD (Ban Giám Đốc)

## What

A structured quarterly internal report for the Board of Directors covering: progress against committed objectives, KPIs and measurable metrics, open risks with mitigations, next-quarter priorities, and any decisions requiring BOD approval.

## Why

Leadership needs a dense, actionable snapshot — not a status dump. This command turns the PO's raw input into an executive-grade document that can be read in 5 minutes and acted on immediately.

## When

Use at the end of each quarter, or whenever the PO needs to brief the BOD on product progress and forward priorities.

## Usage example

> "Giúp tôi viết báo cáo BOD quý 2 năm 2025."

→ Claude asks the 8 collection questions, reads the BOD report template, computes completion rate, renders the full report, and saves it to `output/reports/bod/BOD-Q2-2025.md`.

---

## Procedure

Read `.claude/rules/client/po-output.md` before executing any step.

### Step 1 — Collect information

Ask the PO (one pass, all questions):

1. **Which quarter and year?** (e.g. Q2 2025)
2. **What objectives were committed at the start of this quarter?** (list of features/objectives)
3. **What was shipped this quarter?** List completed items.
4. **What was NOT completed?** List unfinished items and a brief reason for each.
5. **KPIs and metrics:** Is there measurable data? (e.g. features shipped, % completion, user adoption if available)
6. **Open risks:** Issues the BOD needs to know about.
7. **Next quarter plan:** Priorities and resources required.
8. **Decisions for BOD approval:** Anything requiring sign-off?

### Step 2 — Read the template

Read `template/template-report-bod.md` to get the standard structure.

### Step 3 — Calculate overall completion rate

Based on committed vs. shipped features, compute the completion percentage. If data is insufficient, ask the PO for clarification.

### Step 4 — Render the BOD Report

```
# BÁO CÁO SẢN PHẨM Q{N} {YYYY}

**Ngày báo cáo:** {DD/MM/YYYY}
**Người báo cáo:** {Tên PO}

---

## 1. Tổng quan tiến độ

**Mục tiêu Q{N}:**
- {Objective/feature đã cam kết 1}
- {Objective/feature đã cam kết 2}

**Kết quả:**

| | Danh sách |
|---|---|
| ✅ Đã đạt | {Feature/milestone đã hoàn thành} |
| ❌ Chưa đạt | {Feature/milestone chưa xong + lý do 1 câu} |

**% hoàn thành tổng thể: {X%}**

---

## 2. KPI & Metrics

| Chỉ số | Mục tiêu Q{N} | Thực tế | Đánh giá |
|---|---|---|---|
| Features shipped | {X} | {Y} | ✅ / ⚠️ / ❌ |
| {Metric khác nếu có} | {Mục tiêu} | {Thực tế} | {Đánh giá} |

{Nếu không có đủ metrics, ghi rõ: "Đang thiết lập hệ thống đo lường, sẽ có đầy đủ từ Q{N+1}"}

---

## 3. Rủi ro & Vấn đề đang mở

| Rủi ro | Mức độ | Hướng xử lý |
|---|---|---|
| {Rủi ro 1} | Cao / Trung bình / Thấp | {Biện pháp đang thực hiện} |
| {Rủi ro 2} | ... | ... |

*Nếu không có rủi ro nghiêm trọng, ghi: "Không có rủi ro nghiêm trọng cần escalate trong Q{N}."*

---

## 4. Kế hoạch Q{N+1}

**Top priorities (theo thứ tự ưu tiên):**
1. {Priority 1} — {Lý do ưu tiên cao}
2. {Priority 2}
3. {Priority 3}

**Resource cần thiết:**
{Nếu cần điều chỉnh nhân sự, budget, hay công cụ → đề cập ở đây. Nếu không có thay đổi → bỏ mục này.}

**Dependencies quan trọng:**
- Phụ thuộc vào: {Đội/phòng ban/bên ngoài}
- Rủi ro nếu dependency bị delay: {Tác động cụ thể}

---

## 5. Đề xuất cho BOD

{Những quyết định cần BOD approve hoặc support. Mỗi đề xuất trên một dòng, rõ ràng và actionable.}

- **Đề xuất {N}:** {Nội dung} — {Lý do cần BOD quyết định}

*Nếu không có đề xuất đặc biệt → bỏ section này.*
```

### Step 5 — Save the file

Save to:
```
output/reports/bod/BOD-Q{N}-{YYYY}.md
```

Example: `output/reports/bod/BOD-Q2-2025.md`

Create `output/reports/bod/` if it does not exist.

### Writing guidelines

- **Executive-level tone** — BOD reads in 5 minutes; content must be dense and actionable.
- **Specific numbers** — avoid vague language like "nhiều", "đáng kể", "một số".
- **No technical jargon** — sprint, backlog, CI/CD, API do not appear in this report.
- **Short sentences** — each sentence ≤ 20 words.
- **Every risk must come with a mitigation** — do not list problems without proposed actions.
- **Every proposal must be actionable** — BOD needs to know exactly what to decide.
- Follow all formatting conventions in `.claude/rules/client/po-output.md`.
