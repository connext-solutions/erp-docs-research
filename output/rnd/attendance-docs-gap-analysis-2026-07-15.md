# Gap Analysis — Bộ docs Attendance + Lịch làm việc hiện tại so với thiết kế mục tiêu

## 1. Thông tin

| | |
|---|---|
| **Ngày** | 15/07/2026 |
| **Người phân tích** | BA/PO — hieudt |
| **Bài toán** | Nếu tiến hoá từ bộ docs ATT/WS hiện tại (16 file) lên thiết kế mục tiêu của 2 đợt R&D thì mỗi doc phải thay đổi gì — làm cơ sở cho đợt sửa docs trên nhánh `refactor/attendance`. |
| **Thiết kế mục tiêu** | [R&D đợt 1 — 4 tầng](./attendance-timekeeping-redesign-2026-07-14.md) + [R&D đợt 2 — HRM×PM](./hrm-pm-integration-payroll-2026-07-15.md) |
| **Kết luận** | **Tiến hoá, không đập bỏ** (PO chốt 15/07): ~7 doc giữ/sửa nhẹ, 6 doc mở rộng, 3 doc viết lại lõi, 4 mảng viết mới hoàn toàn. |

## 2. Những gì bộ hiện tại ĐÃ khớp mục tiêu (giữ nguyên)

- **OT đã tách khỏi công, đúng 3 loại** (ngày thường / cuối tuần / lễ): `overtime_credits` riêng, không cộng vào công; cột 3 loại có sẵn ở ATT.002 / ATT.005 / LOGIC.ATT.001 §4.4.
- **Đi muộn / về sớm chỉ là cảnh báo thống kê**, không trừ công (LOGIC.ATT.001 §4.1.4).
- **Nguyên tắc suy-ra-lúc-đọc** (không phân loại lúc ghi) đã nhất quán toàn bộ.
- **Import máy chấm công**: ATT.006 đã có xem trước bắt buộc + xử lý trùng + bộ nhớ ánh xạ mã NV + chặn kỳ đã khoá (`ERR_LOCKED_PERIOD`); ATT.007 (mẫu đọc file per máy, tự nhận cột ZKTeco/Hikvision) gần như giữ nguyên.
- **ATT.008 Attendance Segments** đã có `source` (MACHINE/MANUAL/IMPORT), GPS per đoạn, xử lý qua đêm — chính là mầm của kho sự kiện mục tiêu.
- **LOGIC.ATT.002** (phép → đánh vắng ca, quỹ phép do Leave trừ) tách bạch đúng — giữ.
- **WS.004** mô hình gán (người–ca–hiệu lực từ ngày, overwrite-forward) đúng phạm vi HRM — giữ; **`cross_midnight`** đã có sẵn ở WS.001.

## 3. Ba chỗ phải viết lại lõi

| Doc | Vì sao |
|---|---|
| `SRS.ERP.ATT.003-Edit-Attendance-Record` | Sửa tay đang **ghi đè thẳng** `check_in/check_out` lên bản ghi ngày (audit log chỉ lưu delta) — vi phạm nguyên tắc "sự kiện thô không bao giờ bị ghi đè". Đổi thành: sửa tay = ghi thêm sự kiện `source=manual`, dòng công tự suy lại. |
| `LOGIC.ERP.ATT.001-Attendance-Calculation` | Mới mô hình hoá **một chế độ hành chính**. Thiếu: khoán (điều kiện nghiệm thu + sản lượng), hiện trường (giờ ca × công việc × đơn giá, lịch từ PM), công chuẩn kỳ theo lịch từng người. Gap khái niệm lớn nhất. |
| `SRS.ERP.WS.003-View-Monthly-Schedule` | Read model 1 nguồn – 1 ca/ô, không phân biệt nguồn → viết lại thành view hợp nhất lịch nền HRM + ca PM (luật "ca PM thắng ngày đó") + layout lịch cá nhân mobile. |

## 4. Nhóm mở rộng trên nền cũ

| Doc | Mở rộng |
|---|---|
| `ATT.008` | Nâng thành **kho sự kiện chuẩn cho mọi kênh** (app GPS / máy / import / sửa tay); bỏ rollup gộp min–max (phá mô hình nhiều ca/ngày); gắn ca–công việc–đơn giá đóng băng–trạng thái nghiệm thu per đoạn. Điểm tựa lớn nhất của refactor. |
| `ATT.004` | `audit_clock_log` (đã có GPS + result enum) trở thành kênh ghi sự kiện chính thức; nhận ca từ timetable PM cho người hiện trường. |
| `ATT.006` | Đổi grain merge từ (mã NV + ngày, ghi đè) → (mã NV + thời điểm, sự kiện); tag `source=máy[thiết bị]`. |
| `WS.001` | Tách theo chế độ (xem §6): giữ blocks + `cross_midnight` + luật giờ; thêm checkbox "bắt buộc checkin/checkout từng ca"; hiệu lực từ–đến (mùa vụ). |
| `WS.005` | Config `target_credit` giữ ở template; **công thức tính dời sang LOGIC.ATT.001** (BRD Work-Credit đã anchor sẵn hướng này). |
| `ATT.001 / 002 / 005` | Thêm trạng thái khoá kỳ, chế độ, sản lượng, công việc × đơn giá; tách export **đối soát nhà thầu** khỏi export lương (hiện chỉ có cột `CTV`). |

## 5. Bốn mảng chưa tồn tại — viết mới

1. **Module PM**: dự án + hạng mục tối thiểu; danh mục loại việc + ma trận đơn giá + ruleset; **timetable hiện trường**; **nghiệm thu ngày**. Không doc nào trong 16 file cũ có địa điểm / công việc / đơn giá.
2. **Bảng công kỳ + chốt 2 bước** (giám sát xác nhận → kế toán khoá, mở lại có kiểm soát) → SRS mới `ATT.009`.
3. **LOGIC tra đơn giá** (ruleset > override dự án > khung chuẩn, ghi cứng) → `LOGIC.ERP.PRJ.001`.
4. **2 persona**: Tổ trưởng (người dùng chính của timetable + nghiệm thu) và Chỉ huy dự án.

## 6. Quyết định cấu trúc WS (PO 15/07, đợt 4)

- Bộ hiện tại = **chế độ 1: lịch cố định lặp tuần** (đã cover hành chính 2 block + T7 sáng, ca đêm 22h–6h qua `cross_midnight`; chỉ lặp tuần, không ngày chẵn lẻ).
- Chế độ còn lại: **khoán (khung giờ trong ngày)** và **hiện trường (roster PM, không lặp)**. **Ca xoay chu kỳ: không support** (scope-out).
- Cấu trúc doc: `WS.000` mô tả chung (umbrella) + 3 SRS chế độ (`WS.001` cố định — giữ số cũ, `WS.006` khoán, `WS.007` hiện trường).
- Chế độ 1 thêm **checkbox bắt buộc checkin/checkout từng ca** (mặc định: checkin ca đầu + checkout ca cuối như hiện tại). Vị trí đặt: **template** (cùng chỗ `shift_checkin_rules`, nhất quán mọi người dùng ca; để ở lúc gán sẽ làm suy công phụ thuộc người-ngày, khó đoán) — ghi rationale trong WS.001.
- Mô hình gán: **mỗi người tại một khoảng thời gian chỉ có 1 lịch nền** (bất kể chế độ); đổi chế độ = gán lịch mới hiệu lực từ ngày (giữ overwrite-forward WS.004); **ca PM đè lịch nền theo từng ngày**.

## 7. Nguồn

- 2 báo cáo đọc toàn văn 16 doc (Explore agents, 15/07/2026) — chi tiết verdict per-doc + field/FR names lưu trong phân tích phiên làm việc.
- [R&D đợt 1](./attendance-timekeeping-redesign-2026-07-14.md) · [R&D đợt 2](./hrm-pm-integration-payroll-2026-07-15.md) · `library/hrm/attendance/Attendance.md` · `library/pm/Project-Management.md`.
