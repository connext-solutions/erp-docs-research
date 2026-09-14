# Module Research Blueprint — {Tên module}

> Bản mô tả nghiên cứu khái quát để PO, BA, Designer, Developer và stakeholder cùng hiểu
> module trước khi breakdown BRD/SRS. Không phải tài liệu thiết kế kỹ thuật hoặc SRS sơ bộ.

## 0. Thông tin tài liệu

| Thuộc tính | Giá trị |
|---|---|
| Module | `{Mã} — {Tên}` |
| Trạng thái | `Đang nghiên cứu / Chờ PO chốt / Đủ cơ sở để BA breakdown` |
| Người phụ trách | `{PO/BA}` |
| Cập nhật | `{YYYY-MM-DD}` |
| Mục tiêu research | `{Điều cần hiểu hoặc quyết định}` |
| BRD dự kiến | `Một BRD cấp module` |

### Cách đọc

- Mọi người đọc §1–7 để hiểu module.
- PO đọc thêm §8 để xem hướng đã chốt và điểm còn mở.
- BA đọc §9 để bắt đầu breakdown feature.
- Khi cần kiểm chứng, mở phụ lục evidence §10.

---

## 1. Module trong 10 phút

### 1.1 Vì sao cần module này?

{Ai đang gặp vấn đề gì, trong hoàn cảnh nào và hậu quả ra sao. Viết tối đa 2–3 đoạn ngắn.}

### 1.2 Module giúp gì?

{Mô tả bằng ngôn ngữ người dùng: module nhận điểm bắt đầu nào, hỗ trợ công việc chính gì và
tạo ra kết quả gì. Không giải thích cách hệ thống triển khai.}

### 1.3 Ai sử dụng?

| Actor | Họ cần hoàn thành việc gì? | Giá trị nhận được |
|---|---|---|
| {Actor} | {Công việc chính} | {Kết quả} |

### 1.4 Phạm vi trong một câu

- **Bắt đầu khi:** {Sự kiện hoặc dữ liệu sẵn sàng}.
- **Kết thúc khi:** {Kết quả nghiệp vụ được tạo/bàn giao}.
- **Module không làm:** {Ranh giới dễ bị hiểu nhầm}.
- **MVP dự kiến:** `[Đề xuất/Quyết định PO]` {Một outcome end-to-end}.

## 2. Bức tranh nghiệp vụ

### 2.1 Hiện tại — AS-IS

{Mô tả ngắn cách người dùng đang làm và 3–5 pain point chính. Không inventory toàn bộ tài liệu
hoặc hệ thống hiện có.}

### 2.2 Mong muốn — TO-BE

{Kể lại hành trình mong muốn từ đầu đến cuối bằng 5–10 bước nghiệp vụ.}

### 2.3 Luồng tổng quát

Câu hỏi sơ đồ trả lời: ai làm gì, theo thứ tự nào và nhận kết quả gì?

```mermaid
flowchart LR
  A["Actor A chuẩn bị"] --> B["Module tiếp nhận"]
  B --> C["Actor B xử lý/kiểm tra"]
  C --> D["Người có thẩm quyền xác nhận"]
  D --> E["Người dùng hoặc module khác nhận kết quả"]
```

## 3. Actor phối hợp thế nào?

| Actor | Việc chính trong luồng | Nhận từ ai? | Bàn giao cho ai? | Điểm cần tránh hiểu nhầm |
|---|---|---|---|---|
| {Actor} | {Trách nhiệm khái quát} | {Actor/nguồn} | {Actor/đích} | {Boundary nếu có} |

Chỉ nêu quyền chi tiết khi thiếu nó sẽ làm người đọc hiểu sai trách nhiệm.

## 4. Module gồm những phần chính nào?

### 4.1 Capability map

Câu hỏi sơ đồ trả lời: các phần chính của module nối với nhau như thế nào?

```mermaid
flowchart LR
  C1["Chuẩn bị/cấu hình"] --> C2["Tiếp nhận dữ liệu"]
  C2 --> C3["Xử lý nghiệp vụ chính"]
  C3 --> C4["Kiểm tra/xác nhận"]
  C4 --> C5["Đầu ra và hậu kỳ"]
```

### 4.2 Danh sách capability

| Capability | Dùng để làm gì? | Ai dùng? | Nằm ở đâu trong luồng? | Kết quả chính |
|---|---|---|---|---|
| `CAP-{MODULE}-01` — {Tên} | {Mục đích} | {Actor} | {Bước} | {Outcome} |

Mỗi capability chỉ nên có một hàng. Chi tiết rule, field, màn hình và acceptance criteria
được BA làm rõ khi viết BRD/SRS.

## 5. Người dùng cần chuẩn bị gì?

### 5.1 Nhóm cấu hình

| Nhóm cần chuẩn bị | Ai phụ trách? | Dùng cho bước nào? | Điều gì còn chưa rõ? |
|---|---|---|---|
| {Nhóm cấu hình, không liệt kê field} | {Actor} | {Capability/bước} | `{Cần xác nhận}` |

### 5.2 Điều kiện để bắt đầu vận hành

- {Dữ liệu hoặc chính sách tối thiểu phải có}.
- {Actor/quyền cần sẵn sàng}.
- {Dependency với module khác}.

## 6. Module nhận gì và tạo ra gì?

| Nhóm thông tin | Đến từ đâu/ai? | Module dùng để làm gì? | Kết quả đi đâu/cho ai? |
|---|---|---|---|
| {Input} | {Nguồn/owner} | {Mục đích nghiệp vụ} | {Output/consumer} |

Không mô tả API, payload, database, field mapping hoặc data model trong blueprint.

## 7. Các tình huống cần mọi người cùng hiểu

| Tình huống | Ai tham gia? | Điều gì xảy ra ở mức khái quát? | Vì sao cần chú ý? | BA cần làm rõ thêm? |
|---|---|---|---|---|
| Happy path | {Actor} | {Luồng chính} | {Giá trị} | {Không/Câu hỏi} |
| Ngoại lệ quan trọng | {Actor} | {Tình huống} | {Ảnh hưởng} | `{Cần xác nhận}` |
| Sau khi hoàn tất | {Actor} | {Điều chỉnh/khiếu nại/hủy nếu có} | {Ảnh hưởng} | `{Cần xác nhận}` |

Chỉ vẽ lifecycle khi trạng thái là phần thiết yếu để hiểu module.

## 8. Hướng sản phẩm và phạm vi

### 8.1 Những gì học được từ research

| Insight | Ý nghĩa với bài toán | Connext đã chọn hướng nào? |
|---|---|---|
| `[Finding]` {Insight} | {Pain point/cơ hội} | Chưa chọn / `DEC-*` |

Không chép lại chi tiết research nguồn. Dùng link ở §10 khi cần kiểm chứng.

### 8.2 Quyết định PO đang hiệu lực

| Decision ID | Hướng đã chốt | Vì sao | Ảnh hưởng chính |
|---|---|---|---|
| `DEC-{MODULE}-001` | `[Quyết định PO]` {Nội dung} | {Căn cứ ngắn} | {Capability/scope} |

Decision metadata và lịch sử bị thay thế có thể đặt trong khối chi tiết ở §10 để phần đọc
chính không bị nặng.

### 8.3 Câu hỏi còn mở

| Câu hỏi | Vì sao cần trả lời? | Ảnh hưởng tới | Ai cần quyết định? |
|---|---|---|---|
| `[Cần xác nhận]` {Câu hỏi} | {Lý do} | {Scope/capability} | {PO/stakeholder} |

### 8.4 Phạm vi theo giai đoạn

| Giai đoạn | Người dùng hoàn thành được việc gì? | Capability chính | Chưa làm |
|---|---|---|---|
| MVP | {Outcome end-to-end} | `CAP-*` | {Later} |
| Pilot/Later | {Outcome mở rộng} | `CAP-*` | {Ngoài phạm vi} |

## 9. Gợi ý để BA breakdown BRD/SRS

### 9.1 Một BRD cấp module

| BRD | Nội dung blueprint cung cấp | Điểm BA còn phải discovery |
|---|---|---|
| `BRD.ERP.{MODULE}-{Module-Name}.md` | Vấn đề, actor, AS-IS/TO-BE, capability, scope và dependency | {Câu hỏi chặn} |

### 9.2 Nhóm feature/SRS dự kiến

| Nhóm feature | User outcome | Capability liên quan | Actor | BA cần làm rõ trước khi viết SRS |
|---|---|---|---|---|
| {Tên feature, chưa cần chốt mã SRS} | {Kết quả người dùng} | `CAP-*` | {Actor} | {Rule, exception, field hoặc quyền cần discovery} |

Đây là gợi ý điểm bắt đầu, không phải cấu trúc SRS đã duyệt. Không đặt trước FR, RULE, màn
hình, field hoặc công thức trong blueprint.

## 10. Phụ lục truy vết

<details>
<summary>Evidence Index</summary>

| Evidence ID | Tóm tắt | Nguồn/link | Ngày kiểm tra | Giới hạn |
|---|---|---|---|---|
| `EV-{MODULE}-001` | {Một câu} | [Nguồn](./evidence/...) | {Ngày} | {Giới hạn} |

</details>

<details>
<summary>Decision Register đầy đủ</summary>

| Decision ID | Loại | Trạng thái | Nội dung | Người/ngày | Căn cứ | Ảnh hưởng | Supersedes |
|---|---|---|---|---|---|---|---|
| `DEC-{MODULE}-001` | Product/Scope/Workflow | Đề xuất/Đã chốt/Bị thay thế | {Nội dung} | {PO, ngày} | `EV-*` | `CAP-*` | — |

</details>

<details>
<summary>Research-to-decision traceability</summary>

| Evidence | Finding/Gap | Decision | Capability | Nhóm feature BA breakdown |
|---|---|---|---|---|
| `EV-*` | `FN-*` / `GAP-*` | `DEC-*` | `CAP-*` | {Feature} |

</details>

## 11. Checklist hoàn tất

- [ ] Người mới hiểu vấn đề, actor, luồng, capability và phạm vi trong 10 phút.
- [ ] Phần đọc chính không chứa field, công thức, API, data model hoặc UI detail.
- [ ] Mỗi capability giải thích được bằng một hàng bảng.
- [ ] Insight không bị trình bày như product decision.
- [ ] Decision đang hiệu lực nằm ở một nơi.
- [ ] Câu hỏi mở không bị viết như requirement.
- [ ] MVP là một outcome end-to-end.
- [ ] Có đúng một BRD cấp module.
- [ ] BA biết các nhóm feature cần breakdown và câu hỏi cần discovery tiếp.
- [ ] Evidence chi tiết nằm ở phụ lục/link, không cắt ngang narrative.
- [ ] Mermaid render hợp lệ và chỉ phục vụ việc hiểu luồng.
