# ĐỀ XUẤT MODULE QUẢN LÝ XUẤT NHẬP KHẨU

## Kính trình: Công ty TNHH Nông Lâm Sản Xanh

**Đơn vị tư vấn:** Công ty TNHH Connext Solutions

**Ngày phát hành:** 25/06/2026

**Phiên bản:** 1.0

**Phạm vi:** Module Xuất nhập khẩu — đơn xuất/nhập, theo dõi trạng thái và logistics, chứng từ, hải quan, truy xuất nguồn gốc theo lô hàng

---

## I. VÌ SAO CẦN QUẢN LÝ XUẤT NHẬP KHẨU TRÊN HỆ THỐNG?

Quý Công ty vận hành mô hình khép kín `vườn → nhà máy → kho lạnh → container → xuất khẩu` đi EU, Nhật Bản, Trung Quốc. Đây là công đoạn cuối — nơi hàng rời doanh nghiệp kèm bộ chứng từ phải chuẩn. Connext ghi nhận **4 vấn đề**:

| # | Vấn đề | Hệ quả |
| --- | --- | --- |
| 1 | **Bộ chứng từ mỗi đơn quản lý rời rạc** — file trên máy, bản cứng trong tủ, mỗi đơn một xấp. | Tìm lâu, dễ thiếu một loại; thiếu một tờ là container nằm cảng. |
| 2 | **Không theo dõi trạng thái đơn tập trung** — đơn nào đang gom, đơn nào đã thông quan phải nhớ hoặc hỏi. | Sót đơn, trễ hạn giao, bị động với khách. |
| 3 | **Truy xuất nguồn gốc làm thủ công** — khách EU/Nhật hỏi lô hàng từ vườn nào, loại nào, phải truy ngược qua nhiều bộ phận. | Trả lời chậm; rủi ro mất đơn và uy tín. |
| 4 | **Phối hợp kho, kiểm dịch, hải quan qua nhiều kênh** — email, điện thoại, giấy. | Thông tin rơi rớt; trễ thông quan. |

> **Nhận định chung:** Hàng và lịch sử nguồn gốc **đã được hệ thống ghi nhận** ở khâu nông trường, sản xuất và kho. Việc cần làm là một nơi **quản lý đơn xuất khẩu xuyên suốt** — từ trạng thái, chứng từ, hải quan đến truy xuất nguồn gốc — gắn với dữ liệu sẵn có.

---

## II. CONNEXT GIẢI QUYẾT KHÁC GÌ?

### Khác biệt 1 — Theo dõi đơn xuất khẩu theo từng trạng thái

Mỗi đơn đi qua các bước rõ ràng trên hệ thống: tạo đơn → gom hàng → đóng container → thông quan → đang vận chuyển → đã giao. Nhân viên và lãnh đạo nhìn một màn hình biết mọi đơn đang ở đâu.

### Khác biệt 2 — Bộ chứng từ quản lý tập trung theo đơn

Mỗi đơn có đầy đủ danh mục chứng từ cần có: hóa đơn thương mại, phiếu đóng gói, chứng nhận xuất xứ (C/O), kiểm dịch thực vật, tờ khai hải quan. Hệ thống báo thiếu loại nào — không để container ra cảng khi hồ sơ chưa đủ.

### Khác biệt 3 — Truy xuất nguồn gốc tới tận lô vườn

Mỗi đơn/container hiển thị **hàng đến từ đâu**: loại (A/B/C), cây trồng (chuối/cao su), thửa đất/lô vườn, mùa vụ. Dữ liệu này lấy từ khâu nông trường và kho — đáp ứng yêu cầu truy xuất của EU/Nhật. Khi khách phản hồi, trả lời trong vài phút thay vì vài ngày.

```
Nông trường + Kho lạnh (nguồn gốc, hàng) ─→  Đơn xuất khẩu  ─→  Doanh thu (Tài chính)
        (loại, lô, mùa)                       trạng thái + chứng từ + hải quan
```

### Khác biệt 4 — Lãnh đạo nắm tình hình xuất khẩu trong 30 giây

Ban Lãnh Đạo mở dashboard thấy ngay: kỳ này xuất bao nhiêu container, đơn nào theo trạng thái nào, tỷ lệ giao đúng hạn, doanh thu theo thị trường.

> **Lưu ý phạm vi:** Truy xuất nguồn gốc gốc (từ thùng hàng ngược về lô vườn) do **Khối Sản xuất + Kho** quản lý. Module Xuất nhập khẩu **hiển thị** thông tin đó gắn với đơn — một nguồn dữ liệu duy nhất, không trùng lặp.

---

## III. CHI TIẾT CHỨC NĂNG

| Tính năng | Mô tả |
| --- | --- |
| Quản lý đơn xuất khẩu | Tạo đơn theo khách hàng (từ module Khách hàng), gắn hàng cần xuất, theo dõi qua từng trạng thái. |
| Quản lý đơn nhập khẩu | Theo dõi đơn nhập vật tư/bao bì đầu vào: đặt hàng, nhận hàng, chứng từ nhập. |
| Theo dõi trạng thái và logistics | Mỗi đơn hiển thị trạng thái: tạo đơn → gom hàng → đóng container → thông quan → vận chuyển → đã giao. |
| Quản lý bộ chứng từ | Danh mục chứng từ theo đơn: hóa đơn, phiếu đóng gói, C/O, kiểm dịch, tờ khai hải quan; báo thiếu loại nào. |
| Theo dõi thông quan | Ghi nhận trạng thái hải quan từng đơn, đánh dấu vướng mắc cần xử lý. |
| Truy xuất nguồn gốc theo lô hàng | Mỗi đơn/container hiển thị loại, cây trồng, thửa đất/lô, mùa — lấy từ nông trường và kho. |
| Lịch container và hạn giao | Lịch đóng container theo lịch tàu; cảnh báo đơn sắp đến hạn giao. |
| Hồ sơ theo thị trường | Bộ chứng từ và yêu cầu khác nhau theo thị trường (EU/Nhật/Trung Quốc) được cài sẵn theo mẫu. |

---

## IV. DASHBOARD THEO PERSONA

Mỗi ô thông tin đều bấm vào xem chi tiết được (drill-down ≤ 3 chạm).

### 4.1 Dashboard — Nhân viên Xuất nhập khẩu ([Export Coordinator](../../modules/personas/PERSONA.ERP-Export-Coordinator.md))

Mục tiêu: giao hàng đúng hạn, đủ chứng từ, trả lời truy xuất nhanh.

| Ô thông tin (widget) | Chỉ số / Nội dung | Bấm vào xem |
| --- | --- | --- |
| Đơn theo trạng thái | Số đơn ở từng bước (gom/đóng/thông quan/vận chuyển) | Danh sách đơn của từng trạng thái |
| Đơn sắp đến hạn giao | Đơn + ngày hạn + còn mấy ngày | Chi tiết đơn + việc còn thiếu |
| Chứng từ còn thiếu | Số đơn thiếu chứng từ + loại còn thiếu | Danh mục chứng từ của đơn đó |
| Trạng thái thông quan | Đơn đang chờ / đã thông quan / vướng mắc | Hồ sơ hải quan từng đơn |
| Tra cứu nguồn gốc | Ô tìm theo đơn/container | Loại, lô vườn, mùa của lô hàng |
| Lịch container | Lịch đóng theo lịch tàu trong tuần | Chi tiết từng chuyến |

> Wireframe (Figma): *bản phác thảo sẽ được vẽ trong file Figma Wireframe v2 ở bước thiết kế.*

### 4.2 Dashboard — Trưởng nông trại / Quản lý kho ([Department Manager](../../modules/personas/PERSONA.ERP-Department-Manager.md))

Mục tiêu: đảm bảo hàng sẵn sàng và đúng nguồn gốc cho đơn xuất.

| Ô thông tin (widget) | Chỉ số / Nội dung | Bấm vào xem |
| --- | --- | --- |
| Đơn chờ gom hàng | Số đơn cần chuẩn bị hàng + khối lượng | Hàng cần lấy theo đơn |
| Tồn thành phẩm sẵn cho đơn | Khối lượng theo loại đang có trong kho lạnh | Tồn kho theo loại |
| Nguồn gốc lô xuất | Lô vườn nào ra hàng cho đơn nào | Truy xuất chi tiết lô → đơn |

> Wireframe (Figma): *bản phác thảo sẽ được vẽ trong file Figma Wireframe v2 ở bước thiết kế.*

### 4.3 Dashboard — Ban Lãnh Đạo ([BOD / Executive](../../modules/personas/PERSONA.ERP-BOD-Executive.md))

Mục tiêu: nắm tình hình xuất khẩu tổng thể trong 30 giây.

| Ô thông tin (widget) | Chỉ số / Nội dung | Bấm vào xem |
| --- | --- | --- |
| Sản lượng xuất kỳ này | Số container + khối lượng + so kỳ trước | Phân tách theo thị trường |
| Đơn theo trạng thái | Tỷ lệ đơn ở từng bước | Danh sách đơn từng trạng thái |
| Tỷ lệ giao đúng hạn | Phần trăm đơn giao đúng hạn kỳ này | Đơn trễ + lý do |
| Doanh thu theo thị trường | Doanh thu xuất khẩu theo EU/Nhật/Trung Quốc | Chi tiết theo khách |

> Wireframe (Figma): *bản phác thảo sẽ được vẽ trong file Figma Wireframe v2 ở bước thiết kế.*

---

## V. LỘ TRÌNH TRIỂN KHAI

```
ĐỢT 1:
   ├─ Quản lý đơn xuất/nhập + theo dõi trạng thái và logistics
   ├─ Bộ chứng từ theo đơn + cảnh báo thiếu
   ├─ Theo dõi thông quan + hồ sơ theo thị trường
   └─ Dashboard Xuất nhập khẩu + Kho + Ban Lãnh Đạo

ĐỢT 2:
   ├─ Truy xuất nguồn gốc tới lô vườn gắn với từng đơn/container
   └─ Kết nối dữ liệu cân + mã vạch từ sản xuất vào hồ sơ xuất khẩu
```

**Phụ thuộc giữa các module (dữ liệu tự chảy):**

- **Sản xuất + Kho → Xuất nhập khẩu:** tồn thành phẩm và lịch sử nguồn gốc (loại, lô, mùa) cung cấp cho đơn xuất.
- **Khách hàng → Xuất nhập khẩu:** đơn xuất khẩu gắn với một khách trong danh mục.
- **Xuất nhập khẩu → Tài chính:** giá trị đơn xuất khẩu tự chuyển thành doanh thu và cơ sở tính thuế GTGT 0%.

---

## VI. TÓM TẮT GIÁ TRỊ MANG LẠI

| Hiện tại | Sau khi có module Xuất nhập khẩu |
| --- | --- |
| Bộ chứng từ mỗi đơn nằm rải rác, dễ thiếu | Danh mục chứng từ theo đơn, báo thiếu trước khi ra cảng |
| Đơn nào đang ở đâu phải nhớ hoặc hỏi | Một màn hình thấy mọi đơn theo trạng thái |
| Khách hỏi nguồn gốc, truy ngược mất vài ngày | Mở đơn là thấy loại, lô vườn, mùa trong vài phút |
| Phối hợp kho, kiểm dịch, hải quan qua nhiều kênh | Trạng thái và hồ sơ tập trung trên một hệ thống |
| Lãnh đạo không nắm sản lượng xuất theo thời gian thực | Dashboard sản lượng, đúng hạn, doanh thu theo thị trường |

---

## VII. CÂU HỎI CẦN LÀM RÕ VỚI QUÝ CÔNG TY

> Một số điểm Connext mong Quý Công ty xác nhận để theo dõi đơn và truy xuất nguồn gốc đúng thực tế.

**Phạm vi & dữ liệu**

- Các thị trường xuất khẩu chính hiện nay là những nước nào (EU, Nhật Bản, Trung Quốc…)?
- Mỗi thị trường yêu cầu bộ chứng từ bắt buộc khác nhau ra sao?
- Truy xuất nguồn gốc cần tới cấp lô vườn, thửa đất hay tới từng cây trồng?
- Quý Công ty có cần quản lý cả đơn nhập khẩu vật tư, bao bì không?

**Quy trình & phối hợp**

- Việc đặt chỗ tàu và làm hồ sơ hải quan hiện do bộ phận nào phụ trách?

**Ưu tiên triển khai**

- Truy xuất nguồn gốc cần có ngay từ đợt đầu hay có thể đưa vào đợt sau?

---

*Connext Solutions — Đồng hành cùng doanh nghiệp nông nghiệp Việt Nam trong hành trình số hóa vận hành*

**Liên hệ tư vấn:** [contact@connext-solutions.com](mailto:contact@connext-solutions.com)

---

*Tài liệu đề xuất — Phiên bản 1.0 — 25/06/2026*
