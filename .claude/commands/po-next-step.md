---
description: Identify the next steps for a business situation, with prioritization and red flags. Retain Vietnamese trigger cues for auto-detection.
---

[//]: # (Auto-detect triggers: "tiếp theo làm gì", "sau khi X thì sao", "next step", "bắt đầu từ đâu",)
[//]: # ("phải làm gì tiếp", "không biết bước tiếp theo")

# PO Next Step

## What

Takes a described business situation and produces:
- A prioritized table of next steps (owner, estimated time, dependencies)
- Red flags — commonly overlooked risks, legal issues, and underestimated dependencies
- Reference sources (best practice, Confluence, related SRS/BRD)

Optionally saved to `output/next-steps/{Situation}-{YYYY-MM-DD}.md`.

## Why

When a PO is mid-flow on a situation (post-meeting, post-decision, mid-feature), it is easy to miss critical dependencies or legal requirements. This command synthesizes from four sources — industry best practice, internal Confluence process docs, the product pipeline in `erp-docs/`, and the current conversation — to surface what is likely to be missed.

## When

Use `/po-next-step` when:
- Unsure what to do after a decision, meeting, or milestone
- Needing a structured checklist before starting a new workstream
- Coming out of `/po-brainstorm` or `/po-meeting-notes` and wanting to plan concrete actions

## Usage example

> Trigger: "tiếp theo làm gì sau khi client approve proposal thanh toán?"
> Output: Prioritized next-steps table + Red flags + Reference sources

---

Before starting, read `.claude/rules/client/po-output.md` to apply the correct language and abstraction level.

---

## Procedure

### Step 1 — Confirm the situation

The PO describes the situation. If clarification is needed, ask only what is truly necessary:

- **Domain:** What area does this fall under? (mua sắm / đấu thầu / nhân sự / dự án / vận hành / pháp lý…)
- **Scale / type:** Internal project or with a client? Large or small scope?
- **Special constraints:** Any legal requirements, hard deadlines, or unusual dependencies?
- **What has already been done:** Which steps have already been completed?

Ask at most 3 questions. If the initial description contains enough information, skip the clarification and go straight to synthesis.

---

### Step 2 — Synthesize from 4 sources

Search **in parallel** from the following sources:

**Source 1: Industry best practice (WebSearch + WebFetch)**
Search for: `[domain] + [situation] + "next steps" OR "process" OR "checklist"`
Prefer results from: professional organizations, Vietnamese law/regulations, industry-standard documentation.

**Source 2: Connext internal process (Atlassian MCP — read-only)**
Use `searchConfluenceUsingCql` to find documents related to the situation.
Use `getConfluencePage` to read detail if a relevant page is found.

**Source 3: Product pipeline (erp-docs)**
Scan SRS/BRD files in the repo related to the domain or situation.
Check: is there already a feature supporting this situation? What is its current status?

**Source 4: PO input in this session**
Synthesize all information the PO has mentioned during the conversation.
Connect the pieces to form a complete picture.

---

### Step 3 — Return the result

Present the result in this fixed format:

```
## Bước tiếp theo — [Tên tình huống]

### Theo thứ tự ưu tiên:
| # | Bước | Người thực hiện | Thời gian ước tính | Phụ thuộc vào |
|---|---|---|---|---|
| 1 | [Bước quan trọng nhất / urgent nhất] | [Owner gợi ý] | [X ngày/tuần] | [Điều kiện tiên quyết] |
| 2 | [Bước tiếp theo] | | | |
| ... | | | | |

### 🚩 Red Flags — Không được bỏ sót:
- [ ] [Điểm hay bị bỏ qua trong tình huống này — cụ thể]
- [ ] [Điểm pháp lý / rủi ro thường gặp]
- [ ] [Dependency thường bị underestimate]

### Nguồn tham chiếu:
- [Best practice: tên nguồn + URL nếu có]
- [Confluence: tên page nếu tìm thấy]
- [SRS/BRD liên quan nếu có]
```

---

### Step 4 — Hand-off

At the end of the session, ask the PO:

1. *"Bạn muốn lưu kết quả này không?"*
   - If yes → save to `output/next-steps/{Situation}-{YYYY-MM-DD}.md` with the full content above

2. Suggest the most relevant next command (choose 1–2):
   - Long-term planning needed → *"Bạn muốn đưa các bước này vào `/po-roadmap` không?"*
   - Decision needs recording → *"Bạn muốn lưu thành `/po-meeting-notes` không?"*
   - A step requires a new feature → *"Bạn muốn viết brief cho bước này qua `/po-brief-writer` không?"*
   - Stakeholder reporting needed → *"Bạn muốn tóm tắt thành `/po-report-client` hoặc `/po-report-bod` không?"*
