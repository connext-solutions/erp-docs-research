# R&D — Vòng đời Loại phép: Sửa quy tắc cấp phát & Xóa sau khi số dư đã biến động

## 1. Thông tin nghiên cứu

| Trường | Nội dung |
|---|---|
| **Ngày** | 2026-07-03 |
| **Bài toán** | Khi một `loại phép` đã có số dư biến động (nhân sự đã nghỉ, HR chỉnh tay số dư, hoặc phép đã hết hạn), nên cho sửa **quy tắc cấp phát** (grant/chu kỳ/hết hạn/thâm niên/giờ chuẩn) theo luồng nào — hay tốt nhất là **không cho sửa**? Và nên **xóa** loại phép đó ra sao? |
| **Người thụ hưởng** | HR Manager (DongBac), Dev team, PO (chốt hướng LV.005 đang viết lại) |
| **Ràng buộc** | MVP giai đoạn vận hành cơ bản; giữ `audit trail` + truy xuất ngược cho `bảng lương` / `phép tồn`; số liệu phép nhất quán giữa các màn (chống pain "mỗi nơi một số"). |

## Cập nhật quyết định (2026-07-06)

Quyết định cuối khác với đề xuất Phương án C trong báo cáo này. PO chốt **sửa quy tắc cấp phát được ở bất kỳ lúc nào + tính lại tại chỗ** (một biến thể an toàn của Phương án B, không phải C):
- Bỏ hoàn toàn cơ chế "áp dụng từ chu kỳ kế tiếp" (không dùng effective-dated / footprint để khóa sửa).
- Khi sửa trường ảnh hưởng cấp phát, hệ thống tính lại **chỉ phần `cycle_grant` của `Allocated` và `Expired`** cho chu kỳ hiện tại, **giữ nguyên** `carry_over` / `Used` / `Pending` / `Manual`; `Available` suy ra lại (clamp ≥ 0). An toàn vì các thành phần đã tiêu dùng/giữ chỗ/chỉnh tay/chuyển kỳ không bị đụng.
- **Xóa → Vô hiệu hóa** (Phương án 2) được giữ nguyên như báo cáo đề xuất.

Chi tiết mô hình cuối: `DISCREPANCY_ANALYSIS.md` (cụm A) + `SRS.ERP.LV.005` v2.2. Phần dưới giữ nguyên làm hồ sơ phân tích gốc.

## 2. Tóm tắt (Executive Summary)

- Số dư phép trong hệ thống là **sổ cái sự kiện** (`granted + adjusted − consumed − expired − reserved`, clamp ≥ 0), **cắt theo từng chu kỳ** (user × loại phép × `cycle_start`). Quy tắc cấp phát chỉ quyết định cách sinh sự kiện `granted`/`expired`. Nguồn: `leave-balance.utils.ts` `computeRemaining`, `leave-balance-expiry.scheduler.ts`.
- Hệ quả cốt lõi: **không bao giờ tính lại (ghi đè) một chu kỳ đã phát sinh sự kiện ngoài `granted`** (đã dùng / đã giữ chỗ / đã chỉnh tay / đã hết hạn). Ghi đè hồi tố làm số dư "nhảy" âm thầm, phá audit và gây tranh cãi số liệu.
- **Sửa quy tắc cấp phát — đề xuất Phương án C (Cấu hình hiệu lực theo chu kỳ):** chu kỳ chưa ai đụng → cho sửa thoải mái + cấp lại; chu kỳ đã sử dụng → thay đổi **áp dụng từ chu kỳ kế tiếp** (không ghi đè chu kỳ hiện tại); nhu cầu chỉnh ngay cho cá nhân đi qua **[[LV.008] Chỉnh số dư phép](../../modules/HRM/attendance/leave-management/leave-balance/SRS.ERP.LV.008-Edit-Leave-Balance.md)** (sự kiện `adjusted`). Bản MVP có thể tạm dùng **khóa cứng** (chỉ sửa Tên/Mô tả — hành vi code hiện tại) như bước đệm.
- **Xóa loại phép — đề xuất: KHÔNG xóa cứng khi còn dấu vết sổ cái; chuyển sang Vô hiệu hóa (Inactivate).** Chỉ xóa cứng loại phép **chưa từng phát sinh sự kiện nào** (tạo nhầm). Điều này bảo toàn truy xuất ngược cho `bảng lương` / báo cáo `phép tồn`.
- Cả hai câu trả lời quy về **một nguyên thủy duy nhất**: *"loại phép này còn dấu vết sổ cái đang sống không?"* — thay cho cờ `has_requests` một chiều (không bao giờ reset) mà code đang dùng.

## 3. Bối cảnh & Bài toán

### 3.1 Số dư phép biến động từ đâu (4 nguồn)

| Nguồn | Sự kiện sổ cái | Ghi chú |
|---|---|---|
| Cấp phát đầu chu kỳ | `granted` | Sinh từ quy tắc cấp phát (grant/chu kỳ/thâm niên/giờ chuẩn) |
| Nhân sự nộp đơn (chờ duyệt) | `reserved` | Giữ chỗ ngay khi nộp (`approval.service.ts` submit) |
| Đơn được duyệt & ghi nhận nghỉ | `consumed` | Tạo bản ghi chấm công nghỉ khi duyệt |
| HR chỉnh tay số dư (LV.008) | `adjusted` | Tăng/giảm thủ công từng nhân sự |
| Job hết hạn (02:00 hằng ngày) | `expired` | Trừ phần quá hạn cuối chu kỳ |

Công thức: `remaining = max(0, granted + adjusted − consumed − expired − reserved)`. Sổ cái **append-only**, cắt **theo chu kỳ**.

### 3.2 Vì sao "sửa quy tắc cấp phát" khó

Quy tắc cấp phát là **cấu hình cấp chu kỳ**, không phải dữ liệu cấp giao dịch:
- Đổi **`grant_per_cycle`** giữa chu kỳ đã dùng → phải quyết `remaining` = grant mới − đã dùng (có thể âm), tức viết lại lịch sử.
- Đổi **`standard_hours_per_day`** → đổi tỷ lệ quy đổi Giờ↔Ngày của **cả phần đã dùng** → số công lịch sử lệch.
- Đổi **`cycle` / `frequency` / `cycle_start`** → **dời ranh giới chu kỳ**; các sự kiện `consumed`/`adjusted` đang neo vào chu kỳ cũ trở nên mồ côi (thuộc chu kỳ nào?).
- Đổi **thưởng thâm niên / trần số dư** → chỉ cộng/thêm trần, an toàn hơn nhưng vẫn cần quyết áp cho chu kỳ nào.

Hàm `repopulateBalances` hiện tại **xóa rồi cấp lại** số dư chu kỳ hiện tại và **từ chối nếu đã có người dùng** (`hasUsedBalance` → ném lỗi). Nghĩa là code đã ngầm công nhận: *không tính lại chu kỳ đang có phát sinh*. `[Giả định]` chưa xử lý trường hợp chu kỳ đã có `adjusted`/`reserved` mà chưa có `consumed`.

### 3.3 Neo khách hàng (DongBac)

- Nhân sự thời vụ + chính sách phép đổi theo mùa vụ → HR **thường xuyên** cần điều chỉnh cấu hình; khóa cứng vĩnh viễn quá cứng nhắc.
- `bảng lương` và báo cáo `phép tồn` **tham chiếu ngược** về loại phép → xóa cứng phá truy xuất, sai lịch sử lương (rủi ro khi `Sở Lao động`/kiểm toán soát).
- Pain "mỗi phòng một số": số dư nhảy hồi tố sau khi nhân sự đã thấy/đã lên kế hoạch → đúng loại tranh cãi cần tránh.

## 4. Nguồn tham khảo

- Code: `connext-erp-backend/libs/hrm/src/modules/settings/leave-type/leave-type.service.ts` (`update` L255–387, `delete` L392–418), `leave-balance.service.ts` (`hasUsedBalance` L303–349, `repopulateBalances` L271–300), `leave-balance.utils.ts` (`computeRemaining` L12–19), `leave-balance-expiry.scheduler.ts` (`@Cron` 02:00), `approval-action-handler.service.ts` (tạo bản ghi nghỉ khi duyệt), `approval.service.ts` (`recall` L2262 — xóa bản ghi + hoàn số dư).
- Specs: [[LV.001] Tạo loại phép](../../modules/HRM/attendance/leave-management/leave-type/SRS.ERP.LV.001-Create-Leave-Type.md), [[LV.004] Vô hiệu/Kích hoạt](../../modules/HRM/attendance/leave-management/leave-type/SRS.ERP.LV.004-Inactive-Active-Leave-Type.md), [[LV.006] Quy tắc cấp phát](../../modules/HRM/attendance/leave-management/leave-type/SRS.ERP.LV.006-Leave-Allocation-Rules.md), [[LV.007] Xem phép tồn](../../modules/HRM/attendance/leave-management/leave-balance/SRS.ERP.LV.007-View-List-Detail-Leave-Balance.md), [[LV.008] Chỉnh số dư phép](../../modules/HRM/attendance/leave-management/leave-balance/SRS.ERP.LV.008-Edit-Leave-Balance.md).
- `DISCREPANCY_ANALYSIS.md` (cụm A) — ma trận hành vi khóa sửa đã kiểm chứng.
- Chuẩn ngành `[Giả định]`: cấu hình HR/payroll (bậc lương, chính sách phép) theo mô hình **effective-dated** (hiệu lực theo mốc thời gian), không sửa hồi tố kỳ đã chốt.

## 5. Các phương án

### Câu hỏi 1 — Sửa quy tắc cấp phát khi số dư đã biến động

#### Phương án A — Khóa cứng khi đã sử dụng (hành vi code hiện tại)
Khi loại phép đã có phát sinh (MVP: đã có người nghỉ thật trong chu kỳ) → chỉ cho sửa **Tên + Mô tả**; mọi trường khác disable. Muốn đổi cấu hình → tạo loại phép mới, vô hiệu loại cũ.
- **Ưu:** Đơn giản nhất; an toàn tuyệt đối (không ghi đè lịch sử); 0 việc dev; khớp code đã ship.
- **Nhược:** Quá cứng với thực tế DongBac — HR không sửa nổi lỗi cấu hình nhỏ (gõ nhầm 12→120); "tạo mới + vô hiệu cũ" làm phình danh mục loại phép, khó đối chiếu báo cáo.
- **Rủi ro:** HR lách bằng LV.008 chỉnh tay hàng loạt → sai lệch, mất tính hệ thống.
- **Effort:** S. **Phù hợp:** Trung bình (ổn cho MVP, không bền).

#### Phương án B — Cho sửa tự do + tính lại hồi tố (hướng LV.005 cũ)
Cho sửa mọi lúc; tính lại số dư chu kỳ hiện tại cho toàn bộ nhân sự trong cùng giao dịch.
- **Ưu:** Linh hoạt tối đa; thay đổi có hiệu lực tức thì.
- **Nhược:** **Ghi đè sổ cái đang sống** → số dư nhảy âm thầm, `consumed > granted`, quy đổi Giờ↔Ngày lệch cho phần đã dùng; phá audit; đúng loại "số liệu mỗi lúc một khác".
- **Rủi ro:** Cao — tranh chấp số phép với nhân sự; sai `bảng lương`.
- **Effort:** L (popup tác động + snapshot + tính lại). **Phù hợp:** Thấp — nên loại.

#### Phương án C — Cấu hình hiệu lực theo chu kỳ (effective-dated, forward-apply) ⭐
Quy tắc cấp phát **luôn sửa được**, nhưng:
- **Chu kỳ chưa phát sinh sự kiện ngoài `granted`** (chưa ai nghỉ/giữ chỗ/chỉnh tay/hết hạn) → cho sửa + **cấp lại (re-seed) chu kỳ hiện tại** (an toàn, chưa gì phụ thuộc grant cũ). Đây đúng là nhánh "chưa dùng" code đang làm.
- **Chu kỳ đã sử dụng** → thay đổi **áp dụng từ chu kỳ kế tiếp**; chu kỳ hiện tại **đóng băng** phần `granted`. Tên/Mô tả luôn sửa được.
- Nhu cầu **chỉnh ngay cho cá nhân** (cấp bù/thu hồi giữa kỳ) đi qua **LV.008** → sự kiện `adjusted` (có audit, theo từng người), đúng công cụ chuyên trách.
- **Ưu:** Không ghi đè hồi tố; audit sạch (mỗi lần cấp phát truy được về phiên bản cấu hình tại thời điểm cấp); HR luôn đổi được chính sách; sổ cái vẫn append-only; khớp bản chất cắt-theo-chu-kỳ.
- **Nhược:** Thay đổi không có hiệu lực tức thì cho chu kỳ hiện tại (nhu cầu gấp phải dùng LV.008); cần versioning/effective-date cho cấu hình (dev vừa); HR học thêm khái niệm "áp từ chu kỳ sau".
- **Rủi ro:** Trung bình — cần UI nói rõ "thay đổi áp dụng từ chu kỳ tới".
- **Effort:** M–L. **Phù hợp:** Cao.

#### Phương án D — Khóa theo nhóm trường (hybrid tiered)
Chia trường cấp phát theo mức an toàn hồi tố: nhóm **không an toàn** (`standard_hours_per_day`, `cycle`/`frequency`/`cycle_start` — đổi ranh giới/tỷ lệ lịch sử) → khóa khi đã dùng, chỉ áp chu kỳ mới; nhóm **cộng thêm an toàn** (tăng `grant_per_cycle`, thưởng thâm niên, trần) → cho áp forward hoặc top-up qua `adjusted`.
- **Ưu:** Cởi mở ở nơi an toàn, chặt ở nơi nguy hiểm.
- **Nhược:** Ma trận trường phức tạp, khó giải thích cho HR; ranh giới dễ tranh cãi.
- **Effort:** L. **Phù hợp:** Trung bình — chỉ nên khi C chưa đủ.

### Câu hỏi 2 — Xóa loại phép sau khi số dư đã biến động

#### Phương án 1 — Chặn xóa vĩnh viễn khi từng dùng (cờ `has_requests`, hiện tại)
Code chặn xóa khi `has_requests = TRUE` — cờ **một chiều, không bao giờ reset** (kể cả sau khi thu hồi hết đơn).
- **Ưu:** An toàn. **Nhược:** Cứng + **bất nhất với guard sửa** (guard sửa dựa trên `hasUsedBalance` có thể mở lại sau recall; guard xóa thì không) — loại phép tạo nhầm, duyệt 1 đơn rồi thu hồi vẫn kẹt mãi. **Effort:** S.

#### Phương án 2 — Vô hiệu hóa thay vì xóa (Inactivate) ⭐
Còn **bất kỳ dấu vết sổ cái đang sống** (đã cấp cho người thật / đã dùng / đã chỉnh / đã giữ chỗ / đã hết hạn) → **không xóa cứng**, chỉ [[LV.004] Vô hiệu hóa](../../modules/HRM/attendance/leave-management/leave-type/SRS.ERP.LV.004-Inactive-Active-Leave-Type.md): dừng nộp đơn + dừng cấp phát mới, **giữ toàn bộ lịch sử** cho audit/`bảng lương`/`phép tồn`. Xóa cứng **chỉ** cho loại phép **chưa từng phát sinh sự kiện** (tạo nhầm).
- **Ưu:** Bảo toàn truy xuất ngược (bắt buộc cho lương/kiểm toán); khớp "audit trail mặc định"; nhất quán với nguyên thủy "còn dấu vết sổ cái?".
- **Nhược:** Danh mục giữ loại phép cũ ở trạng thái Inactive (chấp nhận được — có bộ lọc).
- **Rủi ro:** Thấp. **Effort:** S–M (chủ yếu là quy tắc, LV.004 đã có). **Phù hợp:** Cao.

#### Phương án 3 — Xóa cứng + tombstone
Xóa cấu hình nhưng giữ "bia mộ" để bản ghi lịch sử còn phân giải được tên loại phép.
- **Ưu:** Danh mục gọn. **Nhược:** Phức tạp hơn soft-delete mà lợi ích tương đương; dễ sót tham chiếu. **Effort:** M. **Phù hợp:** Thấp.

## 6. Bảng so sánh

**Sửa quy tắc cấp phát:**

| Tiêu chí | A — Khóa cứng | B — Sửa hồi tố | C — Hiệu lực chu kỳ ⭐ | D — Khóa theo nhóm |
|---|---|---|---|---|
| Toàn vẹn sổ cái | Cao | **Thấp** | Cao | Cao |
| Linh hoạt cho HR | Thấp | Cao | Cao (forward) | Trung bình |
| Audit / truy xuất | Cao | Thấp | **Cao** | Cao |
| Độ phức tạp giải thích | Thấp | Thấp | Trung bình | **Cao** |
| Effort dev | S | L | M–L | L |
| Phù hợp DongBac | Trung bình | Thấp | **Cao** | Trung bình |

**Xóa loại phép:**

| Tiêu chí | 1 — Chặn vĩnh viễn | 2 — Inactivate ⭐ | 3 — Tombstone |
|---|---|---|---|
| Truy xuất ngược lương | Cao | **Cao** | Trung bình |
| Nhất quán với guard sửa | **Thấp** | Cao | Trung bình |
| Độ phức tạp | Thấp | Thấp | Cao |
| Phù hợp | Trung bình | **Cao** | Thấp |

## 7. Đề xuất & Lý do

**Sửa quy tắc cấp phát → Phương án C** (bản MVP có thể dùng A làm bước đệm). Lý do:
- Bản chất sổ cái + cắt-theo-chu-kỳ **tự nhiên hợp** mô hình hiệu lực-theo-chu-kỳ: không cần ghi đè lịch sử, chỉ đổi cách sinh `granted` từ chu kỳ tới.
- Tách bạch đúng hai loại nhu cầu: **đổi chính sách** = cấu hình forward; **sửa cho một người ngay bây giờ** = `adjusted` qua LV.008. Đây là công cụ đã có, đúng chỗ.
- Không rơi vào bẫy B (số dư nhảy hồi tố) mà vẫn tránh sự cứng nhắc của A.
- Nếu cần ship nhanh: LV.005 phiên bản đang viết dùng **A (khóa cứng, chỉ Tên/Mô tả)** là hợp lệ cho MVP; lộ trình nâng lên C khi có versioning cấu hình.

**Xóa loại phép → Phương án 2 (Inactivate, không xóa cứng khi còn dấu vết).** Lý do:
- `bảng lương`/`phép tồn` tham chiếu ngược → xóa cứng phá truy xuất, sai lịch sử (rủi ro kiểm toán/`Sở Lao động`).
- Thống nhất **một nguyên thủy** cho cả sửa và xóa: *"loại phép còn dấu vết sổ cái đang sống?"* — thay cờ `has_requests` một chiều. Không footprint → cho sửa/xóa tự do; có footprint → cấu hình forward-only + chỉ Inactivate.

**Khi nào KHÔNG hợp:** nếu DongBac chốt chính sách phép cố định cả năm, không đổi giữa kỳ → A + Inactivate là đủ, chưa cần C. C chỉ đáng đầu tư khi HR thực sự đổi cấu hình thường xuyên.

## 8. Next Steps

1. PO chốt: LV.005 MVP theo **A (khóa cứng)** hay đầu tư ngay **C (hiệu lực chu kỳ)**. (Ảnh hưởng trực tiếp bản LV.005 đang viết lại.)
2. Chốt xóa loại phép theo **Inactivate**; cập nhật [[LV.003] Xóa loại phép](../../modules/HRM/attendance/leave-management/leave-type/SRS.ERP.LV.003-Delete-Leave-Type.md) + LV.004 cho nhất quán; thay điều kiện `has_requests` bằng "còn dấu vết sổ cái".
3. Ghi 2 dev task: (a) guard sửa/xóa dùng chung một điều kiện dựa trên sổ cái (bỏ cờ `has_requests` một chiều); (b) đơn Chờ duyệt/Đang duyệt cũng khóa (bảo vệ `reserved`).
4. Nếu chọn C: viết SRS bổ sung versioning cấu hình loại phép (effective `cycle_start` kế tiếp).

## 9. Rủi ro

| Rủi ro | Khả năng | Tác động | Giảm thiểu |
|---|---|---|---|
| Chọn A rồi HR lách bằng LV.008 chỉnh tay hàng loạt | Trung bình | Trung bình | Giới hạn/duyệt LV.008; theo dõi tần suất chỉnh tay để biết khi nào cần lên C |
| C: HR hiểu nhầm "áp dụng ngay" | Trung bình | Trung bình | UI ghi rõ "Thay đổi áp dụng từ chu kỳ tới (từ DD/MM/YYYY)" |
| Inactivate: danh mục phình loại phép cũ | Thấp | Thấp | Bộ lọc trạng thái + gộp báo cáo |
| Bất nhất guard sửa vs xóa còn tồn tại nếu chỉ sửa doc không sửa code | Cao | Trung bình | Dev task hợp nhất điều kiện; QA case recall→mở khóa |

## 10. Open Questions

- Đơn vị hiệu lực của C là **chu kỳ kế tiếp** hay cho phép HR chọn **mốc hiệu lực** tùy ý? (Chu kỳ kế tiếp đơn giản hơn, đề xuất mặc định.)
- "Dấu vết sổ cái đang sống" có tính sự kiện `expired` không? (Đề xuất: có — đã hết hạn vẫn là lịch sử cần giữ.)
- Khi Inactivate một loại phép còn `reserved` (đơn đang chờ): xử lý các đơn chờ ra sao — chặn Inactivate, hay cho Inactivate và để đơn chạy tiếp? (Cần chốt với PO.)
- `standard_hours_per_day` đổi giữa kỳ: kể cả theo C, phần đã `consumed` quy đổi theo giờ chuẩn cũ hay mới? (Đề xuất: cũ — đóng băng theo thời điểm phát sinh.)
