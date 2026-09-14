# Kế hoạch chia nhỏ — Module Tính lương (PAY · SI · PIT)

> **Kế hoạch lịch sử:** Entry point và quyết định hiện hành nằm tại
> [Module Research Blueprint — Tính lương](../modules/payroll/README.md). Cấu trúc ba BRD trong
> kế hoạch này đã bị `DEC-PAY-021` thay thế bằng một BRD cấp module; phasing còn chờ
> `OQ-PAY-018`.

## Nguồn và phạm vi

| | |
|---|---|
| **Ngày** | 09/09/2026 |
| **Người lập** | BA/PO — hieudt |
| **Nguồn** | [Hiện trạng tài liệu](../rnd/payroll-current-state-2026-09-09.md) · [Tổng hợp MISA](../research/Misa-Payroll-System-Synthesis-2026-09-09.md) · [Phân tích khoảng trống](../rnd/payroll-gap-analysis-2026-09-09.md) · [Tham số pháp lý](../research/vn-payroll-legal-parameters-2026-09-09.md) |
| **Trong phạm vi** | Lương gộp, phụ cấp, tiền làm thêm giờ, bảo hiểm bắt buộc, thuế thu nhập cá nhân, lương thực nhận. Khoản cộng và khoản trừ nhập theo kỳ. Cột tạm ứng. Phiếu lương và xác nhận theo từng người. Xuất bảng lương, bảng kê bảo hiểm và bảng kê thuế. |
| **Ngoài phạm vi** | Chi trả lương (thuộc module Tài chính). Quyết toán thuế năm. Bảng tạm ứng (thuộc đơn từ). Thang bảng lương. Lương NET. |
| **Bản mô tả module** | [Product Narrative / Functional Module Blueprint (10/09/2026)](../rnd/payroll-module-blueprint-2026-09-10.md) — đọc trước khi viết BRD; mục I và K của bản này đề xuất thay đổi kế hoạch lát, chưa áp dụng cho tới khi PO quyết. |
| **Đơn vị bàn giao** | Một lát gồm một phần sản phẩm kiểm chứng được và bộ tài liệu tương ứng trong `erp-docs`. FR gắn về lát sau khi SRS được viết. |

> 📊 Sơ đồ phụ thuộc: [diagrams/payroll-module.flowchart.mmd](diagrams/payroll-module.flowchart.mmd)

Một cạnh trong sơ đồ nghĩa là lát nguồn phải hoàn thành trước lát đích. S3, S4 và S5 độc lập nhau sau S2. S6 và S7 nối tiếp. S8 cần S3, S5 và S7.

## Danh sách lát theo thứ tự thực hiện

### Lát S0a — Hoàn thiện tài liệu hiện có
- **Mô tả:** Đăng ký mã `PAY`, `SI`, `PIT` vào bảng mã khu vực. Chuyển `SRS.ERP.ST.001` sang `modules/HRM/payroll/allowance/` theo bảng ánh xạ đường dẫn. Khai thực thể `dòng công ca` tại TMB.004 và LOGIC.TMB.001; bỏ phần thành tiền tại FR-TMB.004-04, BR-PM-07, RULE-TMB.L001-03 và RULE-TMB.L001-05. Chốt tại nhánh OT: hệ số lưu ở chính sách và áp tại module Lương; hệ số nhận số thập phân; `converted_hours` chỉ hiển thị; chính sách OT không áp cho chế độ Công nhật và Tự do; bỏ tham chiếu tới `LOGIC.ATT.001`. Thêm vào `timesheet_period_rows` trạng thái thử việc hoặc chính thức trong kỳ, số lần và số phút đi muộn về sớm. Thêm nhóm "Tính lương" vào sidebar.
- **Kết quả kiểm chứng được:** Mọi đầu vào của lương có tên trường và tài liệu sở hữu. Không còn hai tài liệu mô tả khác nhau về tiền tại ranh giới PM và ATT. Sidebar hiển thị nhóm "Tính lương".
- **Phụ thuộc:** Không.
- **Phạm vi:** M.
- **Bàn giao giữa module:** PM chuyển cho Lương giờ, sản lượng và đơn giá đóng băng theo từng ca. ATT giữ nguyên RULE-ATT-09.
- **Tài liệu:** `doc-naming.md`; ST.001 (di chuyển); TMB.004; LOGIC.TMB.001; BRD PM; BRD OT; OT.002; OT.006; ATT.001; `hrm.ts`.
- **Mục cần PO duyệt:** Bảng ánh xạ đường dẫn ST.001. Data Dictionary của `dòng công ca`.

### Lát S0b — Ba BRD
- **Mô tả:** Viết `BRD.ERP.PAY-Payroll.md` gồm bối cảnh hai nhóm nhân sự, vòng đời bảng lương, ranh giới với ATT, PM, FM, PF và CT, phạm vi và ngoài phạm vi. Viết `BRD.ERP.SI` và `BRD.ERP.PIT` dẫn về BRD PAY cho bối cảnh chung.
- **Kết quả kiểm chứng được:** Ba BRD ở trạng thái Draft, có Business Requirement, Business Rule, sơ đồ AS-IS và TO-BE, Open Questions.
- **Phụ thuộc:** S0a.
- **Phạm vi:** M.
- **Bàn giao giữa module:** BRD PAY nêu điểm nhận trạng thái chi trả từ FM và các đầu vào thuế theo người do PF và CT cung cấp.
- **Mục cần PO duyệt:** Năm bước của luồng viết BRD cho từng tài liệu.

### Lát S1 — Thành phần lương và mẫu bảng lương
- **Mô tả:** Viết `SRS.ERP.PAY.001-Salary-Components-And-Templates.md`. Hệ thống có sẵn danh mục thành phần lương gồm biến từ hồ sơ, chấm công, nghiệm thu, thu nhập, khấu trừ và tổng. Mỗi thành phần có loại xác định nguồn dữ liệu, tính chất, cờ thuế ba trạng thái, định mức miễn thuế, công thức và cách hiển thị trên phiếu lương. Mẫu bảng lương áp theo chế độ tính công, gồm danh sách cột và công thức riêng của mẫu. Mẫu và công thức có hiệu lực theo kỳ. Kỳ lương trùng kỳ công. Quy tắc làm tròn và đơn giá giờ cho tiền làm thêm của nhân sự Hành chính đặt tại đây.
- **Kết quả kiểm chứng được:** Kế toán bật thành phần cần dùng, tạo mẫu Văn phòng và mẫu Nông trường, xem trước cột. Mỗi công thức có một ví dụ số tính tay ra đúng kết quả.
- **Phụ thuộc:** S0b.
- **Phạm vi:** L. Tách phần mẫu bảng lương thành tài liệu riêng khi PO đồng ý.
- **Bàn giao giữa module:** Biến chấm công ánh xạ một-một với cột của `timesheet_period_rows`. Biến nghiệm thu ánh xạ với `dòng công ca`.
- **Mục cần PO duyệt:** Danh mục thành phần tối thiểu. Hai mẫu mặc định.

### Lát S2 — Bảng lương gộp cho nhân sự Hành chính
- **Mô tả:** Viết phần lõi của `SRS.ERP.PAY.002-Payroll-Period.md`. Kế toán lập bảng lương từ `kỳ công` đã khoá theo mẫu Văn phòng. Hệ thống đọc hợp đồng hiệu lực trong kỳ để lấy lương thoả thuận và tỉ lệ hưởng lương. Lương ngày công = lương thoả thuận × tỉ lệ hưởng lương × (công đi làm + công phép hưởng lương + công lễ) ÷ công chuẩn. Bảng lương có trạng thái Nháp và Đã tính. Hệ thống cảnh báo và chặn khi thiếu hợp đồng hiệu lực, thực lĩnh âm hoặc ô lỗi. Mỗi ô hiển thị công thức, tham số và nguồn. Ô công thức không nhận giá trị nhập tay. Ở trạng thái Nháp, kế toán tính lại toàn bộ bảng từ nguồn.
- **Kết quả kiểm chứng được:** Bảng lương gộp Văn phòng ở trạng thái Đã tính cho một kỳ. Ví dụ số cho ba trường hợp: người vào giữa tháng, người có phép, người có ngày lễ.
- **Phụ thuộc:** S1.
- **Phạm vi:** L.
- **Bàn giao giữa module:** ATT cung cấp `timesheet_period_rows` của kỳ đã khoá. Bảng lương ghi lại phiên bản mẫu và tham số hiệu lực tại kỳ.
- **Mục cần PO duyệt:** Ví dụ số. Quy tắc bảng quay về Nháp khi có thay đổi.

### Lát S3 — Lương nghiệm thu cho nhân sự Công nhật và Tự do
- **Mô tả:** Mở rộng PAY.002 với mẫu Nông trường. Hệ thống cộng dồn `dòng công ca` thuộc kỳ đã khoá theo từng người: giờ đã nghiệm thu × đơn giá giờ đóng băng, sản lượng đã nghiệm thu × đơn giá khoán đóng băng. Mỗi dòng tiền dẫn về ca, loại việc, đơn giá và người nghiệm thu. Lao động thuê ngoài không có dòng trên bảng lương. Ca chưa nghiệm thu tại thời điểm khoá kỳ không được tính; nghiệm thu muộn đi qua phần bổ sung từ kỳ trước.
- **Kết quả kiểm chứng được:** Bảng lương của một tổ nông trường. Một ca theo giờ và một ca theo sản lượng cho ra đúng số của LOGIC.TMB.001.
- **Phụ thuộc:** S0a, S2.
- **Phạm vi:** M.
- **Bàn giao giữa module:** Module Lương chỉ đọc bốn trường của `dòng công ca`: giờ, sản lượng, đơn giá đóng băng, kỳ công.
- **Mục cần PO duyệt:** Cách xử lý người có cả lương tháng và lương ca trong cùng kỳ.

### Lát S4 — Phụ cấp, tiền làm thêm giờ, khoản cộng trừ, tạm ứng
- **Mô tả:** Sửa nội dung ST.001: cờ thuế ba trạng thái, định mức miễn thuế có hiệu lực, cờ tính vào lương đóng bảo hiểm, cơ sở quy đổi cho đơn vị ngày với mặc định là công đi làm, cách chia phụ cấp tháng theo tỉ lệ công hưởng lương trên công chuẩn. Mở rộng PAY.002: tiền làm thêm giờ = giờ làm thêm theo loại ngày × hệ số của chính sách OT hiệu lực × đơn giá giờ; khoản cộng và khoản trừ nhập theo kỳ, có lý do, người nhập và nhập khẩu theo mẫu; cột tạm ứng trừ trước thực lĩnh; hệ thống cảnh báo khi tổng khoản trừ vượt 30 % lương thực trả.
- **Kết quả kiểm chứng được:** Bảng lương gộp có đủ phụ cấp, tiền làm thêm giờ, thưởng, phạt và tạm ứng. Mỗi khoản nhập tay có lý do và người nhập.
- **Phụ thuộc:** S2.
- **Phạm vi:** M.
- **Bàn giao giữa module:** Hệ số làm thêm đọc từ OT.001 đến OT.005. Giờ làm đêm và giờ làm thêm ngày nghỉ, ngày lễ là biến bổ sung sau khi nhánh OT hoàn thành đợt sửa.
- **Mục cần PO duyệt:** Danh sách cơ sở quy đổi phụ cấp. Mẫu nhập khẩu khoản cộng trừ.

### Lát S5 — Duyệt bảng lương và điều chỉnh kỳ trước
- **Mô tả:** Mở rộng PAY.002 với vòng đời Nháp → Đã tính → Chờ duyệt → Đã duyệt → Đã chi trả, kèm nhánh Trả về. HR Manager duyệt hoặc trả về kèm lý do. Bảng đã duyệt không thay đổi và không mở lại. Phần bổ sung từ kỳ trước và sai lệch nguồn phát sinh sau duyệt trở thành dòng điều chỉnh trên bảng lương kỳ kế tiếp, mang ngày gốc. Kế toán xem bảng so sánh giữa bảng lương và nguồn hiện tại ở chế độ chỉ đọc. Trạng thái Đã chi trả nhận từ module Tài chính; trong giai đoạn này kế toán đánh dấu tay.
- **Kết quả kiểm chứng được:** Một kỳ đi từ Nháp đến Đã duyệt. Một kỳ công được mở lại và khoá lại tại ATT sinh đúng dòng điều chỉnh ở bảng lương kỳ sau.
- **Phụ thuộc:** S2.
- **Phạm vi:** M.
- **Bàn giao giữa module:** Nhận `period_supplements` ở trạng thái đã chuyển từ ATT. Phát bảng lương đã duyệt cho FM.
- **Mục cần PO duyệt:** Điều kiện vào Chờ duyệt. Quyền của HR Manager theo từng bước.

### Lát S6 — Bảo hiểm bắt buộc
- **Mô tả:** Sửa CT.005: thêm lương đóng bảo hiểm với giá trị mặc định theo quy tắc cấp công ty, cờ tham gia bảo hiểm kèm ngày bắt đầu, tỉ lệ hưởng lương. Viết `SRS.ERP.SI.001-Social-Insurance.md`: tham số có hiệu lực theo thời gian gồm tỷ lệ đóng hai phía, mức tham chiếu, trần đóng BHXH và BHYT, lương tối thiểu vùng và trần đóng BHTN, kinh phí công đoàn, đoàn phí; điều kiện tham gia gồm hợp đồng từ đủ một tháng, thử việc không đóng, nghỉ không hưởng lương từ 14 ngày làm việc trong tháng không đóng; phần người lao động và phần người sử dụng lao động trên bảng lương; bảng kê bảo hiểm tháng xuất Excel.
- **Kết quả kiểm chứng được:** Bảng lương có khấu trừ bảo hiểm đúng trần. Bảng kê bảo hiểm tháng đối chiếu được với hồ sơ kê khai.
- **Phụ thuộc:** S4.
- **Phạm vi:** M.
- **Bàn giao giữa module:** Vùng lương tối thiểu gắn theo nông trường hoặc dự án, hồ sơ nhân sự ghi đè được.
- **Mục cần PO duyệt:** Giá trị mặc định của tham số. Cách xử lý người có dưới 14 ngày công.

### Lát S7 — Thuế thu nhập cá nhân và lương thực nhận
- **Mô tả:** Sửa PF.001: mã số thuế, người phụ thuộc có tháng bắt đầu và tháng kết thúc giảm trừ, số sổ bảo hiểm, vùng lương tối thiểu. Viết `SRS.ERP.PIT.001-Personal-Income-Tax.md`: tham số có hiệu lực theo thời gian gồm giảm trừ bản thân, giảm trừ người phụ thuộc, biểu thuế luỹ tiến, ngưỡng khấu trừ 10 %, định mức miễn tiền ăn giữa ca; thu nhập chịu thuế, khoản miễn gồm phụ cấp trong định mức và tiền làm thêm giờ trong giới hạn giờ hợp pháp, giảm trừ bảo hiểm, thu nhập tính thuế; thuế theo phương pháp của từng người với mặc định theo loại đối tượng: nhân sự chính thức theo biểu luỹ tiến, thời vụ khấu trừ 10 % khi vượt ngưỡng, có cam kết thì không khấu trừ, lao động thuê ngoài không tính; bảng kê thuế tháng 16 cột; lương thực nhận.
- **Kết quả kiểm chứng được:** Bảng lương có lương thực nhận. Bảng kê thuế tháng đối chiếu với một bảng lương MISA cùng tham số cho kết quả bằng nhau.
- **Phụ thuộc:** S6.
- **Phạm vi:** L.
- **Bàn giao giữa module:** Phương pháp thuế theo người do PF và CT cung cấp sau đợt sửa hai tài liệu đó. PIT.001 quy định giá trị mặc định và vị trí ghi đè.
- **Mục cần PO duyệt:** Cách tách phần tiền làm thêm giờ vượt giới hạn. Cách lưu cam kết.

### Lát S8 — Phiếu lương, xác nhận theo từng người, xuất Excel
- **Mô tả:** Viết `SRS.ERP.PAY.003-Payslip-And-Export.md`. Hệ thống gửi phiếu lương khi bảng ở trạng thái Đã tính, kèm hạn phản hồi. Phiếu lương hiển thị công thức tại từng dòng. Nhân viên xác nhận hoặc gửi thắc mắc. Thắc mắc tạo một mục xử lý gắn với dòng của người đó. Hết hạn mà không phản hồi thì hệ thống ghi nhận là đã xác nhận. Tổ trưởng xác nhận thay người không có tài khoản; hệ thống ghi tên người xác nhận. Khi bảng Đã duyệt, phiếu lương chính thức thay bản nháp và nhân viên tra cứu được các kỳ trước. Kế toán xuất Excel bảng lương tổng và chi tiết theo mẫu đối chiếu MISA, có tổng theo đơn vị.
- **Kết quả kiểm chứng được:** Nhân viên xem và phản hồi phiếu lương trên ứng dụng. Kế toán xuất bộ Excel để đối chiếu và chuyển cho FM.
- **Phụ thuộc:** S3, S5, S7.
- **Phạm vi:** M.
- **Bàn giao giữa module:** FM nhận bảng lương đã duyệt để chi trả.
- **Mục cần PO duyệt:** Hạn phản hồi mặc định. Mẫu Excel.

## Phân pha và điểm kiểm tra

| Pha | Lát | Kết quả sau pha | Điểm kiểm tra |
|---|---|---|---|
| Pha 1 — nhân sự Hành chính | S0a → S0b → S1 → S2 → S5 | Bảng lương gộp Văn phòng đi từ Nháp đến Đã duyệt; mỗi ô dẫn về nguồn; sai lệch sau duyệt hiện ở kỳ sau | Sau S2: ba ví dụ số tính tay khớp. Sau S5: kỳ công mở lại và khoá lại tại ATT sinh đúng dòng điều chỉnh |
| Pha 2 — nhân sự nông trường và khoản thêm | S3 song song S4 | Bảng lương tổ nông trường từ nghiệm thu; phụ cấp, tiền làm thêm giờ, thưởng, phạt, tạm ứng | Sau S3: một ca giờ và một ca sản lượng khớp LOGIC.TMB.001; lao động thuê ngoài không có dòng. Sau S4: tiền làm thêm giờ đúng hệ số chính sách; phụ cấp ngày nhân với công đi làm |
| Pha 3 — khấu trừ pháp định và bàn giao | S6 → S7 → S8 | Lương thực nhận, bảng kê bảo hiểm và thuế, phiếu lương, bộ Excel | Sau S7: đối chiếu một bảng lương MISA cùng tham số cho kết quả bằng nhau. Sau S8: kế toán đối chiếu bảng lương, bảng kê và Excel |

S0a và S0b thực hiện trên branch `feat/salary`. Mỗi pha đóng thành một đợt để kiểm Version một lần cho nhiều tài liệu.

## Rủi ro và giảm thiểu

| Rủi ro | Lát | Mức độ | Giảm thiểu |
|---|---|---|---|
| Bộ tài liệu WI, PRG, ACC của PM đang được viết lại; `dòng công ca` có thể đổi cấu trúc | S0a, S3 | Cao | Khai `dòng công ca` tại TMB.004 và LOGIC.TMB.001, không phụ thuộc ACC. S3 chỉ đọc bốn trường |
| Nhánh OT chưa có lịch cho giờ làm đêm và giờ làm thêm ngày nghỉ, ngày lễ | S4 | Trung bình | Công thức lõi dùng ba cột giờ thô hiện có. Biến giờ đêm thêm vào mẫu sau |
| PF và CT chưa có lịch sửa; thuế theo người chưa có đầu vào | S6, S7 | Cao | SI và PIT quy định tham số, công thức, giá trị mặc định theo loại đối tượng và cảnh báo thiếu dữ liệu |
| PAY.001 và PAY.002 nhận nội dung từ nhiều lát | S1 đến S5 | Trung bình | Mỗi lát thêm mục và FR mới, không sửa FR đã duyệt. Tách tài liệu khi PO đồng ý |
| Di chuyển ST.001 làm sai link tại CT, PT và persona | S0a | Thấp | `doc-relinker` lập bảng ánh xạ; chạy kiểm link và build |
| Tham số pháp lý thay đổi trong thời gian viết | S6, S7 | Thấp | Công thức chỉ dùng tên tham số. Giá trị mặc định ghi kèm số văn bản |
| Người dùng quen sửa tay ô bảng lương | S4 | Trung bình | Khoản cộng trừ có nhập khẩu theo mẫu. Bảng so sánh với nguồn ở chế độ chỉ đọc |

## Câu hỏi mở

- Người có cả lương tháng và lương ca trong cùng kỳ được tính theo mẫu nào? (chốt tại S3)
- Giờ làm đêm và giờ làm thêm ban đêm được ghi nhận ở cột nào của kỳ công? (chốt tại S4 sau đợt sửa OT)
- Phương pháp khấu trừ thuế của từng người lấy từ trường nào của hồ sơ và hợp đồng? (chốt tại S7 sau đợt sửa PF và CT)
- Sản lượng khoán cho cả tổ được chia cho từng người theo quy tắc nào? (sau pha 3)
- Đơn giá riêng theo nhóm nhân sự có được đưa vào không? (sau pha 3)
- Module Tài chính báo trạng thái đã chi trả về bảng lương bằng cách nào? (chốt tại S5)

## Bàn giao

- Lát sẵn sàng thực hiện: S0a.
- Work item Jira được tạo bằng `work-item-author` sau khi tài liệu của từng pha đã merge và push. Kế hoạch này không tạo Jira.
