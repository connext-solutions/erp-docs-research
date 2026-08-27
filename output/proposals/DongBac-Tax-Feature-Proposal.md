# ĐỀ XUẤT MODULE QUẢN LÝ THUẾ

## Kính trình: Công ty TNHH Nông Lâm Sản Xanh

**Đơn vị tư vấn:** Công ty TNHH Connext Solutions

**Ngày phát hành:** 25/06/2026

**Phiên bản:** 1.0

**Phạm vi:** Module Quản lý Thuế — một phần của Khối Kế toán nội bộ (Tài chính)

---

## I. VÌ SAO CẦN QUẢN LÝ THUẾ TRÊN HỆ THỐNG?

Thuế là nghĩa vụ bắt buộc, có hạn nộp cố định và mức phạt rõ ràng nếu sai. Hiện tại Quý Công ty tính thuế chủ yếu trên Excel, tách rời khỏi dữ liệu lương và doanh thu. Qua khảo sát, Connext ghi nhận **4 vấn đề** ảnh hưởng trực tiếp đến tuân thủ và dòng tiền:

| # | Vấn đề | Hệ quả |
| --- | --- | --- |
| 1 | **Số thuế phải nộp chỉ biết vào cuối kỳ** — kế toán phải tổng hợp tay từ nhiều nguồn (lương, doanh thu, mua hàng) rồi mới ra con số. | Lãnh đạo bị động về dòng tiền nộp thuế; phải xoay tiền gấp khi đến hạn. |
| 2 | **Thuế suất và chính sách thay đổi giữa năm** — kế toán phải sửa công thức Excel thủ công, dễ sót một nhân viên hoặc một mặt hàng. | Tính sai thuế TNCN/BHXH → bị truy thu và phạt. |
| 3 | **Hàng xuất khẩu 0% thuế GTGT trộn lẫn hàng nội địa 10%** — phân loại bằng tay theo từng đơn. | Áp sai thuế suất; hồ sơ hoàn thuế đầu vào rườm rà, dễ bị xuất toán. |
| 4 | **Tính thuế tách rời dữ liệu gốc** — lương từ một file, doanh thu một file, thuế một file. | Số liệu không khớp khi đối chiếu; mỗi thay đổi phải nhập lại nhiều nơi. |

> **Nhận định chung:** Số liệu để tính thuế **đã có sẵn** trong hệ thống (lương, doanh thu, mua hàng, xuất khẩu). Việc cần làm là **để hệ thống tự tính số thuế phải nộp** thay vì kế toán gõ lại trên Excel mỗi kỳ.

---

## II. CONNEXT GIẢI QUYẾT KHÁC GÌ?

### Khác biệt 1 — Số thuế tự tính từ dữ liệu sẵn có, không nhập lại

Khi chốt lương (Nhân sự) hoặc ghi nhận doanh thu, đơn xuất khẩu (Tài chính), hệ thống **tự động** cập nhật số thuế phải nộp tương ứng. Kế toán không nhập lại số liệu — chỉ kiểm tra và xác nhận.

```
Lương (Nhân sự) ─┐
Doanh thu (Tài chính) ─┼─→  Tự tính số thuế phải nộp kỳ này  ─→  Dashboard + Tờ khai
Mua hàng / Xuất khẩu ─┘
```

### Khác biệt 2 — Khai báo thuế suất một lần, áp dụng đúng theo từng trường hợp

Quý Công ty khai báo **danh mục thuế** (ví dụ: Lương — TNCN, Nội địa — GTGT 10%, Xuất khẩu — GTGT 0%) và **quy tắc áp thuế** (áp cho khách nào, mặt hàng nào, nơi giao trong nước hay xuất khẩu, từ ngày nào). Hệ thống tự chọn đúng thuế suất cho mỗi giao dịch — không phân loại tay. Các chính sách **ưu đãi, miễn giảm thuế** (ví dụ ưu đãi thuế TNDN cho nông nghiệp, chế biến) cũng khai ngay tại đây — hệ thống tự trừ vào số phải nộp.

### Khác biệt 3 — Lãnh đạo nắm nghĩa vụ thuế trong 30 giây

Trưởng phòng Tài chính và Ban Lãnh Đạo mở điện thoại là thấy ngay: kỳ này phải nộp bao nhiêu, theo từng loại thuế, hạn nộp gần nhất là khi nào — không cần đợi cuối tháng.

### Khác biệt 4 — Duyệt trước khi nộp, lưu vết đầy đủ

Tờ khai và số liệu thuế được Trưởng phòng Tài chính ký duyệt trên hệ thống trước khi nộp. Mọi thay đổi thuế suất đều ghi lại ai sửa, khi nào.

---

## III. CHI TIẾT CHỨC NĂNG

Phạm vi phiên bản đầu tập trung **tính và hiển thị** số thuế phải nộp của kỳ hiện tại, dựa trên dữ liệu thực tế.

| Tính năng | Mô tả |
| --- | --- |
| Danh mục thuế | Khai báo các loại thuế và nhóm áp dụng: Lương — TNCN, BHXH, Nội địa — GTGT 10%, Xuất khẩu — GTGT 0%, Lợi nhuận — TNDN. Mỗi danh mục là một "nhóm" để hệ thống biết giao dịch thuộc loại nào. |
| Quy tắc áp thuế | Đặt điều kiện áp dụng cho từng danh mục: theo khách hàng, nhà cung cấp, mặt hàng (chuối/cao su), nơi giao (nội địa hay xuất khẩu), ngày hiệu lực, độ ưu tiên. Khi nhiều quy tắc cùng đúng, hệ thống chọn quy tắc ưu tiên cao nhất. |
| Ưu đãi & miễn giảm thuế | Ưu đãi thuế là chính sách giúp **giảm số thuế phải nộp** hoặc áp **mức suất thấp hơn thông thường**: ưu đãi thuế TNDN theo địa bàn / lĩnh vực / quy mô (nông nghiệp, chế biến thường được hưởng), giảm thuế GTGT, và các khoản miễn giảm đặc thù. Khai báo ngay trong **danh mục / quy tắc áp thuế** — hệ thống tự trừ vào số phải nộp và ghi rõ căn cứ ưu đãi. |
| Thuế suất theo ngày hiệu lực | Lưu thuế suất kèm ngày bắt đầu áp dụng. Khi Nhà nước đổi mức giữa năm, chỉ cần thêm mức mới — số cũ vẫn đúng cho kỳ trước. |
| Tính thuế TNCN tự động | Lấy dữ liệu lương từ Nhân sự, tính thuế thu nhập cá nhân lũy tiến kèm giảm trừ gia cảnh và người phụ thuộc. |
| Tính BHXH / BHYT / BHTN | Tự tính mức đóng bảo hiểm trên nền lương, theo mức trần và tỷ lệ hiện hành. |
| Tính GTGT theo danh mục | Phân tách doanh thu nội địa (10%) và xuất khẩu (0%) tự động theo quy tắc áp thuế; tổng hợp GTGT đầu ra. |
| Tính thuế TNDN | Tổng hợp lãi/lỗ trong kỳ từ doanh thu và chi phí, tính thuế thu nhập doanh nghiệp **tạm nộp theo quý** và **quyết toán cuối năm**; áp suất chuẩn 20% hoặc suất ưu đãi nếu được hưởng. |
| Thuế suất theo mặt hàng | Đặt thuế suất riêng cho từng mặt hàng khi cần (ví dụ hàng thô khác hàng đã chế biến) — ghi đè thuế suất chung. |
| Thuế suất dạng phần trăm hoặc cố định | Mỗi loại thuế/phí khai theo phần trăm trên tổng tiền hàng, hoặc theo số tiền cố định, hoặc theo số lượng — linh hoạt cho nhiều tình huống. |
| Theo dõi thuế GTGT đầu vào | Ghi nhận thuế GTGT của hàng mua vào — làm cơ sở lập hồ sơ hoàn thuế cho hàng xuất khẩu 0%. |
| Ước tính thuế phải nộp theo loại | Hiển thị số phải nộp kỳ này cho từng loại thuế = thuế suất × cơ sở tính (lương, doanh thu, xuất khẩu, mua hàng) lấy từ dữ liệu thực tế. |
| Lịch và cảnh báo hạn nộp | Nhắc trước hạn nộp từng loại thuế theo kỳ (tháng/quý/năm) — không để trễ hạn. |
| Quản lý danh mục tờ khai thuế | Quản lý bộ tờ khai theo kỳ (GTGT, TNCN, TNDN, quyết toán năm…): kỳ áp dụng, hạn nộp, trạng thái Đã chốt / Chờ duyệt / Đã nộp — biết ngay còn thiếu tờ khai nào. |
| Lịch sử thuế theo kỳ | Lưu lịch sử số thuế **phải nộp** và **đã nộp** theo từng kỳ (tháng / quý / năm) cho từng sắc thuế — phục vụ đối chiếu, xem xu hướng và chuẩn bị quyết toán. |
| Duyệt số liệu thuế | Trưởng phòng Tài chính xem và ký duyệt số liệu trước khi nộp; hệ thống lưu vết. |
| Đối chiếu theo nguồn | Mỗi con số thuế truy ngược được về dữ liệu gốc (bảng lương nào, doanh thu nào) để kiểm tra. |

> **Tham chiếu mô hình:** Cấu trúc "danh mục thuế + quy tắc áp thuế + bảng thuế theo mặt hàng" tham khảo mô hình đã được kiểm chứng của các hệ ERP quốc tế phổ biến, điều chỉnh cho đặc thù nông nghiệp xuất khẩu Việt Nam (GTGT 0% hàng xuất, lương khoán mùa vụ).

> **Lưu ý phạm vi:** Thuế thu nhập cá nhân trên **lương** tính theo biểu lũy tiến (cùng module Nhân sự/Tài chính) — khác với khấu trừ thuế tại nguồn. Tính năng **khấu trừ thuế tại nguồn cho nhà thầu và lao động vãng lai** (theo ngưỡng và lũy kế) là hướng mở rộng ở một **đợt sau** — phù hợp với mô hình nhà thầu mùa vụ của Quý Công ty.

---

## IV. DASHBOARD THEO PERSONA

Mỗi vai trò liên quan có một màn hình tổng quan riêng, hiển thị đúng thứ họ cần ra quyết định. Mỗi ô (widget) đều cho phép bấm vào để xem chi tiết (drill-down ≤ 3 chạm).

### 4.1 Dashboard — Kế toán ([Accountant](../../modules/personas/PERSONA.ERP-Accountant.md))

Mục tiêu: chốt số thuế phải nộp từng kỳ chính xác, không sót, không trễ.

| Ô thông tin (widget) | Chỉ số / Nội dung | Bấm vào xem |
| --- | --- | --- |
| Thuế TNCN phải nộp kỳ này | Tổng tiền + số nhân viên chịu thuế | Danh sách nhân viên + cách tính từng người |
| BHXH/BHYT/BHTN kỳ này | Tổng mức đóng + số người tham gia | Bảng đóng theo từng nhân viên |
| GTGT đầu ra kỳ này | Tách nội địa (10%) và xuất khẩu (0%) | Danh sách hóa đơn theo danh mục thuế |
| Hạn nộp sắp tới | Loại thuế + ngày hạn + còn mấy ngày | Lịch nộp thuế đầy đủ |
| Cảnh báo thuế suất cũ | Số mục đang dùng mức đã hết hiệu lực | Danh sách quy tắc cần cập nhật |
| Tờ khai kỳ này | Số tờ khai đã chốt / chờ duyệt / đã nộp (ví dụ 3/4) | Danh mục tờ khai từng kỳ + còn thiếu tờ nào |
| Lịch sử thuế đã nộp theo kỳ | Số đã nộp từng sắc thuế theo tháng / quý / năm | Chi tiết từng lần nộp + chứng từ |

> Wireframe (Figma): *bản phác thảo sẽ được vẽ trong file Figma Wireframe v2 ở bước thiết kế.*

### 4.2 Dashboard — Trưởng phòng Tài chính ([Finance Manager](../../modules/personas/PERSONA.ERP-Finance-Manager.md))

Mục tiêu: nắm tổng nghĩa vụ thuế và dòng tiền nộp thuế, ký duyệt với đủ thông tin.

| Ô thông tin (widget) | Chỉ số / Nội dung | Bấm vào xem |
| --- | --- | --- |
| Tổng thuế phải nộp kỳ này | Tổng tiền tất cả loại thuế | Phân tách theo từng loại thuế |
| Thuế theo loại | TNCN / BHXH / GTGT / TNDN — từng cột | Chi tiết cơ sở tính từng loại |
| Thuế TNDN tạm tính | Lãi/lỗ kỳ × suất (20% hoặc ưu đãi) | Cơ sở tính: doanh thu − chi phí kỳ |
| Ưu đãi thuế áp dụng | Tổng số thuế được giảm nhờ chính sách ưu đãi | Danh sách ưu đãi đang áp + căn cứ từng khoản |
| Dòng tiền nộp thuế sắp tới | Số tiền cần chuẩn bị theo từng hạn | Lịch dòng tiền nộp thuế |
| Thuế xuất khẩu 0% & hoàn thuế | Giá trị xuất khẩu + GTGT đầu vào chờ hoàn | Hồ sơ hoàn thuế theo lô xuất |
| Số liệu chờ ký duyệt | Số tờ khai/loại thuế đang chờ duyệt | Màn hình duyệt + lưu vết |
| So sánh kỳ trước | Tổng thuế kỳ này so với kỳ liền trước | Biểu đồ xu hướng theo kỳ |

> Wireframe (Figma): *bản phác thảo sẽ được vẽ trong file Figma Wireframe v2 ở bước thiết kế.*

### 4.3 Dashboard — Ban Lãnh Đạo ([BOD / Executive](../../modules/personas/PERSONA.ERP-BOD-Executive.md))

Mục tiêu: hiểu nghĩa vụ thuế tổng thể trong 30 giây, biết có rủi ro trễ hạn hay không.

| Ô thông tin (widget) | Chỉ số / Nội dung | Bấm vào xem |
| --- | --- | --- |
| Tổng nghĩa vụ thuế kỳ này | Một con số tổng + so kỳ trước | Phân tách theo loại thuế |
| Trạng thái tuân thủ | Đèn xanh/vàng/đỏ theo hạn nộp | Loại thuế nào sắp/đã trễ |
| Hạn nộp gần nhất | Loại thuế + ngày + số tiền | Lịch nộp thuế |
| Tỷ lệ thuế trên doanh thu | Phần trăm thuế / doanh thu kỳ | Xu hướng theo quý |
| Ưu đãi thuế đang hưởng | Số thuế tiết kiệm được nhờ chính sách ưu đãi | Phân tách theo từng loại ưu đãi |

> Wireframe (Figma): *bản phác thảo sẽ được vẽ trong file Figma Wireframe v2 ở bước thiết kế.*

---

## V. LỘ TRÌNH TRIỂN KHAI

Module Thuế là một phần của Khối Tài chính. Đề xuất triển khai theo từng đợt, gắn với dữ liệu nguồn đã có.

```
ĐỢT 1:
   ├─ Danh mục thuế + quy tắc áp thuế + thuế suất theo ngày hiệu lực
   ├─ Tính TNCN + BHXH tự động từ dữ liệu lương
   ├─ Quản lý danh mục tờ khai + lịch sử thuế theo kỳ
   ├─ Cảnh báo hạn nộp + duyệt số liệu
   └─ Dashboard Kế toán + Tài chính + Ban Lãnh Đạo (mức cơ bản)

ĐỢT 2:
   ├─ Tính GTGT tách nội địa / xuất khẩu 0% + thuế suất theo mặt hàng
   ├─ Theo dõi GTGT đầu vào + hồ sơ hoàn thuế GTGT hàng xuất khẩu
   ├─ Dòng tiền nộp thuế + so sánh kỳ + tỷ lệ thuế/doanh thu
   ├─ TNDN (tạm nộp quý + quyết toán năm)
   └─ Ưu đãi / miễn giảm thuế (ưu đãi TNDN nông nghiệp, chế biến)

ĐỢT 3:
   └─ Khấu trừ thuế tại nguồn (thuế nhà thầu + TNCN lao động vãng lai) theo ngưỡng và lũy kế
```

**Phụ thuộc giữa các module (dữ liệu tự chảy):**

- **Nhân sự → Thuế:** bảng lương cung cấp cơ sở tính TNCN + BHXH.
- **Tài chính → Thuế:** doanh thu, mua hàng cung cấp cơ sở tính GTGT + TNDN.
- **Xuất nhập khẩu → Thuế:** giá trị đơn xuất khẩu cung cấp cơ sở GTGT 0% + hồ sơ hoàn thuế.

---

## VI. TÓM TẮT GIÁ TRỊ MANG LẠI

| Hiện tại | Sau khi có module Thuế |
| --- | --- |
| Số thuế phải nộp chỉ biết khi kế toán tổng hợp xong cuối kỳ | Mở dashboard thấy ngay số phải nộp kỳ này theo từng loại |
| Thuế suất đổi giữa năm phải sửa Excel tay, dễ sót | Thêm mức mới theo ngày hiệu lực, hệ thống tự áp đúng kỳ |
| Hàng xuất khẩu 0% và nội địa 10% phân loại bằng tay | Quy tắc áp thuế tự chọn đúng thuế suất cho mỗi đơn |
| Tính thuế tách rời lương và doanh thu, nhập lại nhiều nơi | Thuế tự tính từ dữ liệu lương và doanh thu sẵn có |
| Bị động về dòng tiền nộp thuế, hay sát hạn mới biết | Cảnh báo hạn nộp sớm, chuẩn bị dòng tiền chủ động |

---

## VII. CÂU HỎI CẦN LÀM RÕ VỚI QUÝ CÔNG TY

> Một số điểm Connext mong Quý Công ty xác nhận để chốt phạm vi và tính đúng nghĩa vụ thuế.

**Phạm vi & kê khai**

- Quý Công ty kê khai theo tháng hay theo quý cho từng sắc thuế (GTGT, TNCN, TNDN)?
- Bảo hiểm xã hội (BHXH/BHYT/BHTN) muốn tính trong module Thuế hay đặt ở module Nhân sự?
- Hoàn thuế GTGT hàng xuất khẩu hiện theo dõi theo từng lô xuất hay gộp theo kỳ?
- Quý Công ty hiện đang được hưởng những ưu đãi thuế nào (ưu đãi TNDN theo địa bàn / lĩnh vực nông nghiệp, chế biến; giảm GTGT)?

**Quy trình & phân quyền**

- Ai là người ký duyệt tờ khai trước khi nộp — Kế toán trưởng hay Ban Lãnh Đạo?
- Hệ thống cần kết nối kênh nộp nào (thuế điện tử, iBHXH) hay chỉ kết xuất tờ khai?

**Ưu tiên triển khai**

- Sắc thuế nào Quý Công ty cần đưa lên hệ thống trước trong đợt đầu?

---

*Connext Solutions — Đồng hành cùng doanh nghiệp nông nghiệp Việt Nam trong hành trình số hóa vận hành*

**Liên hệ tư vấn:** [contact@connext-solutions.com](mailto:contact@connext-solutions.com)

---

*Tài liệu đề xuất — Phiên bản 1.0 — 25/06/2026*
