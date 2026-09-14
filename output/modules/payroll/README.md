# Module Research Blueprint — Tính lương

> Bản mô tả nghiên cứu khái quát để người chưa biết Payroll hiểu được vấn đề, actor, luồng
> chính, các phần của module và phạm vi dự kiến. Chi tiết nghiên cứu nằm trong phụ lục; BRD/SRS
> sẽ được BA discovery và viết ở bước sau.

## 0. Thông tin tài liệu

| Thuộc tính | Giá trị |
|---|---|
| Module | `PAY — Tính lương` |
| Trạng thái | `Đang nghiên cứu — còn câu hỏi chặn BA breakdown` |
| Người phụ trách | BA/PO — hieudt |
| Cập nhật | 11/09/2026 |
| BRD dự kiến | Một BRD cấp module: `BRD.ERP.PAY-Payroll.md` |
| Các khu vực nghiệp vụ | Lương (`PAY`), bảo hiểm (`SI`), thuế TNCN (`PIT`) |

### Cách đọc

- Đọc §§1–8 để hiểu module trong khoảng 10 phút.
- PO xem §7 để biết hướng đã chốt và điểm còn mở.
- BA dùng §9 để bắt đầu breakdown feature.
- Chỉ mở §10 khi cần kiểm tra evidence hoặc lịch sử quyết định.

## 1. Vì sao cần module Tính lương?

Cuối tháng, HR và Kế toán phải gom thông tin từ hồ sơ, hợp đồng, chấm công, tăng ca, phụ cấp
và nghiệm thu. Kế toán tiếp tục ghép các nguồn đó trong Excel, tự kiểm tra mức bảo hiểm/thuế,
rồi giải thích từng sai lệch khi nhân viên thắc mắc.

Ba vấn đề lớn cần giải quyết:

- Số liệu đến từ nhiều nơi, dễ thiếu hoặc bị nhập lại.
- Một con số lương khó truy về công, chính sách và khoản điều chỉnh gốc.
- Trách nhiệm giữa HR, Kế toán lương và Tài chính chưa đi theo một luồng thống nhất.

Module Tính lương cần biến các nguồn đã chốt thành một bảng lương giải thích được, đi qua xác
nhận và duyệt, rồi tạo đầu ra cho nhân viên, Kế toán và Tài chính.

## 2. Module phục vụ ai?

| Actor | Họ cần hoàn thành việc gì? | Giá trị nhận được |
|---|---|---|
| HR Officer | Chuẩn bị đúng hồ sơ và thông tin cá nhân | Không phải nhập lại dữ liệu lương ở nhiều nơi |
| HR Manager | Chốt dữ liệu nhân sự và duyệt bảng lương | Biết bảng lương dựa trên dữ liệu nào trước khi ký |
| Kế toán lương | Cấu hình, chạy, kiểm tra và bàn giao bảng lương | Giảm ghép Excel; giải thích được từng khoản |
| Finance Manager | Kiểm tra và duyệt việc chi trả | Nhận số liệu đã được HR duyệt, không sửa lại bảng lương |
| Nhân viên | Xem và phản hồi phiếu lương | Biết mình được tính như thế nào và tra cứu được lịch sử |
| Tổ trưởng | Xác nhận công/nghiệm thu cho lao động hiện trường | Tiền công có căn cứ thay vì đối chiếu bằng lời |

## 3. Luồng nghiệp vụ khái quát

```mermaid
flowchart LR
  A["HR chuẩn bị hồ sơ, hợp đồng và chính sách"] --> B["HR/Kế toán chốt công và nghiệm thu"]
  B --> C["Kế toán lập và chạy bảng lương"]
  C --> D["Kế toán kiểm tra sai lệch"]
  D --> E["Nhân viên xem và phản hồi phiếu nháp"]
  E --> F["HR Manager duyệt bảng lương"]
  F --> G["Phát hành phiếu và bảng kê"]
  G --> H["Tài chính thực hiện quy trình chi"]
  F --> I["Sai lệch phát hiện sau duyệt"]
  I --> J["Ghi nhận điều chỉnh có nguồn gốc"]
  J --> C
```

Luồng bắt đầu khi thông tin nhân sự và kỳ công đã sẵn sàng. Payroll kết thúc khi bảng lương
đã duyệt, phiếu/bảng kê đã phát hành và số liệu đã được bàn giao cho Tài chính. Lệnh chuyển
tiền, hạch toán và kê khai bên ngoài không thuộc Payroll.

## 4. Module gồm những phần chính nào?

| Capability | Dùng để làm gì? | Actor chính | Kết quả |
|---|---|---|---|
| `CAP-PAY-001` — Chuẩn bị chính sách | Khai báo cách tổ chức tính lương, bảo hiểm và thuế | Kế toán lương | Có bộ khung dùng ổn định theo từng thời kỳ |
| `CAP-PAY-002` — Nhận dữ liệu đầu vào | Nhận thông tin người, công, tăng ca, phụ cấp và nghiệm thu | HR/Kế toán | Mỗi đầu vào có nguồn và trạng thái sẵn sàng |
| `CAP-PAY-003` — Chạy lương | Tạo kết quả lương cho từng người trong kỳ | Kế toán lương | Có bảng lương và có thể giải thích từng khoản |
| `CAP-PAY-004` — Kiểm tra và phản hồi | Tìm thiếu/sai và nhận thắc mắc trước khi duyệt | Kế toán/Nhân viên | Vấn đề được xử lý trước khi bảng bị khóa |
| `CAP-PAY-005` — Duyệt bảng lương | Đưa bảng qua kiểm soát của HR Manager | HR Manager | Có kết quả được phê duyệt và không thay đổi tùy tiện |
| `CAP-PAY-006` — Phát hành và bàn giao | Tạo phiếu, bảng kê, Excel và dữ liệu cho Tài chính | Kế toán lương | Mỗi bên nhận đúng đầu ra cần dùng |
| `CAP-PAY-007` — Xử lý sau kỳ | Ghi nhận sai lệch, khiếu nại và điều chỉnh | Kế toán/Nhân viên | Không cần sửa ngược bảng đã duyệt |
| `CAP-PAY-008` — Tuân thủ và báo cáo | Tính bảo hiểm/thuế và tổng hợp chi phí | Kế toán/Finance Manager | Có số liệu đối chiếu và phục vụ nghĩa vụ định kỳ |

## 5. Người dùng phải chuẩn bị gì?

| Nhóm cần chuẩn bị | Người phụ trách chính | Phục vụ việc gì? |
|---|---|---|
| Cách tổ chức kỳ lương và nhóm người lao động | Kế toán lương/HR | Chọn đúng cách chạy lương |
| Thành phần lương và mẫu áp dụng | Kế toán lương | Xác định các khoản cần tính và trình bày |
| Chính sách phụ cấp và tăng ca | HR/Kế toán | Chuyển công và chính sách thành tiền |
| Chính sách bảo hiểm và thuế theo thời kỳ | Kế toán; người duyệt còn cần chốt | Tính đúng nghĩa vụ và lương thực nhận |
| Quyền chạy, kiểm tra, duyệt và xem | HR Manager/Kế toán | Phân tách trách nhiệm và bảo vệ dữ liệu nhạy cảm |
| Cách gửi phiếu và bàn giao đầu ra | HR/Kế toán/Tài chính | Hoàn tất quy trình sau khi bảng được duyệt |

Blueprint chỉ nêu nhóm cần chuẩn bị. Field, công thức, điều kiện và màn hình cụ thể thuộc bước
BA discovery và SRS.

## 6. Module nhận gì và tạo ra gì?

| Payroll nhận | Đến từ | Payroll tạo | Người/bộ phận nhận |
|---|---|---|---|
| Thông tin người lao động và thỏa thuận lương | Hồ sơ/Hợp đồng | Kết quả lương theo người | Kế toán, HR, nhân viên |
| Ngày công, nghỉ, lễ và tăng ca đã chốt | Chấm công và các nghiệp vụ HR | Khoản lương theo công | Kế toán lương |
| Giờ hoặc sản lượng đã nghiệm thu | PM/Nghiệm thu | Khoản lương theo ca/sản lượng | Kế toán, tổ trưởng, người lao động |
| Phụ cấp, khoản cộng/trừ và điều chỉnh | HR/Kế toán | Tổng thu nhập và khấu trừ | Kế toán, nhân viên |
| Chính sách bảo hiểm và thuế | Thiết lập theo thời kỳ | Lương thực nhận và bảng kê | Kế toán, Finance Manager |
| Bảng lương đã duyệt | Payroll | Phiếu lương và dữ liệu cần chi | Nhân viên và Tài chính |

## 7. Hướng sản phẩm đã chốt và điểm còn mở

### 7.1 Các hướng chính đã chốt

- `DEC-PAY-005`: bảng đã duyệt không sửa; sai lệch được ghi nhận thành điều chỉnh có nguồn gốc.
- `DEC-PAY-009`: tổ chức cấu hình theo hai lớp — thành phần lương và mẫu bảng lương.
- `DEC-PAY-011`: không cho ghi đè trực tiếp kết quả do hệ thống tính.
- `DEC-PAY-012`: nhân viên được xem và phản hồi phiếu trước khi duyệt.
- `DEC-PAY-013`: HR Manager duyệt bảng lương; Finance Manager duyệt chi.
- `DEC-PAY-019`: chi trả thuộc module Tài chính, không thuộc Payroll.
- `DEC-PAY-021`: Payroll có một BRD; PAY, SI và PIT là các khu vực nghiệp vụ/nhóm SRS.

### 7.2 Những điểm cần PO/stakeholder làm rõ tiếp

| Nhóm câu hỏi | Vì sao quan trọng? |
|---|---|
| Lịch sử thay đổi lương được sở hữu ở hồ sơ hay hợp đồng? | Quyết định cách xử lý đổi lương giữa kỳ và truy lĩnh |
| Người vừa nhận lương tháng vừa có công ca được xếp thế nào? | Ảnh hưởng mẫu và cách lập bảng |
| Duyệt bảng lương dùng trạng thái nội bộ hay workflow dùng chung? | Ảnh hưởng dependency và phạm vi MVP |
| Sai lệch sau duyệt có được thanh toán bổ sung ngay trong kỳ? | Ảnh hưởng điều chỉnh, bảo hiểm và thuế |
| Ai nhập và ai duyệt chính sách bảo hiểm/thuế? | Ảnh hưởng kiểm soát và trách nhiệm pháp lý |
| Mức độ xem lương của quản lý/BOD là gì? | Ảnh hưởng quyền và dữ liệu nhạy cảm |
| Tài chính phản hồi trạng thái chi theo bảng hay từng người? | Ảnh hưởng điểm kết thúc của Payroll |
| PAY.002 nên là một feature lớn hay tách theo hành trình? | Ảnh hưởng cách BA breakdown SRS |

Danh sách đầy đủ 18 câu hỏi nằm ở §10.3.

## 8. Phạm vi dự kiến

| Giai đoạn | Người dùng hoàn thành được việc gì? | Chưa làm |
|---|---|---|
| MVP | Chạy một kỳ lương văn phòng từ kỳ công đã chốt đến bảng được duyệt, phiếu, Excel và điều chỉnh kỳ sau | Nông trường; tự động nhận trạng thái chi; case nâng cao |
| Pilot | Thêm lương theo ca/sản lượng và hỗ trợ người lao động hiện trường | Báo cáo/phân bổ nâng cao |
| Later | Đối chiếu tuân thủ sâu hơn, nối Tài chính đầy đủ và xử lý các trường hợp đặc biệt | Ngoài phạm vi được PO loại |

`[Cần xác nhận]` Phasing này vẫn là đề xuất; PO chưa chốt cách tách PAY.002 và thứ tự delivery.

## 9. Gợi ý để BA breakdown

### 9.1 BRD cấp module

Chỉ tạo một `BRD.ERP.PAY-Payroll.md`, mô tả vấn đề, actor, luồng tổng quát, tám capability,
boundary với HRM/PM/FM và phạm vi MVP.

### 9.2 Các nhóm feature cần discovery tiếp

| Nhóm feature | User outcome | Capability | BA cần làm rõ trước khi viết SRS |
|---|---|---|---|
| Cấu hình cách tính lương | Kế toán dựng được bộ khung dùng cho từng nhóm người | `CAP-PAY-001` | Cách chọn mẫu, hiệu lực và quyền thay đổi |
| Lập và chạy kỳ lương | Kế toán tạo được bảng lương giải thích được | `CAP-PAY-002/003` | Nguồn, thời điểm chốt, cách tính và ngoại lệ |
| Kiểm tra, phản hồi và duyệt | Các bên xử lý sai lệch trước khi khóa bảng | `CAP-PAY-004/005` | Trạng thái, quyền, thời hạn và workflow |
| Phiếu lương và đầu ra | Nhân viên/Kế toán/Tài chính nhận đúng kết quả | `CAP-PAY-006` | Kênh, định dạng và điểm bàn giao |
| Điều chỉnh sau kỳ | Sai lệch có đường xử lý rõ | `CAP-PAY-007` | Loại điều chỉnh, thời điểm và ảnh hưởng kỳ sau |
| Bảo hiểm và thuế TNCN | Kế toán ra lương thực nhận và bảng kê | `CAP-PAY-008` | Chính sách, owner, trường hợp lao động và đối chiếu |

Tên/mã SRS chỉ được chốt sau khi BA hoàn tất discovery; blueprint không đặt trước FR, RULE,
field, công thức hoặc màn hình.

## 10. Phụ lục truy vết

<details>
<summary>10.1 Evidence Index</summary>

| Evidence ID | Nguồn |
|---|---|
| `EV-PAY-001` | [Hiện trạng tài liệu Connext](../../rnd/payroll-current-state-2026-09-09.md) |
| `EV-PAY-002` | [MISA — Thiết lập Payroll](../../research/Misa-Payroll-Setup-2026-09-09.md) |
| `EV-PAY-003` | [MISA — Thành phần và mẫu lương](../../research/Misa-Salary-Components-And-Templates-2026-09-09.md) |
| `EV-PAY-004` | [MISA — Dữ liệu đầu vào](../../research/Misa-Salary-Data-Inputs-2026-09-09.md) |
| `EV-PAY-005` | [MISA — Chạy lương](../../research/Misa-Payroll-Run-2026-09-09.md) |
| `EV-PAY-006` | [MISA — Thuế và chi trả](../../research/Misa-Tax-And-Payment-2026-09-09.md) |
| `EV-PAY-007` | [Tổng hợp hệ thống MISA](../../research/Misa-Payroll-System-Synthesis-2026-09-09.md) |
| `EV-PAY-008` | [Tham số pháp lý Việt Nam](../../research/vn-payroll-legal-parameters-2026-09-09.md) |
| `EV-PAY-009` | [Gap analysis lịch sử](../../rnd/payroll-gap-analysis-2026-09-09.md) |
| `EV-PAY-010` | [Kế hoạch delivery lịch sử](../../plans/payroll-module-2026-09-09.md) |

</details>

<details>
<summary>10.2 Decision Register đầy đủ</summary>

Nguồn lịch sử có 8 quyết định tại current state §7 và 12 quyết định tại MISA synthesis §9.
Gap analysis ghi “9 + 11”; đây là lỗi kiểm đếm.

| ID | Trạng thái | Hướng đã ghi nhận | Nguồn/lịch sử |
|---|---|---|---|
| `DEC-PAY-001` | Đã chốt | Phạm vi gồm lương, phụ cấp, OT, bảo hiểm, PIT, khoản cộng/trừ, phiếu và bảng kê | Current state §7 |
| `DEC-PAY-002` | Đã chốt | Tạm ứng làm sau ở đơn từ; Payroll hiện vẫn nhận khoản tạm ứng | Current state §7 |
| `DEC-PAY-003` | Đã chốt | PM cung cấp công/sản lượng và đơn giá; Payroll tính thành tiền | Current state §7 |
| `DEC-PAY-004` | Đã chốt | Payroll áp chính sách OT trên giờ đã chốt | Current state §7 |
| `DEC-PAY-005` | Đã chốt | Một kỳ lương gắn kỳ công đã khóa; bảng duyệt bất biến; sai lệch sang điều chỉnh | Current state §7 |
| `DEC-PAY-006` | Bị thay thế | PAY/SI/PIT từng được dự kiến có ba BRD | `DEC-PAY-021` thay thế |
| `DEC-PAY-007` | Đã chốt | Chưa tách LOGIC; công thức sẽ do SRS sở hữu | Current state §7 |
| `DEC-PAY-008` | Hoàn tất | Nghiên cứu MISA được lưu tại repo nghiên cứu | Current state §7 — quyết định quy trình |
| `DEC-PAY-009` | Đã chốt | Dùng hai lớp thành phần lương và mẫu bảng lương | MISA synthesis §9 A1 |
| `DEC-PAY-010` | Đã chốt | Khoản lương có thông tin thuế; có mức lương đóng bảo hiểm riêng | MISA synthesis §9 A2 |
| `DEC-PAY-011` | Đã chốt | Không ghi đè kết quả hệ thống; điều chỉnh phải có lý do và dấu vết | MISA synthesis §9 A3 |
| `DEC-PAY-012` | Đã chốt | Gửi phiếu nháp có hạn phản hồi và xử lý thắc mắc | MISA synthesis §9 A4 |
| `DEC-PAY-013` | Đã chốt | HR Manager duyệt bảng lương; Finance Manager duyệt chi | MISA synthesis §9 A5 |
| `DEC-PAY-014` | Đã chốt | Bảng đi qua Nháp, Đã tính, Chờ duyệt, Trả về/Đã duyệt và Đã chi trả | MISA synthesis §9 A6 |
| `DEC-PAY-015` | Đã chốt | Kỳ công cần thêm thông tin thử việc và đi muộn/về sớm | MISA synthesis §9 B1 |
| `DEC-PAY-016` | Đã chốt | Phụ cấp theo ngày có cơ sở mặc định và có thể lựa chọn cách áp | MISA synthesis §9 B2 |
| `DEC-PAY-017` | Đã chốt | Phụ cấp tháng khi vào/nghỉ giữa kỳ được phân bổ theo công hưởng lương | MISA synthesis §9 B3 |
| `DEC-PAY-018` | Đã chốt | Thiết lập phụ cấp thuộc khu vực Payroll | MISA synthesis §9 B4 |
| `DEC-PAY-019` | Đã chốt | Chi trả thuộc Tài chính; Payroll bàn giao bảng lương đã duyệt | MISA synthesis §9 B5 |
| `DEC-PAY-020` | Đã chốt một phần | Cách áp thuế theo từng người còn phụ thuộc Hồ sơ/Hợp đồng | MISA synthesis §9 B6 |
| `DEC-PAY-021` | Đã chốt | Một BRD Payroll; PAY/SI/PIT là khu vực nghiệp vụ hoặc nhóm SRS | PO xác nhận 10/09/2026 |

</details>

<details>
<summary>10.3 Danh sách câu hỏi mở đầy đủ</summary>

1. Lịch sử lương hiệu lực nằm ở hợp đồng hay hồ sơ?
2. Nhóm/mẫu lương xử lý người có cả lương tháng và công ca thế nào?
3. Duyệt dùng trạng thái nội bộ, APV hay WFA?
4. Có bảng bổ sung cùng kỳ hay chỉ điều chỉnh kỳ sau?
5. Nghỉ việc giữa kỳ gộp vào kỳ hay chạy riêng?
6. Phụ cấp đổi theo chức vụ có hiệu lực ngay hay từ kỳ sau?
7. Từ thời điểm nào Payroll chặn mở lại kỳ công?
8. Ai nhập và ai duyệt chính sách bảo hiểm/thuế?
9. Department Manager và BOD được xem mức chi tiết nào?
10. Người không có tài khoản nhận/xác nhận phiếu bằng cách nào?
11. Ai nhập và xác nhận thay đổi tài khoản ngân hàng?
12. MVP có hỗ trợ thỏa thuận lương thực nhận không?
13. Phương pháp thuế và người phụ thuộc được sở hữu ở đâu?
14. Nhật ký cần lưu gì và ai được xem?
15. Trạng thái Đã chi trả tính theo bảng hay từng người/đợt?
16. PM bỏ thành tiền hay giữ số ước tính không dùng trả lương?
17. Truy thu có trần và cần người lao động xác nhận dòng âm không?
18. PAY.002 và phasing nên được tách lại theo hành trình nào?

</details>

<details>
<summary>10.4 Tài liệu thiết kế chi tiết lịch sử</summary>

- [Product Narrative/Functional Blueprint ngày 10/09/2026](../../rnd/payroll-module-blueprint-2026-09-10.md)
  — dùng khi BA cần đào sâu scenario, dependency hoặc câu hỏi; không phải entry point.
- [Delivery plan ngày 09/09/2026](../../plans/payroll-module-2026-09-09.md) — được tạo trước
  `DEC-PAY-021`; không phải source of truth về cấu trúc BRD/SRS hoặc phasing.

</details>
