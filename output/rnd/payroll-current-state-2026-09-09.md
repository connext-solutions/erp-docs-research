# R&D — Hiện trạng tài liệu phục vụ module Tính lương (OT · Lịch làm việc · Chấm công · Phụ cấp · Thuế TNCN · BHXH)

## 1. Thông tin nghiên cứu

| | |
|---|---|
| **Ngày nghiên cứu** | 09/09/2026 |
| **Người nghiên cứu** | BA/PO — hieudt |
| **Bài toán** | Trước khi viết module Tính lương cho hai nhóm nhân sự (văn phòng tính từ bảng công; nông trường / dự án tính từ nghiệm thu), rà lại bộ tài liệu hiện có xem đã có gì dùng được làm đầu vào lương, còn thiếu gì và chỗ nào đang mâu thuẫn. |
| **Phạm vi** | Tài liệu nghiệp vụ trong `erp-docs` (branch `feat/salary`, đầu `96be2cd`): HRM (ATT, WS, OT, ST, HLD, LV, CT, PF, PT, CTR), PM (JOB, TMB, PRJ, PST) và persona. Không đọc mã nguồn. |
| **Kế thừa** | [R&D — Thiết kế lại hệ thống Chấm công (14/07/2026)](./attendance-timekeeping-redesign-2026-07-14.md) · [R&D — Mô hình kết hợp HRM × PM: từ giao việc đến Bảng công + Bảng lương cơ bản (15/07/2026)](./hrm-pm-integration-payroll-2026-07-15.md). |
| **Bước tiếp theo** | Giai đoạn 2: nghiên cứu quy trình tính lương AMIS Tiền lương và pháp lý hiện hành → Giai đoạn 3: phân tích khoảng trống. |

## 2. Tóm tắt

- Bộ tài liệu HRM đã có **một hợp đồng dữ liệu rõ ràng cho lương văn phòng**: khi kế toán khoá `kỳ công`, hệ thống sinh mỗi người một dòng `timesheet_period_rows` với đủ cột công chuẩn, công đi làm, công phép theo loại, công lễ, nghỉ không lương, vắng, ba cột giờ tăng ca thô và khối lượng đã nghiệm thu. Dòng này **chỉ chứa khối lượng, không chứa tiền và hệ số**.
- Bên PM, **nghiệm thu ca đã ra được khối lượng và đơn giá đóng băng** cho nhân sự Công nhật / Tự do; nhưng đang tự tính luôn "thành tiền" của ca, trái với ranh giới "không tiền" phía ATT. Thực thể "dòng công của ca" mà PM đóng băng đơn giá vào **chưa được khai ở bất kỳ cấu trúc dữ liệu nào**.
- **Chưa có tài liệu nào cho lương, thuế TNCN, BHXH, phiếu lương, khoản cộng trừ, tạm ứng.** Persona Kế toán lương tự ghi nhận điều này. Dữ liệu thuế / BHXH trong hồ sơ chỉ là chuỗi ký tự tự do.
- Bốn nhóm mâu thuẫn hoặc thiếu cần xử lý trước khi viết lương: ranh giới tiền PM ↔ HRM; ai áp hệ số tăng ca; phụ cấp chưa phân loại chịu thuế / tính vào lương đóng BHXH; hồ sơ và hợp đồng chưa có dữ liệu thuế / BHXH có cấu trúc.
- PO đã chốt cách giải các mâu thuẫn này trong phiên 09/09/2026 (§7). Toàn bộ tài liệu HRM và PM đang ở trạng thái Draft.

## 3. Danh mục tài liệu liên quan

Đường dẫn tính từ gốc `erp-docs/modules/`. Tất cả đều ở trạng thái **Draft**.

| Khu vực | File | Version |
|---|---|---|
| ATT — Chấm công | `HRM/attendance/attendance-record/BRD.ERP.ATT-Attendance-Record.md` | 1.0 |
| | `HRM/attendance/attendance-record/SRS.ERP.ATT.001-Timesheet-Management.md` | 1.0 |
| | `HRM/attendance/attendance-record/SRS.ERP.ATT.002-Import-Export-Templates.md` | 1.0 |
| | `HRM/attendance/attendance-record/SRS.ERP.ATT.003-Personal-Attendance.md` | 1.0 |
| WS — Lịch làm việc | `HRM/work-schedule/schedule-management/BRD.ERP.WS-Work-Schedule.md` | 1.1 |
| | `HRM/work-schedule/schedule-management/SRS.ERP.WS.001-Work-Schedule-Template-Management.md` | 3.1 |
| | `HRM/work-schedule/schedule-management/SRS.ERP.WS.002-Work-Schedule-Assignment.md` | 4.0 |
| HLD — Ngày nghỉ lễ | `HRM/work-schedule/holiday/BRD.ERP.HLD-Holiday.md` | 1.1 |
| | `HRM/work-schedule/holiday/SRS.ERP.HLD.001-Holiday-Management.md` | 4.1 |
| OT — Tăng ca | `HRM/attendance/overtime/BRD.ERP.OT-Overtime.md` | 1.0 |
| | `HRM/attendance/overtime/ot-policy/SRS.ERP.OT.001` … `OT.005` (chính sách tăng ca) | 1.0 |
| | `HRM/attendance/overtime/ot-management/SRS.ERP.OT.006` … `OT.008` (bản ghi tăng ca) | 1.0 |
| LV — Nghỉ phép | `HRM/attendance/leave-management/BRD.ERP.LV-Leave-Management.md` | 1.0 |
| | `HRM/attendance/leave-management/leave-type/SRS.ERP.LV.001` … `LV.006`, `LV.009` | 1.0–1.3 |
| | `HRM/attendance/leave-management/leave-balance/SRS.ERP.LV.007`, `LV.008` | 1.0 |
| ST — Phụ cấp | `HRM/profile/allowance/SRS.ERP.ST.001-Allowance-Management.md` (không có BRD) | 1.1 |
| PT — Vị trí | `HRM/position/SRS.ERP.PT.001` … `PT.005` (không có BRD) | 1.0–1.1 |
| PF — Hồ sơ | `HRM/profile/user-profile/SRS.ERP.PF.001` … `PF.006` (không có BRD) | 1.0–2.1 |
| CT — Hợp đồng | `HRM/contract/contract-type/SRS.ERP.CT.001` … `CT.004`; `HRM/contract/labor-contract/SRS.ERP.CT.005` … `CT.008` (không có BRD) | 1.0 |
| CTR — Nhà thầu | `HRM/contractor/SRS.ERP.CTR.001-Contractor-Management.md` | 1.0 |
| PM — Dự án | `PM/BRD.ERP.PM-Project-Management.md` | 2.1 |
| | `PM/project/SRS.ERP.PRJ.001-Project-Foundation.md` | 2.3 |
| | `PM/project-staffing/SRS.ERP.PST.001-Project-Staffing.md`, `PST.002-Resource-Lending.md` | 1.3 / 1.2 |
| | `PM/timetable/job-catalog/SRS.ERP.JOB.001-Job-Catalog-And-Rates.md` | 1.1 |
| | `PM/timetable/work-assignment/SRS.ERP.TMB.001` … `TMB.004` | 1.3–2.1 |
| | `PM/timetable/work-assignment/LOGIC.ERP.TMB.001-Rate-Resolution.md` | 2.0 |
| Persona | `personas/PERSONA.ERP-Accountant.md` (Kế toán lương), `PERSONA.ERP-Staff.md`, `PERSONA.ERP-HR-Manager.md`, `PERSONA.ERP-Team-Leader.md`, `PERSONA.ERP-Outsource-Worker.md`, `PERSONA.ERP-Contractor-Coordinator.md`, `PERSONA.ERP-Finance-Manager.md` | Draft |

**Chưa tồn tại:** mọi tài liệu về lương (không có file nào chứa `payroll` / `salary`), thuế TNCN, BHXH; bên PM chưa có WI (đầu việc), PRG (tiến độ), ACC (biên bản nghiệm thu) — đang viết lại, các tham chiếu để dạng chữ.

## 4. Đầu vào lương đã có, theo khu vực

### 4.1 ATT — nguồn chốt công (quan trọng nhất)

Khi kế toán khoá kỳ, hệ thống sinh `timesheet_period_rows`, mỗi nhân sự một dòng ([ATT.001 §1.4.5], [FR-ATT.001-51], mục Data Dictionary):

| Cột | Ý nghĩa |
|---|---|
| `standard_workdays` | Công chuẩn kỳ = tổng công định mức theo lịch thực tế của chính người đó; không cố định, không áp trần ([RULE-ATT-10]) |
| `worked_days` | Công đi làm, **đã gồm ngày làm bù** |
| `paid_leave_days` | Một khoá cho mỗi loại phép, theo đơn đã duyệt; danh sách loại phép do nhánh Nghỉ phép sở hữu |
| `holiday_days` | Công lễ hưởng lương |
| `unpaid_leave_days`, `absent_days` | Nghỉ không lương và vắng không phép |
| `ot_hours_regular` / `ot_hours_dayoff` / `ot_hours_holiday` | Giờ tăng ca **thô**, chưa nhân hệ số |
| `accepted_hours` / `accepted_output` | Giờ và sản lượng đã nghiệm thu của nhân sự Công nhật / Tự do; ca chưa nghiệm thu lúc khoá không nằm ở đây |

Quy tắc ranh giới đi kèm:

- [RULE-ATT-09] / [RULE-ATT.001-21]: dữ liệu chuyển sang tính lương **chỉ chứa khối lượng — không tiền, không hệ số tăng ca, không công thức lương**.
- [RULE-ATT-11]: một ngày được coi là đã chốt khi kỳ chứa ngày đó đã khoá; **không có mốc chốt lương nào khác**. Giai đoạn này chỉ chạy kỳ tháng; kỳ nửa tháng nằm ngoài phạm vi.
- `period_supplements` ([ATT.001 §1.4.6], [FR-ATT.001-53] trở đi): sai lệch chạm kỳ đã khoá đi qua "phần bổ sung từ kỳ trước", mang chênh lệch theo đúng từng cột trên, trạng thái `PENDING` → `TRANSFERRED`, kèm ngày gốc.
- [FR-ATT.001-52] / [RULE-ATT.001-27]: lao động nhà thầu **không có dòng**; đối chiếu nhà thầu theo kỳ để giai đoạn sau.
- [FR-ATT.001-07]: đi muộn / về sớm chỉ tô đỏ số công để cảnh báo; **không trừ công, không trừ tiền**; số phút muộn không có trong dòng chốt kỳ.
- Ứng công (chốt sớm để tạm ứng) đã ghi ngoài phạm vi.

### 4.2 WS — công định mức

- [FR-WS.001-20]: công định mức ngày = tổng trọng số công của các ca hiệu lực trong ngày, tổng ≤ 1 ([RULE-WS.001-12]); ngày không có ca thì công định mức = 0.
- Chỉ chế độ tính công **Hành chính** sinh công từ ca; Công nhật và Tự do lấy công từ nghiệm thu bên PM.
- Ca qua đêm tính trọn về ngày bắt đầu. Sáu ngưỡng phút trong mẫu lịch quyết định đi muộn / về sớm.
- [RULE-WS.002-13]: đổi lịch nền không bị kỳ đã khoá chặn; chênh lệch công đi qua `period_supplements`.

### 4.3 OT — hệ số tăng ca

- [FR-OT.001-04]: hệ số mặc định theo Bộ luật Lao động 2019 Điều 98: ngày thường 1.5, ngày nghỉ 2.0, ngày lễ 3.0.
- [RULE-OT.002-03]: chính sách tuỳ chỉnh nhận hệ số trong khoảng [1, 5], **"chỉ số nguyên"** — mâu thuẫn với mặc định 1.5 (OT.002 §Câu hỏi mở số 3).
- [RULE-OT.006-02]: `converted_hours` = Σ giờ × hệ số tại thời điểm duyệt, hiển thị ngay trong nhánh OT; [RULE-OT-07] đóng băng hệ số lúc duyệt.
- [RULE-OT-02]: giờ tăng ca không tham gia công thức ngày công. [RULE-OT-13]: nhánh OT **không quy đổi giờ thành tiền**.
- Giới hạn: tối thiểu 0.5 giờ/ngày, tối đa 4 giờ/ngày, 40 giờ/tháng, 300 giờ/năm.
- **Không có khái niệm làm đêm** (khung 22:00–06:00) ở bất kỳ tài liệu nào.
- BRD OT §Câu hỏi mở còn treo: bên nào áp hệ số ra tiền; OT có áp cho Công nhật / Tự do không; mô hình hệ số theo loại ngày (HRM) chưa đối chiếu với mô hình đơn giá theo khung giờ (PM JOB.001).

### 4.4 ST — phụ cấp

- Cấu trúc `allowances`: `name`, `key`, `amount` (1 – 999.999.999), `unit` = `DAY` | `MONTH` | `YEAR` (mặc định `MONTH`), trạng thái.
- Gán hai tầng: theo chức vụ (`department_role_allowances`) và theo nhân sự (`user_allowances`), đều có `custom_amount` để ghi đè.
- [RULE-ST.001-08]: đổi định mức tự áp cho nơi dùng định mức mặc định, không đụng nơi đã ghi đè.
- **Thiếu:** cờ chịu thuế, ngưỡng miễn thuế, cờ tính vào lương đóng BHXH, và quy tắc `DAY` nhân với công nào (`worked_days` hay gồm cả phép / lễ).

### 4.5 HLD — ngày nghỉ lễ

- Nghỉ lễ luôn hưởng lương; nghỉ sự kiện tuỳ chọn "được hưởng lương" (mặc định bật).
- [RULE-HLD.001-01]: ngày hưởng lương → nhân sự trong phạm vi hưởng công không cần chấm; ai đi làm có đơn OT duyệt được ghi nhận tăng ca lễ.
- Ngày làm bù / ngày được bù khai theo cặp; ngày lễ rơi vào ngày không có ca thì không phát sinh công.
- [RULE-HLD.001-11]: sửa / xoá ngày lễ chạm kỳ đã khoá → đi qua `period_supplements`. [RULE-HLD.001-18]: đơn phép đã duyệt trùng ngày lễ giữ nguyên, HR hoàn phép thủ công.

### 4.6 LV — nghỉ phép

- [RULE-LV.001-01]: loại phép có trường `is_paid` (bắt buộc chọn) — tài liệu ghi rõ "dùng cho module tính lương (C&B)"; LV.001 tuyên bố logic tính lương chi tiết ngoài phạm vi.
- `is_paid` là boolean phẳng: không phân biệt hưởng 100 % lương công ty với ốm đau / thai sản do BHXH chi trả.
- Danh sách loại phép quyết định số cột `paid_leave_days` vẫn là câu hỏi mở ở ATT.001.

### 4.7 CT / PF / PT — lương thoả thuận và dữ liệu pháp lý

- CT.005: hợp đồng lưu `salaries` = { `agreedSalary`, `baseSalary` } và danh sách phụ cấp chốt tại thời điểm ký; [RULE-CT.005-08] thiếu lương thoả thuận hoặc lương cơ bản thì chặn ký; [RULE-CT.005-03] tạo hợp đồng xong tự cập nhật ngược vào hồ sơ.
- PF.001: bảng `user_salary` (`agreed_salary`, `basic_salary`, phụ cấp); các trường `tax_code`, `tax_policy`, `social_insurance_number`, `social_insurance_place`, `social_insurance_policy` **đều là chuỗi tự do**, không có người phụ thuộc, vùng lương tối thiểu, lương đóng BHXH.
- PT.002 [FR-PT.002-02]: chức vụ gán phụ cấp, chỉ là định mức; phép tính thuộc module Lương.

### 4.8 PM — đơn giá và nghiệm thu (nguồn lương nông trường / dự án)

- JOB.001 ([FR-JOB.001-01], [FR-JOB.001-04]): đơn giá gắn vào **loại công việc cấp công ty**, hai hình thức: `HOURLY` (đơn giá giờ + khung giờ OT ngày thường + nhóm lễ, cấu hình theo từng mẫu lịch) và `QUANTITY` (đơn giá cho một đơn vị sản lượng, không OT, không phụ cấp lễ). Không có đơn giá theo ngày công. Đơn giá cá nhân thoả thuận riêng nằm ngoài phạm vi. Phiên bản đơn giá hiệu lực từ ngày chọn trước, không hồi tố.
- PST.001: loại đối tượng `STAFF` / `SEASONAL` / `OUTSOURCE`. [RULE-PM-04]: người chế độ Hành chính không vào bảng phân công; chỉ Công nhật / Tự do.
- TMB.002: `shift_assignment` = người × khung giờ × ngày, mang `frozen_rate_basis`, `frozen_rate_amount`, `planned_cost`.
- TMB.004 nghiệm thu ngày, đơn vị là **ca**, do tổ trưởng thực hiện, không duyệt hai cấp: việc `HOURLY` → giờ xác nhận; việc `QUANTITY` → sản lượng + đơn vị. [FR-TMB.004-04]: hệ thống **tính thành tiền của ca** theo đơn giá đóng băng. [RULE-TMB.004-13]: tính lương chỉ đọc nghiệm thu thuộc kỳ công đã chốt; "PM không có bảng tổng hợp trung gian". [RULE-TMB.004-14]: giờ tổ trưởng xác nhận là cơ sở duy nhất tính công theo giờ. [RULE-TMB.004-15]: `OUTSOURCE` → cờ đối soát nhà thầu. [RULE-TMB.004-16]: nghiệm thu ngày không nuôi tiến độ.
- LOGIC.TMB.001: [RULE-TMB.L001-03] công = giờ × `applied_rate` hoặc `accepted_quantity` × `base_rate`; [RULE-TMB.L001-05] đơn giá tra ra ghi cứng vào **"dòng công của ca"**; [RULE-TMB.L001-06] không hồi tố.
- [BR-PM-07]: kết quả nghiệm thu gồm giờ, khối lượng **và thành tiền** — là đầu vào tính lương cho Công nhật / Tự do. [RULE-PM-08]: công nhân nhà thầu tách bạch để đối soát, không vào bảng lương. BRD PM tuyên bố bảng công và bảng lương **thuộc module Nhân sự**.

### 4.9 Persona

- `PERSONA.ERP-Accountant.md` (Kế toán lương): chốt lương mùng 3–5 (kéo công đã chốt → kiểm công thức → chạy → xuất Excel → đối chiếu MISA → ký → chuyển ngân hàng); cấu hình thuế + BHXH + lương tối thiểu vùng 1–2 lượt/năm; kê khai BHXH và thuế tháng mùng 5–10; quyết toán TNCN tháng 3–4; lương khoán theo sản lượng tốn 1–2 ngày/tháng; sợ nhất sai thuế luỹ tiến / người phụ thuộc và sót BHXH khi mức thay đổi giữa năm. Tự ghi "module Lương + Thuế + BHXH chưa có SRS".
- `PERSONA.ERP-Staff.md`: muốn xem bảng lương tháng với chi tiết phụ cấp / thuế / BHXH — chưa có spec.
- `PERSONA.ERP-Team-Leader.md`: "cuối ca phải chốt công cho 35 người trước khi trời tối" — người duy nhất bấm nghiệm thu.
- `PERSONA.ERP-Outsource-Worker.md`: "làm xong nhận tiền cuối tuần, không cần app" — hiện không có luồng nào sinh ra số tiền đó.

## 5. Khoảng trống

### 5.1 Chưa có tài liệu

1. Toàn bộ module Lương: kỳ lương, bảng lương, trạng thái duyệt, cộng dồn theo người, truy vết từng dòng.
2. Thuế TNCN: biểu luỹ tiến, giảm trừ gia cảnh, người phụ thuộc, khoản miễn, khấu trừ 10 %, bảng kê tháng, quyết toán năm.
3. BHXH / BHYT / BHTN: tỷ lệ đóng hai phía, lương đóng, trần, điều kiện tham gia, bảng kê.
4. Phiếu lương và xuất Excel bảng lương.
5. Khoản cộng / trừ thủ công theo kỳ (thưởng, phạt, truy thu, hoàn trả) — mọi kết quả tìm "thưởng" / "khấu trừ" trong repo đều nói về **ngày phép**, không phải tiền.
6. Tạm ứng — đã tuyên bố ngoài phạm vi ở ATT.001.
7. Đường tiền cho lao động thuê ngoài: cờ đối soát đã đặt, bảng đối soát chưa có nơi ở.
8. Khoán tập thể chia sản lượng theo tổ: mô hình hiện tại buộc sản lượng gắn vào một ca của một người.

### 5.2 Có tài liệu nhưng thiếu trường hoặc mâu thuẫn

| # | Vấn đề | Nơi |
|---|---|---|
| 9 | **Ranh giới tiền PM ↔ HRM đối nhau:** BR-PM-07 và FR-TMB.004-04 tính thành tiền ca; RULE-ATT-09 nói dữ liệu sang lương không có tiền. Chưa tài liệu nào nói tiền đi đường nào. | BRD PM, TMB.004, BRD ATT |
| 10 | **"Dòng công của ca" là thực thể mồ côi:** LOGIC.TMB.001 đóng băng `applied_rate`, `resolved_amount` vào đó, nhưng không cấu trúc dữ liệu nào ở TMB.002 / TMB.004 / JOB.001 / ATT.001 khai bảng này; `shift_acceptance` không có cột đơn giá hay tiền. Số tiền thực tế sau nghiệm thu **không có chỗ lưu**. | LOGIC.TMB.001, TMB.004 |
| 11 | **Ai áp hệ số OT:** RULE-ATT-09 (không hệ số) ↔ RULE-OT.006-02 (đã nhân hệ số trong nhánh OT) ↔ `LOGIC.ATT.001 §4.4` cũ (module lương áp). | BRD OT §Câu hỏi mở |
| 12 | Hệ số OT "chỉ số nguyên" nhưng mặc định 1.5. | RULE-OT.002-03, FR-OT.001-04 |
| 13 | Không có làm đêm và OT ban đêm (BLLĐ 2019 Điều 98: phụ trội ≥ 30 %, OT đêm cộng thêm 20 %). | Toàn HRM |
| 14 | OT có áp cho Công nhật / Tự do không; hai mô hình bồi thường ngoài giờ (hệ số HRM vs khung giờ PM) chưa hoà giải. | BRD OT |
| 15 | Phụ cấp thiếu cờ chịu thuế, ngưỡng miễn, cờ tính vào lương đóng BHXH, cơ sở quy đổi `DAY`. | ST.001 §5 |
| 16 | `is_paid` boolean phẳng; không mô hình hoá tỷ lệ hưởng / BHXH chi trả. | LV.001 |
| 17 | Hồ sơ và hợp đồng: thuế / BHXH là chuỗi tự do; không có người phụ thuộc, vùng, lương đóng BHXH, phương pháp tính thuế. | PF.001, CT.005 |
| 18 | Không có cộng dồn theo người × kỳ cho nghiệm thu; RULE-TMB.004-13 đẩy việc gộp sang module lương chưa tồn tại. | TMB.004 |
| 19 | Kỳ lương bị cột chặt vào kỳ công tháng (RULE-ATT-11); trả lương khác chu kỳ không đỡ được. | ATT.001 |
| 20 | Đi muộn / về sớm không có hệ quả tiền và số phút không nằm trong dòng chốt kỳ. | FR-ATT.001-07 |

### 5.3 Vệ sinh tài liệu

21. `LOGIC.ERP.ATT.001-Attendance-Calculation.md` và `LOGIC.ERP.ATT.002-Leave-Absence-Mapping.md` đã bị xoá ở commit `9621594`, chưa có bản thay thế; BRD OT vẫn dẫn `LOGIC.ATT.001 §4.4` như "tài liệu cũ".
22. Mã khu vực cho lương chưa đăng ký trong bảng mã của `core/doc-naming.md`.
23. Không có BRD cho PF, PT, ST, CT — thiếu tầng nghiệp vụ để neo quyết định về cấu trúc lương và phụ cấp.
24. Toàn bộ HRM và PM ở trạng thái Draft; mọi đầu vào lương đều là giả định chưa duyệt.

## 6. Đối chiếu với R&D 14–15/07/2026

| Nội dung R&D cũ | Hiện trạng docs 09/09 |
|---|---|
| Bảng công một nguồn, chốt hai bước, tách cột sẵn cho lương | **Đã vào docs** (ATT.001 §1.4.5, `timesheet_period_rows`, `period_supplements`) |
| Nghiệm thu cá nhân hằng ngày trong timetable, đơn giá đóng băng tại ca | **Đã vào docs** (TMB.004, LOGIC.TMB.001) |
| Mô hình lai đơn giá: khung chuẩn công ty ở PM, override theo dự án, ruleset theo tập nhân sự ở HRM | Khung chuẩn công ty **đã có** (JOB.001); override theo dự án và ruleset theo tập nhân sự **chưa có**, JOB.001 ghi ngoài phạm vi |
| Công thức lương gộp 4 nhóm; vòng đời Bảng công đã khoá → Bảng lương nháp → Kế toán duyệt | **Chưa có tài liệu** |
| Thuế / BHXH / phụ cấp / lễ / phép / OT lùi giai đoạn sau | Lễ, phép, OT **đã refactor xong**; thuế / BHXH / phụ cấp-cho-lương **chưa có**; PO nay mở phạm vi đầy đủ |
| Câu hỏi mở: lương tháng lấy từ Hợp đồng? công chuẩn kỳ theo lịch thực tế? | Công chuẩn theo lịch thực tế **đã chốt** (RULE-ATT-10); lương tháng đã có ở CT.005 `agreedSalary` / `baseSalary` nhưng chưa tài liệu nào nói lương dùng trường nào |

## 7. Quyết định PO đã chốt (phiên 09/09/2026) và mâu thuẫn được giải

| # | Quyết định | Giải quyết khoảng trống |
|---|---|---|
| 1 | Phạm vi đầy đủ: lương gộp + phụ cấp + OT + BHXH + thuế TNCN → thực nhận; thêm khoản cộng / trừ thủ công, phiếu lương, xuất Excel bảng lương và bảng kê BHXH / thuế đối chiếu MISA. | 1–5 |
| 2 | Tạm ứng làm sau ở phần đơn từ; bảng lương đợt này vẫn có **cột tạm ứng** trừ vào tổng. | 6 |
| 3 | PM chỉ đẩy **khối lượng + đơn giá đóng băng** theo từng ca; **module lương giữ phép nhân**. Giữ RULE-ATT-09. FR-TMB.004-04, BR-PM-07 và RULE-TMB.L001-03/05 bỏ phần "thành tiền". Khai thực thể "dòng công ca" không có cột tiền. | 9, 10, 18 |
| 4 | **Module lương nhân hệ số OT** từ chính sách hiệu lực tại kỳ; ATT xuất giờ thô; `converted_hours` ở OT.006 chỉ để tham khảo; hệ số cho phép thập phân; chính sách OT của HRM không áp cho Công nhật / Tự do vì JOB.001 đã có khung giờ OT. Làm đêm giữ câu hỏi mở. | 11, 12, 14 |
| 5 | 1 kỳ lương = 1 kỳ công tháng đã khoá; bảng lương đã duyệt bất biến; phần bổ sung kỳ trước thành dòng điều chỉnh kỳ kế tiếp mang ngày gốc. | 19 |
| 6 | Cấu trúc `modules/HRM/payroll/` với ba submodule và ba mã **PAY / SI / PIT**, mỗi submodule một BRD, theo mẫu Lịch làm việc (WS + HLD). | 22 |
| 7 | **Không tạo file LOGIC**; công thức viết ngay trong SRS sở hữu. | — |
| 8 | Nghiên cứu MISA bằng tài liệu công khai; lưu ở repo nghiên cứu. | — |

Còn chờ chốt ở bước khảo sát BRD: có người vừa lương tháng vừa lương ca trong cùng kỳ không; phụ cấp `DAY` nhân với công nào; làm đêm và OT ban đêm; cách tính thuế cho Công nhật / Tự do; lương đóng BHXH lấy `baseSalary` hay `agreedSalary`; khoán tập thể chia theo tổ; ruleset đơn giá theo tập nhân sự.

## 8. Tiền đề phải sửa ở tài liệu hiện có

| File | Thay đổi | Version |
|---|---|---|
| `.claude/rules/core/doc-naming.md` | Đăng ký `PAY`, `SI`, `PIT` (module cha HRM) | — |
| `PM/timetable/work-assignment/SRS.ERP.TMB.004-Daily-Acceptance.md`, `LOGIC.ERP.TMB.001-Rate-Resolution.md`, `PM/BRD.ERP.PM-Project-Management.md` | Khai "dòng công ca" (người, ngày, loại việc, giờ / sản lượng đã nghiệm thu, `applied_rate`, nguồn đơn giá, cờ đối soát, kỳ công), không cột tiền; bỏ "thành tiền" khỏi FR-TMB.004-04, BR-PM-07, RULE-TMB.L001-03/05; nêu module lương là bên nhân | +0.1 mỗi file |
| `HRM/attendance/overtime/BRD.ERP.OT-Overtime.md`, `ot-policy/SRS.ERP.OT.002`, `ot-management/SRS.ERP.OT.006` | Chốt câu hỏi mở theo quyết định 4; hệ số thập phân; `converted_hours` tham khảo; bỏ dẫn tới `LOGIC.ATT.001` đã xoá | +0.1 mỗi file |
| `HRM/profile/allowance/SRS.ERP.ST.001-Allowance-Management.md` | Thêm cờ chịu thuế, ngưỡng miễn thuế, cờ tính vào lương đóng BHXH, cơ sở quy đổi `DAY` | +0.1 |
| `HRM/profile/user-profile/SRS.ERP.PF.001-Profile-Create.md` | Cấu trúc hoá mã số thuế, người phụ thuộc, số sổ BHXH, vùng lương tối thiểu | +0.1 |
| `HRM/contract/labor-contract/SRS.ERP.CT.005-Labor-Contract-Create-Edit.md` | Lương đóng BHXH, cờ tham gia BHXH và ngày bắt đầu, phương pháp tính thuế | +0.1 |
| `HRM/attendance/attendance-record/SRS.ERP.ATT.001-Timesheet-Management.md` | Chỉ thêm tham chiếu chéo tới SRS lương; không thêm cột | Không nâng |
| `HRM/attendance/leave-management/leave-type/SRS.ERP.LV.001-Create-Leave-Type.md` | Giữ `is_paid`; ghi câu hỏi mở về tỷ lệ hưởng | Không nâng |

## 9. Rủi ro

| Rủi ro | Khả năng | Tác động | Giảm thiểu |
|---|---|---|---|
| "Dòng công ca" phải khai ở PM trong lúc WI / PRG / ACC đang viết lại | Cao | Cao | Khai thực thể ngay trong TMB.004 + LOGIC.TMB.001, không chờ bộ ACC |
| Dữ liệu thuế / BHXH nằm ở hồ sơ và hợp đồng do HR sở hữu, kế toán không được sửa | Trung bình | Cao | SRS bảng lương có cảnh báo thiếu dữ liệu trước khi tính |
| Tham số pháp lý đổi giữa năm (lương tối thiểu vùng, lương cơ sở, giảm trừ) | Cao | Trung bình | Mọi tham số có hiệu lực theo thời gian ngay từ bản đầu |
| Nhiều file HRM / PM nâng Version cùng đợt khi còn Draft | Cao | Thấp | Gom theo lát trên một branch, đóng bằng `/close-docs-branch` một lần |
| Bảng lương đã duyệt bị coi là "sửa được" khi có phần bổ sung | Trung bình | Cao | Quyết định 5: đã duyệt là bất biến, điều chỉnh sang kỳ sau |

## 10. Bước tiếp theo

1. PO xác nhận bản hiện trạng này.
2. Giai đoạn 2 — nghiên cứu quy trình tính lương AMIS Tiền lương và pháp lý hiện hành (OT Điều 98, thuế TNCN, BHXH 2024, lương tối thiểu vùng), lưu `output/research/misa-amis-payroll-2026-09-09.md`.
3. Giai đoạn 3 — phân tích khoảng trống MISA × Connext, chốt các điểm còn mở ở §7.
4. Giai đoạn 4 — chia lát dọc và lộ trình; Giai đoạn 5 — viết tiền đề (§8) rồi BRD / SRS PAY, SI, PIT.
