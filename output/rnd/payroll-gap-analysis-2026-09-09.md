# Gap Analysis — Quy trình tính lương MISA so với bộ docs Connext hiện tại

## 1. Thông tin

| | |
|---|---|
| **Ngày** | 09/09/2026 |
| **Người phân tích** | BA/PO — hieudt |
| **Bài toán** | Đối chiếu từng bước quy trình tính lương của MISA AMIS Tiền lương với bộ docs Connext hiện có, chỉ ra nghiệp vụ còn thiếu, mức chặn của từng khoảng trống và những gì phải hoàn thiện ở tài liệu hiện có trước khi viết module Lương. |
| **Nguồn MISA** | [Tổng hợp hệ thống MISA 09/09/2026](../research/Misa-Payroll-System-Synthesis-2026-09-09.md) và năm tài liệu khối trong `output/research/` |
| **Nguồn Connext** | [Hiện trạng docs 09/09/2026](./payroll-current-state-2026-09-09.md) |
| **Pháp lý** | [Tham số pháp lý tính lương 09/09/2026](../research/vn-payroll-legal-parameters-2026-09-09.md) |
| **Quyết định PO đã chốt** | 9 quyết định trước khảo sát (hiện trạng §7) + 11 quyết định sau interview (tổng hợp MISA §9) |
| **Kết luận** | **Viết mới toàn bộ module Lương trên nền hợp đồng dữ liệu đã có**: 5 tài liệu mới (3 BRD + SRS), 1 tài liệu chuyển vị trí, 7 tài liệu hiện có phải sửa tiền đề; 4 khoảng trống chặn lương gộp, 3 chặn BHXH / thuế, còn lại không chặn. |

## 2. Những gì Connext ĐÃ có và tốt hơn MISA (giữ nguyên)

- **Dòng chốt kỳ bất biến** (`timesheet_period_rows`, RULE-ATT-09 / RULE-ATT-11) và **phần bổ sung kỳ trước** (`period_supplements`): MISA để bảng chấm công tổng hợp sửa tay mọi ô và không có dòng điều chỉnh mang ngày gốc.
- **Công chuẩn theo lịch thực tế từng người** (RULE-ATT-10): MISA có cả tuỳ chọn công chuẩn cố định, gây lệch với lịch.
- **Phép theo loại** (`paid_leave_days` một khoá mỗi loại): MISA gộp một cột "Nghỉ phép".
- **Nghiệm thu theo ca với đơn giá đóng băng** (TMB.004, LOGIC.TMB.001): MISA chỉ có bảng "Sản phẩm" nhập tay số lượng, đơn giá nằm trong công thức.
- **Hệ số OT là chính sách có hiệu lực** (OT.001–005): MISA chôn hệ số trong chuỗi công thức của mẫu.
- **Tham số có hiệu lực theo thời gian** (đã quyết cho SI / PIT): MISA chỉ giữ một giá trị hiện hành và nút "cập nhật theo quy định".
- **Ba nhóm lao động và cờ đối soát nhà thầu** (PST.001, RULE-TMB.004-15): MISA không có khái niệm lao động thuê ngoài không vào bảng lương.

## 3. Bảng đối chiếu từng bước quy trình MISA

Mức chặn: **G** = chặn lương gộp (S1–S3), **T** = chặn BHXH / thuế (S4–S5), **X** = chặn xuất / phiếu lương (S6), **—** = không chặn hoặc ngoài phạm vi.

| # | Bước / thành phần MISA | Connext hiện có | Còn thiếu | Chặn | Nơi giải |
|---|---|---|---|---|---|
| 1 | Thiết lập tham số pháp lý: lương cơ sở / mức tham chiếu, trần đóng, tỷ lệ BH hai phía, biểu thuế, giảm trừ, làm tròn | Chưa có | Toàn bộ, dạng tham số có hiệu lực theo ngày | T | SI.001, PIT.001 (S4, S5) |
| 2 | Kỳ lương theo đơn vị (1–2 kỳ / tháng) | RULE-ATT-11: 1 kỳ = kỳ công tháng | Không cần | — | Ghi nhận hướng mở rộng |
| 3 | Thang bảng lương (bậc × hệ số × đơn giá) | Không có | Bỏ qua đợt này | — | Open Question |
| 4 | Hồ sơ: lịch sử lương theo ngày hiệu lực, lương đóng BH riêng, tỉ lệ hưởng lương, thuế suất theo người, người phụ thuộc theo tháng, tài khoản ngân hàng | CT.005 `agreedSalary` / `baseSalary` chốt lúc ký; PF.001 thuế / BH dạng chuỗi | Lương đóng BHXH, tỉ lệ hưởng lương (thử việc), phương pháp thuế, cam kết, người phụ thuộc có tháng hiệu lực, mã số thuế có cấu trúc, vùng lương tối thiểu | T | Tiền đề PF.001 / CT.005; thuế theo người là Open Question chờ refactor PF / CT (quyết định B6) |
| 5 | Chính sách phụ cấp theo đơn vị × vị trí; cờ thuế ba trạng thái + định mức trên khoản; cờ đóng BH ở thiết lập BH | ST.001: định mức tiền, `unit` DAY / MONTH / YEAR, gán chức vụ và người | Cờ thuế ba trạng thái, định mức miễn, cờ đóng BH, cơ sở quy đổi `DAY`, chia `MONTH` theo công; **chuyển ST.001 vào module Lương** | G | ST.001 sửa + di chuyển (S3, quyết định B2–B4) |
| 6 | Chính sách khấu trừ (phạt, truy thu) | Không có | Khoản trừ thủ công theo kỳ có lý do | G | PAY.002 (S3, quyết định 1 và A3) |
| 7 | Thành phần lương: biến có loại (= nguồn), tính chất, cờ thuế, công thức, hiển thị phiếu lương; kho hệ thống 57 mã | Không có | Danh mục biến chuẩn cho Connext (hồ sơ, chấm công, nghiệm thu, thu nhập, khấu trừ, tổng) | G | PAY.001 (S1, quyết định A1) |
| 8 | Mẫu bảng lương: đối tượng, cột, công thức ghi đè, mẫu rút gọn | Không có | Hai mẫu Văn phòng / Nông trường bắt theo chế độ tính công; công thức có hiệu lực theo kỳ | G | PAY.001 (S1) |
| 9 | Bảng chấm công tổng hợp theo kỳ, khoá được, 43 cột | `timesheet_period_rows` đủ công chuẩn, đi làm, phép theo loại, lễ, không lương, vắng, 3 cột OT thô, nghiệm thu | Trạng thái thử việc / chính thức; số lần và số phút đi muộn (quyết định B1). Giờ đêm, OT nghỉ / lễ: chờ đợt refactor OT trong chấm công | Một phần | ATT.001 sửa nhẹ (S0); OT refactor (ngoài đợt này) |
| 10 | Thu nhập khác / khấu trừ khác: một bảng = một tháng × một khoản × tập nhân viên, nhập khẩu 3 bước | Không có | Khoản cộng / trừ thủ công theo kỳ, nhập khẩu theo mẫu | G | PAY.002 (S3) |
| 11 | Sản phẩm / doanh số / KPI | PM: nghiệm thu ca có giờ / sản lượng + đơn giá đóng băng | Thực thể "dòng công ca" chưa khai (LOGIC.TMB.001 nhắc nhưng không có cấu trúc dữ liệu); FR-TMB.004-04 và BR-PM-07 còn tính "thành tiền" trái quyết định 3 | G (lương nghiệm thu) | Tiền đề TMB.004 / LOGIC.TMB.001 / BRD PM (S0); PAY.002 cộng dồn (S2) |
| 12 | Tạm ứng: bảng riêng nạp vào bảng lương | Không có | Cột tạm ứng trừ vào tổng (quyết định 2); bảng tạm ứng làm sau ở đơn từ | — | PAY.002 cột (S3) |
| 13 | Lập bảng lương: ảnh chụp, tham chiếu nguồn, truy vết ô, thêm người, nhập khẩu | Không có | Toàn bộ; thêm: đọc chính sách OT / SI / PIT hiệu lực tại kỳ; cấm ghi đè ô công thức; hiện công thức tại ô | G | PAY.002 (S1, quyết định A3) |
| 14 | Quy tắc tính lương đặc biệt: điều chuyển đơn vị trong tháng, hai bảng lương / tháng, thuế 10 % trên thu nhập chịu thuế, BH khi nghỉ không lương ≥ 14 ngày | Không có | Người điều chuyển: gộp một bảng, ghi đơn vị cuối kỳ; điều kiện BH theo ngày nghỉ không lương; cơ sở 10 % theo luật | T | SI.001, PIT.001; Open Question thuế theo người |
| 15 | Kiểm tra sai lệch, cập nhật, sao lưu | Không có | Thay bằng: tính lại toàn bộ khi còn Nháp; so sánh với nguồn hiện tại chỉ đọc; sai lệch sau duyệt thành dòng điều chỉnh kỳ sau (quyết định 5) | — | PAY.002 |
| 16 | Xác nhận phiếu lương cấp dòng + thắc mắc; gửi qua ứng dụng / email | Không có; ATT.003 cho nhân viên xem công hằng ngày | Gửi phiếu ở Đã tính, hạn phản hồi, thắc mắc thành mục xử lý, tổ trưởng xác nhận thay | X | PAY.003 (S6, quyết định A4) |
| 17 | Gửi duyệt (menu), khoá bảng | Không có | Vòng đời 6 trạng thái; HR Manager duyệt; Đã duyệt bất biến | G | PAY.002 (S1, quyết định A5–A6) |
| 18 | Bảng lương tổng hợp gộp nhiều kỳ | Không cần (1 kỳ / tháng) | — | — | — |
| 19 | Bảng thuế tháng gom nhiều bảng lương, 19 cột, đẩy sang AMIS Thuế | Không có | Bảng kê thuế tháng xuất Excel; kê khai ngoài hệ thống | T | PIT.001 (S5) |
| 20 | Bảng kê BHXH tháng | MISA không có trong Tiền lương | Connext cần bảng kê BHXH / BHYT / BHTN hai phía | T | SI.001 (S4) |
| 21 | Bảng chi trả nhiều đợt, lệnh chi ngân hàng, tổng hợp chi trả | Không có | **Thuộc FM** (quyết định B5); module Lương kết thúc ở xuất bảng lương | — | Ghi Open Question cho FM |
| 22 | Tổng hợp lương theo đơn vị; báo cáo | Không có | Xuất Excel bảng lương có tổng theo đơn vị | X | PAY.003 (S6) |
| 23 | Phiếu lương, mật khẩu phiếu lương | Không có | Phiếu lương trên ứng dụng, tra cứu kỳ trước | X | PAY.003 (S6) |

Tổng hợp: chặn lương gộp (G) 8 mục (5, 6, 7, 8, 10, 11, 13, 17); chặn BHXH / thuế (T) 5 mục (1, 4, 14, 19, 20); chặn xuất (X) 3 mục (16, 22, 23); còn lại không chặn.

## 4. Nghiệp vụ phải hoàn thiện ở tài liệu hiện có trước khi viết module Lương

| Thứ tự | Tài liệu | Việc phải làm | Loại thay đổi | Lát |
|---|---|---|---|---|
| 1 | `.claude/rules/core/doc-naming.md` | Đăng ký mã `PAY`, `SI`, `PIT` (module cha HRM) | Toolkit | S0 |
| 2 | `modules/HRM/profile/allowance/SRS.ERP.ST.001-Allowance-Management.md` | Di chuyển sang `modules/HRM/payroll/allowance/` (giữ mã ST), bảng ánh xạ đường dẫn + sidebar; thêm cờ thuế ba trạng thái, định mức miễn, cờ tính vào lương đóng BH, cơ sở quy đổi `DAY`, quy tắc chia `MONTH` theo công | Cấu trúc + nội dung, Version +0.1 | S0 / S3 |
| 3 | `modules/PM/timetable/work-assignment/SRS.ERP.TMB.004-Daily-Acceptance.md`, `LOGIC.ERP.TMB.001-Rate-Resolution.md`, `modules/PM/BRD.ERP.PM-Project-Management.md` | Khai thực thể "dòng công ca" (người, ngày, loại việc, giờ / sản lượng đã nghiệm thu, đơn giá đóng băng, nguồn đơn giá, cờ đối soát, kỳ công) không cột tiền; bỏ "thành tiền" ở FR-TMB.004-04, BR-PM-07, RULE-TMB.L001-03 / 05; nêu module Lương là bên nhân | Nội dung, Version +0.1 mỗi file | S0 |
| 4 | `modules/HRM/attendance/overtime/BRD.ERP.OT-Overtime.md`, `SRS.ERP.OT.002`, `SRS.ERP.OT.006` | Chốt: hệ số lưu ở chính sách, áp tại module Lương; hệ số thập phân; `converted_hours` chỉ tham khảo; chính sách OT HRM không áp cho Công nhật / Tự do; bỏ tham chiếu `LOGIC.ATT.001` đã xoá. Giờ đêm và OT ngày nghỉ / lễ theo đợt refactor OT sắp tới | Nội dung, Version +0.1 | S0 (phần chốt); refactor OT (đợt riêng) |
| 5 | `modules/HRM/attendance/attendance-record/SRS.ERP.ATT.001-Timesheet-Management.md` | Thêm vào `timesheet_period_rows`: trạng thái thử việc / chính thức trong kỳ, số lần và số phút đi muộn / về sớm; thêm tham chiếu tới PAY.002 | Nội dung, Version +0.1 | S0 |
| 6 | `modules/HRM/contract/labor-contract/SRS.ERP.CT.005-Labor-Contract-Create-Edit.md` | Thêm lương đóng BHXH (mặc định theo quy tắc SI), tỉ lệ hưởng lương, cờ tham gia BH + ngày bắt đầu, tài khoản ngân hàng nếu chưa có | Nội dung, Version +0.1 | S4 |
| 7 | `modules/HRM/profile/user-profile/SRS.ERP.PF.001-Profile-Create.md` | Cấu trúc hoá mã số thuế, người phụ thuộc (tên, MST, tháng bắt đầu / kết thúc), số sổ BHXH, vùng lương tối thiểu; phương pháp thuế theo người và cam kết: **Open Question chờ refactor PF / CT** | Nội dung, Version +0.1 | S5 |
| 8 | `modules/HRM/attendance/leave-management/leave-type/SRS.ERP.LV.001-Create-Leave-Type.md` | Giữ `is_paid`; ghi Open Question tỷ lệ hưởng / BHXH chi trả | Không nâng | — |
| 9 | `.vitepress/sidebar/hrm.ts` | Nhóm "Tính lương" với bốn nhóm con: Thành phần và bảng lương (PAY), Phụ cấp (ST), Bảo hiểm xã hội (SI), Thuế thu nhập cá nhân (PIT) | Toolkit | S0 |

## 5. Bộ tài liệu mới cần viết

| Tài liệu | Phạm vi | Lát |
|---|---|---|
| `BRD.ERP.PAY-Payroll.md` | Bối cảnh hai nhóm nhân sự, vòng đời bảng lương, ranh giới với ATT / PM / FM / PF / CT, ngoài phạm vi (chi trả, quyết toán năm, tạm ứng, thang bảng lương) | S0 |
| `SRS.ERP.PAY.001-Salary-Components-And-Templates.md` | Danh mục thành phần lương (biến: nguồn, tính chất, cờ thuế, định mức, công thức, hiển thị phiếu lương); mẫu bảng lương theo chế độ tính công; kỳ, làm tròn, đơn giá giờ OT văn phòng; hiệu lực theo kỳ | S1 |
| `SRS.ERP.PAY.002-Payroll-Period.md` | Lập bảng lương từ dòng chốt kỳ + dòng công ca; công thức lương gộp văn phòng và nghiệm thu; phụ cấp; tiền OT; khoản cộng / trừ thủ công; cột tạm ứng; dòng điều chỉnh kỳ trước; vòng đời 6 trạng thái; truy vết ô; cảnh báo chặn | S1–S3 |
| `SRS.ERP.PAY.003-Payslip-And-Export.md` | Phiếu lương, xác nhận / thắc mắc cấp dòng có hạn, tổ trưởng xác nhận thay; xuất Excel bảng lương tổng / chi tiết theo mẫu đối chiếu MISA | S6 |
| `BRD.ERP.SI-Social-Insurance.md` + `SRS.ERP.SI.001-Social-Insurance.md` | Tham số có hiệu lực (tỷ lệ hai phía, mức tham chiếu, trần, lương tối thiểu vùng); lương đóng BH; điều kiện tham gia và quy tắc tháng đầu / nghỉ không lương ≥ 14 ngày; phần NLĐ / NSDLĐ; bảng kê tháng | S4 |
| `BRD.ERP.PIT-Personal-Income-Tax.md` + `SRS.ERP.PIT.001-Personal-Income-Tax.md` | Biểu luỹ tiến, giảm trừ có hiệu lực, người phụ thuộc, khoản miễn (định mức phụ cấp, phần OT chênh hệ số); khấu trừ 10 % và ngưỡng theo luật; bảng kê thuế tháng 16 cột; phương pháp theo người là Open Question | S5 |

## 6. Đối chiếu tham số pháp lý

Nguồn: [Tham số pháp lý tính lương 09/09/2026](../research/vn-payroll-legal-parameters-2026-09-09.md) — tra cứu nguồn công khai, mức xác minh ghi từng dòng; PO nên để kế toán lương rà lại trước khi đưa vào SRS làm giá trị mặc định.

| Tham số | Hiện hành 09/09/2026 (văn bản) | Demo MISA | Kết luận cho Connext |
|---|---|---|---|
| Hệ số làm thêm | 150 / 200 / 300 %; làm đêm +30 %; làm thêm ban đêm +20 %; đêm 22h–6h; trần 40 giờ/tháng, 200 (300) giờ/năm (BLLĐ 2019 Điều 98, 106, 107) | Hệ số chôn trong công thức mẫu; khung đêm 22:00–08:00 | Giữ OT.001 (1.5 / 2.0 / 3.0); giờ đêm chờ refactor OT; giới hạn giờ đã có ở OT.002 (40 / 300) |
| Giảm trừ gia cảnh | **15.500.000 / 6.200.000** (NQ 110/2025/UBTVQH15, kỳ tính thuế 2026) | 11.000.000 / 4.400.000 (cũ) | PIT.001: tham số có hiệu lực theo kỳ tính thuế, mặc định mức mới |
| Biểu luỹ tiến tháng | 5 bậc 5 / 10 / 20 / 30 / 35 %, mốc 10 / 30 / 60 / 100 triệu (Luật 109/2025/QH15) | Khớp | PIT.001 |
| Khấu trừ 10 % tại nguồn | Từ **5.000.000 đ/lần** (NĐ 253/2026 Điều 50, từ 01/07/2026; trước đó 2.000.000) | 5.000.000 — khớp | Ngưỡng là tham số có hiệu lực; Open Question 2 của bản này đóng lại |
| Cam kết không khấu trừ | Vẫn áp dụng, mẫu 08/CK-TNCN (TT 80/2021); mẫu mới theo TT 87/2026 chưa xác minh | Chọn "Miễn thuế" theo người | PIT.001 lưu cam kết theo năm |
| Không cư trú | 20 % | Có lựa chọn 20 % | Open Question, chưa thấy nhu cầu |
| Ăn giữa ca bằng tiền | Không tính thuế đến **1.200.000 đ/tháng** (NĐ 253/2026 Điều 8) | Định mức nhập tay theo khoản | ST.001 định mức miễn = tham số có hiệu lực |
| Tiền lương làm thêm, làm đêm | **Miễn thuế toàn bộ** phần trong giới hạn giờ hợp pháp; phần vượt giới hạn tính thuế (Luật 109/2025 Điều 4 k.8) | Tách "chịu thuế / không chịu thuế" ngay ở giờ chấm công | PIT.001: phần OT trong giới hạn miễn; cần cột giờ OT vượt giới hạn hoặc PAY.002 tự tính từ trần 40 giờ/tháng |
| Trang phục, điện thoại, công tác phí | Không tính thuế khi chi theo quy chế; mức trần bằng tiền theo NĐ 253 **chưa xác minh** | Định mức theo khoản | ST.001 định mức để trống khi chưa có căn cứ |
| Tỷ lệ BHXH / BHYT / BHTN | NLĐ 8 / 1,5 / 1 %; NSDLĐ 17,5 (14 + 3 + 0,5) / 3 / 1 % (Luật BHXH 2024, Luật BHYT 2024, Luật Việc làm 2025) | Khớp | SI.001 mặc định |
| Kinh phí công đoàn / đoàn phí | KPCĐ 2 % (NĐ 105/2026); đoàn phí **0,5 %** (QĐ 61/QĐ-TLĐ, từ 01/07/2025) | KPCĐ 2 % khớp; CĐP 1 % (cũ) | SI.001: đoàn phí là khoản khấu trừ tuỳ chọn, mặc định 0,5 % |
| Mức tham chiếu / lương cơ sở | **2.530.000** từ 01/07/2026 (NĐ 161/2026) | 2.340.000 (cũ) | SI.001 tham số có hiệu lực |
| Trần đóng BHXH, BHYT | 20 × mức tham chiếu = **50.600.000** | 46.800.000 (cũ) | Tính từ tham số, không nhập tay |
| Trần đóng BHTN | 20 × lương tối thiểu vùng (vùng I 106.200.000) | Nhập tay theo đơn vị | Tính từ vùng của người |
| Lương tối thiểu vùng 2026 | I 5.310.000 · II 4.730.000 · III 4.140.000 · IV 3.700.000 (NĐ 293/2025) | Nhập tay theo đơn vị, trống | SI.001 bảng vùng có hiệu lực; hồ sơ / nông trường gắn vùng |
| Lương làm căn cứ đóng BH | Lương + phụ cấp bù đắp điều kiện lao động + khoản bổ sung xác định được, ổn định; loại trừ khoản theo năng suất (Luật BHXH 2024 Điều 31) | Trường "Lương đóng BH" riêng, ba quy tắc mặc định | Khớp quyết định A2: trường riêng ở hợp đồng + cờ đóng BH trên phụ cấp |
| Đối tượng bắt buộc | HĐLĐ từ đủ 1 tháng; thử việc không đóng; người nước ngoài HĐLĐ ≥ 12 tháng | Điều kiện theo tính chất lao động / thâm niên | SI.001: điều kiện theo loại hợp đồng và ngày bắt đầu; STAFF thử việc không đóng |
| Nghỉ không lương ≥ 14 ngày làm việc / tháng | Không đóng tháng đó (Luật BHXH 2024 Điều 33) | Quy tắc bật / tắt | SI.001: đọc `unpaid_leave_days` + `absent_days` từ dòng chốt kỳ |
| Kỳ hạn, trả chậm, khấu trừ lương, tạm ứng | BLLĐ Điều 97, 101, 102: khấu trừ bồi thường ≤ 30 % lương thực trả; tạm ứng không lãi | — | PAY.002: cảnh báo khi khoản trừ thủ công vượt 30 % lương thực trả |

Ba mức của MISA demo đã lỗi thời (giảm trừ, lương cơ sở / trần, đoàn phí) là bằng chứng cho quyết định "tham số có hiệu lực theo thời gian" của Connext.

**Quyết định PO (09/09/2026):** mọi mức số trong bảng trên là cấu hình có hiệu lực theo thời gian trong SI.001 / PIT.001 / ST.001; giá trị mặc định khi khởi tạo hệ thống lấy đúng cột "Hiện hành" ở đây, kèm số văn bản. SRS không ghi cứng con số trong công thức.

## 7. Rủi ro

| Rủi ro | Khả năng | Tác động | Giảm thiểu |
|---|---|---|---|
| Đợt refactor OT trong chấm công (giờ đêm, OT nghỉ / lễ) chưa xong khi viết PAY.002 | Cao | Trung bình | PAY.002 chỉ đọc ba cột giờ OT thô hiện có; cột giờ đêm là biến có thể thêm vào mẫu sau, không đổi công thức lõi |
| Thuế theo người phụ thuộc refactor PF / CT chưa có lịch | Cao | Cao với S5 | PIT.001 viết tham số và công thức trước; đầu vào theo người ghi rõ nguồn dự kiến và giá trị mặc định theo loại đối tượng |
| Di chuyển ST.001 làm gãy link ở CT, PT, persona | Trung bình | Thấp | `doc-relinker` lập bảng ánh xạ, chạy `link-doc-refs` và build trước khi đóng |
| Khách hàng quen sửa tay ô bảng lương như MISA | Trung bình | Trung bình | Khoản cộng / trừ thủ công có nhập khẩu theo mẫu; màn so sánh với nguồn hiện tại |
| Mức pháp lý đổi trong lúc viết (giảm trừ, biểu thuế, lương tối thiểu) | Cao | Thấp | Mọi mức là tham số có hiệu lực theo ngày, SRS chỉ nêu giá trị mặc định kèm văn bản |
| Chi trả ở FM chưa có tài liệu, trạng thái "Đã chi trả" không có nguồn | Trung bình | Thấp | PAY.002 định nghĩa điểm nhận trạng thái từ FM; đợt này cho phép đánh dấu tay |

## 8. Open Questions

1. Phương pháp khấu trừ thuế theo người (luỹ tiến / 10 % / miễn nhờ cam kết / 20 %): chờ refactor Hồ sơ nhân sự và Hợp đồng lao động cung cấp đầu vào.
2. Mức trần bằng tiền cho trang phục, điện thoại, công tác phí theo NĐ 253/2026 và mẫu cam kết mới theo TT 87/2026: chưa xác minh.
3. Một người vừa lương tháng vừa lương ca trong cùng kỳ: giữ RULE-PM-04 hay cho phép hai mẫu?
4. Khoán tập thể chia sản lượng theo tổ.
5. Ruleset đơn giá theo tập nhân sự (R&D 15/07).
6. Lương NET và "công ty đóng thuế thay": có hỗ trợ không?
7. Điểm nhận trạng thái chi trả từ FM.

## 9. Bước tiếp theo

Giai đoạn 4 — chia lát dọc và lộ trình (`output/plans/payroll-module-2026-09-09.md`), lấy §3–§5 làm đầu vào; S0 gồm mục 1–5 và 9 của §4 cộng ba BRD.
