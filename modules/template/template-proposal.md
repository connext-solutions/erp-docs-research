# ĐỀ XUẤT MODULE {TÊN MODULE}

## Kính trình: {Tên khách hàng}

**Đơn vị tư vấn:** Công ty TNHH Connext Solutions

**Ngày phát hành:** {dd/mm/yyyy}

**Phiên bản:** {X.Y}

**Phạm vi:** {1 dòng mô tả phạm vi module}

> Template cho **client feature proposal** (house format). Cấu trúc + checklist: `.claude/rules/client/proposal.md`. Ngôn ngữ/đối tượng: `.claude/rules/client/po-output.md`. **Không** dùng mã `P{N}` / `D{N}` / `GĐ{N}` trên trang — trình bày bằng lời (xem `core/north-star.md`). Đây KHÔNG phải PRD 18 mục (`template-feature-proposal.md` — bản nội bộ).

---

## I. VÌ SAO CẦN {MODULE} NGAY BÂY GIỜ?

{Đoạn dẫn: bối cảnh khách hàng + hiện trạng}. Connext ghi nhận **{N} vấn đề**:

| # | Vấn đề | Hệ quả |
| --- | --- | --- |
| 1 | **{Tên vấn đề}** — {mô tả ngắn, bằng lời, không mã}. | {hệ quả nếu không giải quyết}. |
| 2 | **{…}** | {…} |
| 3 | **{…}** | {…} |

> **Nhận định chung:** {1–2 câu — dữ liệu đã có sẵn ở đâu; việc cần làm là gì}.

---

## II. CONNEXT GIẢI QUYẾT KHÁC GÌ?

### Khác biệt 1 — {tên lợi thế, bằng lời}

{Giải thích — nguyên tắc thiết kế nói bằng lời, không mã `D{N}`}.

### Khác biệt 2 — {…}

{…}

### Khác biệt 3 — {…}

{…}

> **Lưu ý phạm vi:** {ranh giới — module này làm gì / không làm gì / dữ liệu do khối nào sở hữu}.

---

## III. CHI TIẾT CHỨC NĂNG

| Tính năng | Mô tả |
| --- | --- |
| {Tên chức năng} | {mô tả gắn với một vấn đề ở §I}. |
| {…} | {…} |

**Không làm (ngoài phạm vi phiên bản này):**

- {Việc 1 — lý do, để khóa scope}.
- {Việc 2 — …}.

---

## IV. DASHBOARD THEO PERSONA

> Chỉ có ở proposal theo module (proposal tổng quan bỏ mục này và đánh số lại). Mỗi ô bấm vào xem chi tiết được.

### 4.1 Dashboard — {Vai trò}

> Persona: chèn link tương đối tới `personas/PERSONA.ERP-{Persona}.md` (ví dụ `[Kế toán](../personas/PERSONA.ERP-Accountant.md)` khi file ở `output/proposals/`).

Mục tiêu: {1 dòng}.

| Ô thông tin (widget) | Chỉ số / Nội dung | Bấm vào xem |
| --- | --- | --- |
| {Widget} | {chỉ số / nội dung} | {drill-down} |

> Wireframe (Figma): *bản phác thảo sẽ được vẽ trong file Figma Wireframe v2 ở bước thiết kế.*

---

## V. LỘ TRÌNH TRIỂN KHAI

```
ĐỢT 1:
   ├─ {hạng mục}
   └─ {hạng mục}

ĐỢT 2:
   └─ {hạng mục}
```

**Phụ thuộc giữa các module (dữ liệu tự chảy):**

- **{Module A} → {Module này}:** {dữ liệu gì cung cấp cho cái gì}.
- **{Module này} → {Module B}:** {…}.

---

## VI. TÓM TẮT GIÁ TRỊ MANG LẠI

| Hiện tại | Sau khi có module {Module} |
| --- | --- |
| {tình trạng hiện tại} | {giá trị sau khi có} |
| {…} | {…} |

---

## VII. CÂU HỎI CẦN LÀM RÕ VỚI QUÝ CÔNG TY

> Một số điểm Connext mong Quý Công ty xác nhận để chốt phạm vi và làm rõ yêu cầu trước khi triển khai.

**{Nhóm 1 — ví dụ: Phạm vi & dữ liệu}**

- {Câu hỏi thực tế, ≤ 25 từ, trả lời được — gỡ một giả định trong §III/§IV/§V}?
- {…}?

**{Nhóm 2 — ví dụ: Quy trình & phân quyền}**

- {…}?

---

*Connext Solutions — Đồng hành cùng doanh nghiệp nông nghiệp Việt Nam trong hành trình số hóa vận hành*

**Liên hệ tư vấn:** [contact@connext-solutions.com](mailto:contact@connext-solutions.com)

---

*Tài liệu đề xuất — Phiên bản {X.Y} — {dd/mm/yyyy}*
