# R&D — Có nên gộp FR và Use Case trong SRS thành một?

## 1. Thông tin nghiên cứu

| Trường | Nội dung |
|---|---|
| **Ngày** | 10/08/2026 |
| **Người nghiên cứu** | BA — Connext Solutions |
| **Bài toán** | SRS đang tách §3 FR và §4 Use Cases rồi refer FR vào UC. Có nên gộp thành một — chỉ viết Use Case, FR viết luôn bên trong UC? |
| **Trạng thái** | Chờ PO chốt — chưa sửa doc/rule nào |

## 2. Tóm tắt (Executive Summary)

- Cái đau là có thật, nhưng nó **hẹp hơn** câu hỏi: đo trên bộ WFA (5 SRS, 41 FR, 68 dòng UC), phần trùng lặp thật nằm ở **12 kịch bản §4.1** — mỗi kịch bản kể lại gần nguyên xi Main flow của FR nó refer (ví dụ đối chiếu ở §5). Các bảng UC 4.2/4.3 là oracle kiểm thử mỏng, không trùng.
- Gộp theo hướng **chỉ còn Use Case** (phương án B) giải được trùng lặp nhưng tạo 3 vấn đề mới: 7/41 FR (17%) là nghĩa vụ hệ thống không có người tương tác (ghim phiên bản, cấp bộ mẫu, chạy theo lịch, leo thang) phải gò thành "UC của Hệ thống"; RULE dùng chung nhiều UC bị kể lặp; và toàn bộ hệ FR-ID đang là xương sống của AC, traceability, wireframe caption, cross-link từ REQ.001 + thư viện node, và Jira Subtask-theo-FR — thay bằng UC-ID là một đợt retool + relink toàn estate.
- **Đề xuất: phương án A — giữ tách, siết luật chống trùng lặp** (kịch bản §4.1 chỉ được viết khi luồng tương tác THẬT SỰ khác Main flow; mặc định UC chỉ là bảng oracle 4.2/4.3). Chi phí gần 0, diệt đúng chỗ trùng. Nếu sau 1–2 module nữa vẫn thấy §3/§4 vướng, nâng cấp lên **phương án C** — gộp chiều ngược, UC nhập vào FR — chứ không phải B.

## 3. Bối cảnh & Bài toán

**Hiện trạng.** Mỗi SRS có: §3 FR (nghĩa vụ hệ thống — Mô tả, Pre/Post, Main flow, Exception, RULE, UI) và §4 Use Cases (tương tác người dùng — kịch bản §4.1, bảng happy/unhappy §4.2, chaos §4.3), UC refer FR bằng `Related FR`. AC §11 là hợp đồng Gherkin cho dev; ô AC trong §4 là oracle ngắn cho QA.

**Cái giá đo được (bộ WFA):**

| Số liệu | Giá trị | Ý nghĩa |
|---|---|---|
| FR | 41 (5 SRS) | — |
| FR actor = Hệ thống, không có tương tác người | 7 (17%) | FR-WFA.001-05 ghim phiên bản, FR-WFA.001-08 cấp bộ mẫu, 2 FR trigger lịch/sự kiện (WFA.004), 3 FR scheduler/leo thang (WFA.005) |
| Dòng UC 4.2/4.3 | 68 | Oracle mỏng (1–3 dòng/ô) — trùng lặp thấp |
| Kịch bản §4.1 | 12 | **Chỗ trùng thật**: kể lại Main flow của FR bằng lời gần giống |

**Tiêu chí thành công:** một luồng chỉ kể một lần; FR hệ-thống không bị gò khuôn; QA vẫn có chỗ đọc oracle; hệ ID/traceability/toolkit không phải retool trừ khi lợi ích rõ.

## 4. Nguồn tham khảo

- Bộ WFA 5 SRS (`WFA/SRS.ERP.WFA.001…005`) — số liệu ở §3; ví dụ đối chiếu §5 lấy nguyên văn từ WFA.001.
- `rules/authoring/srs.md` + `authoring/uc-us.md` — mô hình 4 tầng FR/RULE/UC/AC hiện hành; `handoff/work-items-jira.md` — Jira Dev Task tạo **Subtask theo FR**.
- Tiền lệ ngoài *[Giả định — kiến thức nền]*: ISO/IEC/IEEE 29148 tách requirement khỏi usage scenario; use-case-driven spec (Cockburn) hợp với hệ tương tác thuần nhưng các team có nhiều nghĩa vụ nền (batch, scheduler, engine) đều giữ một lớp requirement không-actor riêng.

## 5. Ví dụ thật — cùng một tính năng qua 3 phương án

### 5.1 FR-WFA.001-06 (toggle ngừng/kích hoạt lại) — ca CÓ tương tác, đang trùng

Hiện trạng: Main flow của FR 6 bước; kịch bản §4.1 `{#uc-activate-deactivate}` kể lại đúng 6 bước đó bằng lời khác ("Người quản trị tắt toggle… Popup hỏi lại… xác nhận… sang INACTIVE… giấu điểm gắn… bật lại"). Hai chỗ, một luồng.

- **A**: FR-06 giữ nguyên; kịch bản §4.1 này **bị xoá** (luồng tương tác không khác gì Main flow), UC chỉ còn các dòng oracle 4.2/4.3 + business `.mmd` chuyển callout về trong FR. Một luồng một lần.
- **B**: thành `UC-… Ngừng kích hoạt` mang luôn Pre/Post + RULE-18/19/20 + Exception + UI bên trong. Đọc một chỗ — nhưng RULE-18 (run đang mở giữ phiên bản) cũng bị UC ban-hành và UC khôi-phục cần → hoặc kể lặp, hoặc lại phải refer chéo giữa các UC (vòng về vấn đề cũ).
- **C**: FR-06 mang thêm mục `Luồng tương tác` ngay trong FR (thay Main flow bằng một luồng duy nhất viết theo góc người dùng + nghĩa vụ hệ thống từng bước); §4 chỉ còn bảng oracle + chaos. Một luồng một lần, ID giữ nguyên.

### 5.2 FR-WFA.001-05 (ghim phiên bản cho run) — ca KHÔNG có tương tác

Actor = Hệ thống (tự động); không có màn hình, không có bước người dùng.

- **A / C**: giữ nguyên dạng FR — tự nhiên.
- **B**: phải viết "Use Case: Hệ thống ghim phiên bản" — một kịch bản không có ai tương tác, sai bản chất Use Case; hoặc đẩy xuống thành RULE của UC khác (mất tính độc lập của nghĩa vụ nền). 7/41 FR của WFA rơi vào ca này — và tỷ lệ sẽ cao hơn ở các module nặng nền tảng (NTF, FILE, WFA.005).

## 6. Bảng so sánh

| Tiêu chí | A — giữ tách + siết luật | B — chỉ UC (gộp FR vào UC) | C — gộp UC vào FR |
|---|---|---|---|
| Diệt trùng lặp kể-luồng-hai-lần | ✅ (xoá kịch bản trùng) | ✅ | ✅ |
| FR không-actor (17%) | ✅ tự nhiên | ❌ gò "UC của Hệ thống" | ✅ tự nhiên |
| RULE dùng chung nhiều luồng | ✅ một nhà trong FR sở hữu | ❌ kể lặp hoặc refer chéo giữa UC | ✅ |
| Hệ ID + traceability + Jira Subtask-theo-FR + cross-link estate | ✅ nguyên vẹn | ❌ retool toolkit + relink toàn estate | ✅ nguyên vẹn (FR-ID giữ) |
| Hai đối tượng đọc (dev đọc nghĩa vụ, QA đọc oracle) | ✅ giữ 2 tầng | ⚠️ trộn một chỗ | ✅ oracle vẫn ở §4 rút gọn |
| Chi phí chuyển đổi | ~0 (sửa 2 rule + xoá kịch bản trùng khi chạm doc) | Rất lớn (mọi SRS + toolkit) | Lớn nhưng máy móc (restructure mọi SRS, ID giữ) |

## 7. Đề xuất & Lý do

**Chọn A — giữ tách §3/§4, siết luật chống trùng lặp:**

1. Cái đau thật (12 kịch bản kể lại Main flow) giải được bằng một luật: **kịch bản §4.1 chỉ tồn tại khi luồng tương tác THẬT SỰ khác Main flow của FR** (nhiều actor đan xen, nhánh người dùng phức tạp); mặc định UC = bảng oracle 4.2/4.3 + chaos. Business `.mmd` khi đó gắn về FR.
2. B đắt nhất và đổi một vấn đề lấy ba vấn đề (FR hệ thống, RULE lặp, retool toàn hệ). Không khuyến nghị.
3. C là bản gộp đúng hướng *nếu* cần gộp — giữ FR-ID nên toolkit sống. Để dành làm khi có bằng chứng A không đủ (sau 1–2 module viết theo luật mới mà §3/§4 vẫn vướng).

**Khi nào A sai:** nếu PO muốn tài liệu đọc như user-journey liên tục cho khách hàng xem — nhưng nhu cầu đó đã có BRD/OVERVIEW đảm nhiệm, SRS là hợp đồng cho dev/QA.

## 8. Next Steps (nếu PO duyệt A)

1. Codify luật "kịch bản §4.1 chỉ khi luồng khác Main flow" vào `authoring/srs.md` + `authoring/uc-us.md` + checklist 2 reviewer.
2. Áp ngay vào bộ WFA trong đợt refactor giọng đang chờ gate (xoá ~9–10/12 kịch bản trùng, dời callout business `.mmd` về FR) — gộp vào cùng đợt, không tạo đợt riêng.
3. Estate cũ (HRM/AM/APV…): áp dần khi chạm doc, không sweep riêng.

## 9. Rủi ro

| Rủi ro | Khả năng | Tác động | Giảm thiểu |
|---|---|---|---|
| Xoá kịch bản §4.1 làm QA mất ngữ cảnh đọc luồng | Thấp | Thấp | Main flow FR + business `.mmd` vẫn đủ; oracle 4.2/4.3 giữ nguyên |
| Luật "khác thật sự mới viết" bị hiểu lỏng → kịch bản trùng quay lại | Trung bình | Thấp | Checklist reviewer chấm Fail khi kịch bản ≥70% trùng bước Main flow |
| Sau này vẫn muốn gộp hẳn | Thấp | Trung bình | Đường nâng cấp C đã vạch — FR-ID giữ nên không mất công A |

## 10. Open Questions

1. PO chốt phương án nào — A (đề xuất), C, hay B?
2. Nếu A: có áp luôn vào đợt refactor giọng WFA.002–005 đang chờ gate không (đề xuất: có, cùng một đợt)?
3. Nếu A: business `.mmd` của luồng có kịch-bản-bị-xoá chuyển callout về FR — giữ cặp business+technical trong cùng FR, hay bỏ bản business khi nó trùng technical? (Đề xuất: giữ cặp — 2 đối tượng đọc khác nhau.)
