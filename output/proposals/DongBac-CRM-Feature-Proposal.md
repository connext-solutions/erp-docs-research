# ĐỀ XUẤT MODULE QUẢN LÝ KHÁCH HÀNG (CRM)

## Kính trình: Công ty TNHH Nông Lâm Sản Xanh

**Đơn vị tư vấn:** Công ty TNHH Connext Solutions

**Ngày phát hành:** 25/06/2026

**Phiên bản:** 1.0

**Phạm vi:** Module Quản lý Khách hàng — hồ sơ khách + màn hình tổng hợp 360° về khách

---

## I. VÌ SAO CẦN QUẢN LÝ KHÁCH HÀNG TRÊN HỆ THỐNG?

Quý Công ty bán chuối và cao su cho một tập khách hàng doanh nghiệp ổn định — nhà nhập khẩu và đầu mối trong, ngoài nước. Đây là tài sản quan trọng. Tuy nhiên thông tin về mỗi khách đang nằm rải rác ở nhiều nơi. Connext ghi nhận **3 vấn đề**:

| # | Vấn đề | Hệ quả |
| --- | --- | --- |
| 1 | **Thông tin khách hàng nằm rải rác** — hợp đồng ở email, đơn hàng ở bộ phận xuất khẩu, công nợ ở kế toán. | Mất thời gian tổng hợp; khách hỏi mà trả lời chậm. |
| 2 | **Không biết công nợ thực tế của khách khi chốt đơn mới** — giao thêm cho khách đang nợ quá hạn. | Rủi ro khó thu hồi; vốn bị chiếm dụng. |
| 3 | **Không có bức tranh khách nào đem lại giá trị lớn nhất** — khó ưu tiên chăm sóc và phân bổ nguồn lực. | Bỏ sót khách lớn; chăm sóc dàn trải kém hiệu quả. |

> **Nhận định chung:** Dữ liệu về khách hàng **đã có** trong hệ thống — chỉ là **nằm ở các module khác nhau**. Việc cần làm là một **màn hình duy nhất** liên kết và hiển thị toàn bộ thông tin một khách: hồ sơ, hợp đồng, đơn đang chạy, công nợ.

---

## II. CONNEXT GIẢI QUYẾT KHÁC GÌ?

### Khác biệt 1 — Một màn hình thấy toàn bộ về một khách

Module Khách hàng **không nhập lại** đơn hàng hay công nợ. Nó **liên kết và hiển thị**: đơn hàng lấy từ Xuất nhập khẩu, công nợ lấy từ Tài chính, hợp đồng lưu tại đây. Trưởng phòng Kinh doanh mở một khách là thấy hết — không phải gọi từng phòng.

```
Hồ sơ + Hợp đồng (Khách hàng) ─┐
Đơn đang chạy (Xuất nhập khẩu) ─┼─→  Màn hình 360° về một khách
Công nợ (Tài chính) ───────────┘
```

### Khác biệt 2 — Biết công nợ trước khi giao thêm

Khi chốt đơn mới cho một khách, hệ thống hiển thị ngay công nợ hiện tại và số ngày quá hạn của khách đó. Nhân viên kinh doanh quyết định có giao tiếp hay đòi nợ trước — không giao "mù".

### Khác biệt 3 — Lãnh đạo biết khách nào quan trọng nhất trong 30 giây

Ban Lãnh Đạo mở dashboard thấy ngay top khách theo doanh thu, mức độ tập trung khách hàng và tổng công nợ — căn cứ ra quyết định giữ khách và kiểm soát rủi ro.

> **Mô hình tham chiếu:** Màn hình 360° đi theo mô hình "trang khách hàng" đã được kiểm chứng của các hệ ERP quốc tế phổ biến — một trang khách hiển thị đầy đủ đơn hàng, hóa đơn, thanh toán và công nợ tồn liên kết.

> **Lưu ý phạm vi:** Công nợ khách hàng do **Khối Tài chính** quản lý và hạch toán. Module Khách hàng chỉ **hiển thị** con số đó — một nguồn dữ liệu duy nhất, không trùng lặp. Phiên bản này **không bao gồm** tiếp thị hay tìm kiếm khách hàng mới (Quý Công ty bán cho tập khách doanh nghiệp ổn định).

---

## III. CHI TIẾT CHỨC NĂNG

| Tính năng | Mô tả |
| --- | --- |
| Hồ sơ khách hàng | Lưu thông tin doanh nghiệp khách: tên, nhóm khách, quốc gia/thị trường, mặt hàng họ mua (chuối/cao su), điều khoản giao dịch. |
| Người liên hệ và địa chỉ | Lưu nhiều người liên hệ và nhiều địa chỉ cho một khách (mua hàng, giao nhận, kế toán) — không lẫn lộn. |
| Hạn mức tín dụng và điều khoản thanh toán | Đặt hạn mức công nợ và số ngày thanh toán cho từng khách — làm căn cứ cảnh báo khi chốt đơn mới. |
| Phân loại khách hàng | Đánh dấu khách trọng điểm (key account) theo doanh thu/độ ưu tiên — giúp ưu tiên chăm sóc. |
| Quản lý hợp đồng khách | Lưu hợp đồng khung và điều khoản; nhắc trước khi hợp đồng sắp hết hạn để gia hạn kịp thời. |
| Màn hình 360° về một khách | Một trang tổng hợp về một khách: hồ sơ + hợp đồng + đơn đang chạy (từ Xuất nhập khẩu) + công nợ (từ Tài chính) + lịch sử giao dịch. |
| Liên kết đơn hàng theo khách | Hiển thị toàn bộ đơn của khách kèm trạng thái — dữ liệu lấy từ module Xuất nhập khẩu, không nhập lại. |
| Hiển thị công nợ theo khách | Cho thấy khách đang nợ bao nhiêu, quá hạn bao nhiêu ngày — dữ liệu lấy từ Khối Tài chính. |
| Theo dõi doanh số theo khách | Tổng doanh thu theo từng khách và theo thị trường, theo kỳ. |
| Cảnh báo rủi ro công nợ | Báo khi chốt đơn cho khách đang vượt hạn mức công nợ hoặc quá hạn thanh toán. |

**Không làm (ngoài phạm vi phiên bản này):**

- Tiếp thị, tìm kiếm và nuôi dưỡng khách hàng tiềm năng (lead) — Quý Công ty bán cho tập khách doanh nghiệp ổn định.
- Quản lý cơ hội bán hàng và phễu bán hàng (sales pipeline) theo kiểu doanh nghiệp bán lẻ.
- Hạch toán công nợ — do Khối Tài chính đảm nhận; module này chỉ hiển thị.

---

## IV. DASHBOARD THEO PERSONA

Mỗi ô thông tin đều bấm vào xem chi tiết được (drill-down ≤ 3 chạm).

### 4.1 Dashboard — Trưởng phòng Kinh doanh ([Sales Manager](../../modules/personas/PERSONA.ERP-Sales-Manager.md))

Mục tiêu: phục vụ khách nhanh, giữ doanh số, kiểm soát rủi ro công nợ.

| Ô thông tin (widget) | Chỉ số / Nội dung | Bấm vào xem |
| --- | --- | --- |
| Đơn đang chạy theo khách | Số đơn + trạng thái từng đơn | Màn hình 360° của khách |
| Công nợ tập khách | Tổng công nợ + số khách quá hạn | Danh sách khách theo tuổi nợ |
| Cảnh báo trước khi chốt đơn | Khách vượt hạn mức/quá hạn công nợ | Chi tiết công nợ của khách đó |
| Doanh số theo khách | Top khách theo doanh thu kỳ | Lịch sử giao dịch của khách |
| Hợp đồng sắp hết hạn | Số hợp đồng cần gia hạn | Danh sách hợp đồng theo hạn |
| Khách trọng điểm | Danh sách key account + tình trạng | Hồ sơ 360° từng khách |

> Wireframe (Figma): *bản phác thảo sẽ được vẽ trong file Figma Wireframe v2 ở bước thiết kế.*

### 4.2 Dashboard — Ban Lãnh Đạo ([BOD / Executive](../../modules/personas/PERSONA.ERP-BOD-Executive.md))

Mục tiêu: hiểu sức khỏe tập khách hàng và rủi ro công nợ trong 30 giây.

| Ô thông tin (widget) | Chỉ số / Nội dung | Bấm vào xem |
| --- | --- | --- |
| Doanh thu theo khách / thị trường | Tỷ trọng từng khách + từng thị trường | Chi tiết theo khách |
| Mức độ tập trung khách hàng | Tỷ lệ doanh thu từ top khách lớn nhất | Danh sách khách theo doanh thu |
| Tổng công nợ phải thu | Một con số + phần quá hạn | Phân tách theo khách |
| Khách rủi ro cao | Số khách nợ lớn / quá hạn dài | Hồ sơ + lịch sử khách đó |

> Wireframe (Figma): *bản phác thảo sẽ được vẽ trong file Figma Wireframe v2 ở bước thiết kế.*

---

## V. LỘ TRÌNH TRIỂN KHAI

```
TRIỂN KHAI (sau khi Khối Tài chính và Xuất nhập khẩu đã có dữ liệu để liên kết):
   ├─ Hồ sơ khách hàng + phân loại + hợp đồng
   ├─ Màn hình 360° liên kết đơn (Xuất nhập khẩu) + công nợ (Tài chính)
   ├─ Theo dõi doanh số + cảnh báo rủi ro công nợ
   └─ Dashboard Kinh doanh + Ban Lãnh Đạo
```

**Phụ thuộc giữa các module (dữ liệu tự chảy):**

- **Xuất nhập khẩu → Khách hàng:** đơn xuất khẩu hiển thị trong màn hình 360° của khách.
- **Tài chính → Khách hàng:** công nợ phải thu hiển thị theo từng khách (Tài chính là nguồn duy nhất).
- **Khách hàng → Xuất nhập khẩu:** đơn mới được tạo gắn với một khách trong danh mục.

---

## VI. TÓM TẮT GIÁ TRỊ MANG LẠI

| Hiện tại | Sau khi có module Khách hàng |
| --- | --- |
| Thông tin một khách nằm rải rác ở email, xuất khẩu, kế toán | Một màn hình thấy hết: hồ sơ, hợp đồng, đơn, công nợ |
| Khách gọi hỏi đơn tới đâu, phải gọi vài phòng mới trả lời được | Mở khách là thấy ngay trạng thái mọi đơn đang chạy |
| Giao thêm cho khách đang nợ quá hạn mà không biết | Cảnh báo công nợ ngay khi chốt đơn mới |
| Không rõ khách nào đem lại doanh thu lớn nhất | Dashboard xếp hạng khách theo doanh thu và rủi ro |
| Quên gia hạn hợp đồng khách | Hệ thống nhắc trước khi hợp đồng hết hạn |

---

## VII. CÂU HỎI CẦN LÀM RÕ VỚI QUÝ CÔNG TY

> Một số điểm Connext mong Quý Công ty xác nhận để màn hình 360° và cảnh báo công nợ đúng nhu cầu.

**Phạm vi & dữ liệu**

- Hạn mức tín dụng đặt theo từng khách hay theo nhóm khách?
- Một khách thường có bao nhiêu người liên hệ và địa chỉ cần lưu tách biệt?
- Điều khoản thanh toán phổ biến của Quý Công ty là bao nhiêu ngày?

**Quy trình & phân quyền**

- Khi khách vượt hạn mức công nợ, ai được quyền duyệt cho chốt đơn tiếp?
- Quy tắc nhắc nợ mong muốn thế nào (mốc ngày quá hạn, ai nhận thông báo)?

**Ưu tiên triển khai**

- Nhóm khách hoặc thị trường nào cần đưa lên màn hình 360° trước?

---

*Connext Solutions — Đồng hành cùng doanh nghiệp nông nghiệp Việt Nam trong hành trình số hóa vận hành*

**Liên hệ tư vấn:** [contact@connext-solutions.com](mailto:contact@connext-solutions.com)

---

*Tài liệu đề xuất — Phiên bản 1.0 — 25/06/2026*
