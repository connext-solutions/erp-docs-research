# Khảo sát MISA AMIS Tiền lương — nhóm "Dữ liệu tính lương"

- Ngày khảo sát: 09/09/2026
- Môi trường: demo AMIS Tiền lương, tenant "Công ty Cổ phần Ô tô, xe máy", phiên đã đăng nhập, chỉ đọc.
- Phạm vi: menu "Dữ liệu tính lương" gồm sáu màn: Chấm công · Doanh số · KPI · Sản phẩm · Thu nhập khác · Khấu trừ khác. Ba màn đầu tiên trong bản báo cáo này (Chấm công, Thu nhập khác, Khấu trừ khác) soi ở mức sâu; ba màn Doanh số, KPI, Sản phẩm chỉ lướt.
- Cách đọc: nhãn và tên cột nguyên văn trên giao diện đặt trong dấu nháy kép. Nội dung nào không mở được hoặc không bấm vì lý do an toàn thì ghi "chưa quan sát được".
- Cam kết an toàn: không bấm Lưu / Cất / Khoá / Mở khoá / Xoá / Cập nhật / bước cuối Nhập khẩu. Mọi popup đều đóng bằng Huỷ, X, Escape hoặc "Thoát, không lưu". Demo giữ nguyên hiện trạng.

> 📊 Sơ đồ liên kết dữ liệu tính lương: [diagrams/misa/salary-data-inputs.flowchart.mmd](diagrams/misa/salary-data-inputs.flowchart.mmd)

## 1. Inventory màn hình

| Màn hình | Đường dẫn | Vai trò | Số bảng trên demo |
|---|---|---|---|
| Chấm công | `/payroll/salary-data/timekeeping` | Danh sách "Bảng chấm công tổng hợp" theo kỳ; mỗi bảng là bản chụp số công, giờ làm thêm, đi muộn về sớm của từng nhân viên để bảng lương đọc | 15 |
| Chi tiết bảng chấm công | `/payroll/salary-data/timekeeping/{bảng}/{đơn vị}/1` | Bảng nhân viên × cột số liệu; sửa từng dòng, thêm nhân viên, nhập khẩu | 88 nhân viên (bảng tháng 9/2026) |
| Doanh số | `/payroll/salary-data/sales` | "Bảng tổng hợp doanh số" theo tháng hoặc cả năm: mục tiêu, thực tế, tỷ lệ hoàn thành | 29 |
| KPI | `/payroll/salary-data/kpi` | "Bảng tổng hợp KPI" theo tháng hoặc quý; nguồn "Tự thêm" hoặc "AMIS Đánh giá" | 9 |
| Sản phẩm | `/payroll/salary-data/product` | "Bảng tổng hợp sản lượng sản phẩm" theo khoảng ngày, tổng hợp theo tháng hoặc theo ngày; có nút "Danh mục sản phẩm/công đoạn" | 3 |
| Thu nhập khác | `/payroll/salary-data/other-income` | "Bảng thu nhập khác" theo tháng, mỗi bảng gắn đúng một khoản thu nhập; có nút "Dữ liệu khen thưởng" | 5 |
| Khấu trừ khác | `/payroll/salary-data/other-deduction` | "Bảng khấu trừ khác" theo tháng, mỗi bảng gắn đúng một khoản khấu trừ; có nút "Dữ liệu khấu trừ" | 2 |

Thành phần chung của mọi màn danh sách: ô "Tìm kiếm", bộ lọc "Tất cả đơn vị", nút lọc, nút "Thiết lập" cột, nút "Thêm"; di chuột lên một dòng hiện nút sao chép và xoá bảng. Màn Thu nhập khác và Khấu trừ khác có thêm bộ lọc "Trạng thái: Tất cả".

Thành phần chung của mọi màn chi tiết: tiêu đề bảng + nút sửa thông tin bảng (bút chì), nhãn trạng thái "Chưa khóa" kèm biểu tượng ổ khoá mở (là nút — không bấm), "Chọn nhân viên", "Nhập khẩu", menu "Chức năng khác"; thanh công cụ có tìm kiếm, "Tất cả đơn vị", lọc, xuất, phóng to, "Thiết lập"; dòng "Tổng cộng" ở chân bảng; phân trang 25 dòng/trang. Mỗi dòng nhân viên có nút sửa và xoá khi di chuột.

## 2. Cấu trúc dữ liệu suy ra từ giao diện

### 2.1 Bảng chấm công tổng hợp — danh sách

Cột danh sách: "Tên bảng chấm công tổng hợp" · "Đơn vị áp dụng" · "Vị trí áp dụng" · "Thời gian" · "Hình thức" · "Đối tượng tổng hợp" · "Nguồn tạo" · "Trạng thái".

Quan sát trên demo:

- 15 bảng: 12 bảng tháng 1–12/2026 và 3 bảng 1/2025, 2/2025, 8/2025. Tất cả "Hình thức" = "Theo ngày", "Đối tượng tổng hợp" = "Nhân viên", "Trạng thái" = "Chưa khóa". Không có bảng nào ở trạng thái đã khoá để đối chiếu.
- "Nguồn tạo" có hai giá trị: "AMIS Chấm công" (14 bảng) và "Tự thêm" (1 bảng, tháng 8/2025). Bảng "Tự thêm" có "Vị trí áp dụng" = "Tất cả các vị trí trong đơn vị", các bảng từ AMIS Chấm công ghi "Tất cả vị trí".
- Kỳ chấm công có thể lệch ngày đầu tháng: bảng tên "01/01/2026 - 31/01/2026" có "Thời gian" 31/12/2025 - 30/01/2026; bảng "01/02/2026 - 29/02/2026" có "Thời gian" 31/01/2026 - 28/02/2026. Các bảng còn lại từ mùng 1 đến cuối tháng.
- Không thấy trong Tiền lương một nút "Lấy dữ liệu chấm công" riêng; bảng nguồn "AMIS Chấm công" xuất hiện sẵn trong danh sách. Menu "Chức năng khác" của bảng có mục "Cập nhật" (không bấm) — nhiều khả năng là kéo lại số liệu từ AMIS Chấm công, nhưng chưa quan sát được.

### 2.2 Popup "Thêm bảng chấm công tổng hợp" / "Sửa bảng chấm công tổng hợp"

Hai popup cùng bộ trường:

| Trường | Kiểu | Giá trị quan sát |
|---|---|---|
| "Tách công theo địa điểm làm việc" | công tắc bật/tắt ở tiêu đề | mặc định tắt |
| "Thời gian" (bắt buộc) | hai ô ngày từ – đến | mặc định tháng hiện tại 01/09/2026 – 30/09/2026 |
| "Đơn vị áp dụng" (bắt buộc) | chọn nhiều đơn vị | popup sửa hiện "Công ty Cổ phần Ô tô" |
| "Vị trí áp dụng" | radio "Theo vị trí công việc" / "Theo nhóm vị trí" + ô chọn "Tất cả các vị trí trong đơn vị" | — |
| "Tên bảng chấm công tổng hợp" (bắt buộc) | tự sinh: "Bảng chấm công tổng hợp {từ} - {đến} - {đơn vị}" | sửa được |
| "Hình thức chấm công" (bắt buộc) | chọn một: "Theo ca" / "Theo ngày" / "Theo giờ" | popup thêm mặc định "Theo ca"; bảng đang có = "Theo ngày" |
| radio dưới hình thức | "Công chuẩn theo tháng" / "Công chuẩn cố định" | mặc định "Công chuẩn theo tháng" |
| "Đối tượng tổng hợp" | radio "Nhân viên" / "Đơn vị" | mặc định "Nhân viên" |

Không có trường "nguồn dữ liệu" hay "mẫu nhập" trong popup. Nguồn được ghi ở cột "Nguồn tạo" của danh sách; nhập tệp làm ở màn chi tiết qua "Nhập khẩu". Đóng popup sửa bằng Huỷ hiện hộp thoại "Thoát và không lưu?" với hai lựa chọn "Ở lại" / "Thoát, không lưu".

### 2.3 Chi tiết bảng chấm công tổng hợp — toàn bộ cột

Bảng kiểm tra: "Bảng chấm công tổng hợp 01/09/2026 - 30/09/2026 - Công ty Cổ phần Ô tô, xe máy", nguồn AMIS Chấm công, 88 nhân viên.

Cột định danh (không sửa):

- "STT" · "Mã nhân viên" · "Họ và tên" · "Thời gian" (01/09/2026 - 30/09/2026 cho mọi dòng) · "Tính chất lao động" (thấy các giá trị "Thử việc", "Chính thức", "Thỏa thuận chấm dứt hợp đồng") · "Đơn vị công tác".

Cột số liệu — chép nguyên văn, theo đúng thứ tự trên giao diện. Cột "Kiểu" ghi theo hành vi khi bấm sửa dòng: "nhập được" nghĩa là ô mở thành ô nhập; "chỉ đọc" nghĩa là ô không mở.

| # | Cột cha | Cột con | Kiểu | Ghi chú quan sát |
|---|---|---|---|---|
| 1 | "Số công chuẩn" | — | nhập được | khác nhau theo nhân viên: 29,5 · 23 · 25 trong cùng kỳ |
| 2 | "Công ngày thường" | — | nhập được | số thập phân, ví dụ 24,5 · 18,09 |
| 3 | "Công ngày nghỉ" | — | nhập được | toàn 0 trên demo |
| 4 | "Công ngày lễ" | — | nhập được | 3 · 2,58 · 1,5 · 0 |
| 5 | "Làm thêm giờ hưởng lương" | "17:30 - 22:00 ngày thường" · "22:00 - 08:00 ngày thường" · "17:30 - 22:00 ngày nghỉ" · "22:00 - 08:00 ngày nghỉ" · "17:30 - 22:00 ngày lễ" · "22:00 - 08:00 ngày lễ" · "17:30 - 22:00 ngày lễ nghỉ bù" · "22:00 - 08:00 ngày lễ nghỉ bù" | nhập được (8 cột) | khung giờ × loại ngày; toàn 0 trên demo |
| 6 | "Làm thêm giờ nghỉ bù" | cùng 8 cột con như trên | nhập được (8 cột) | giờ làm thêm đổi sang nghỉ bù thay vì trả tiền |
| 7 | "Nghỉ phép" | — | nhập được | 0 hoặc 1; không tách theo loại phép |
| 8 | "Nghỉ lễ" | — | nhập được | 0 · 0,5 · 1 |
| 9 | "Công tác" | — | nhập được | toàn 0 |
| 10 | "Số ngày nghỉ không lương" | — | nhập được | 2,5 · 4,25 · 22 |
| 11 | "Tổng công đi làm thực tế (ngày)" | — | nhập được | 20,5 · 24,75 |
| 12 | "Tổng công hưởng lương" | — | nhập được | 22,5 · 27,57 |
| 13 | "Công ăn ca" | — | nhập được | toàn 0 |
| 14 | "Công điều động" | — | nhập được | toàn 0 |
| 15 | "Tổng thời gian làm thêm hưởng lương" | "Chịu thuế" · "Không chịu thuế" · "Tổng cộng" | nhập được (3 cột) | tách phần giờ làm thêm chịu / không chịu thuế ngay ở dữ liệu công |
| 16 | "Tổng số giờ nghỉ bù" | — | nhập được | toàn 0 |
| 17 | "Tổng thời gian làm thêm" | — | nhập được | toàn 0 |
| 18 | "Số ngày phép chưa sử dụng" | — | chỉ đọc | 11 · 8 — số dư phép, không mở ô nhập |
| 19 | "Đi muộn, về sớm" | "Số lần" · "Số phút" | nhập được (2 cột) | ví dụ 4 lần / 4 phút, 6 lần / 19 phút, 5 lần / 92 phút |
| 20 | "Số lần cập nhật công" | — | nhập được | toàn 0 |
| 21 | "Số lần đi công tác" | — | nhập được | toàn 0 |

Tổng cộng 43 cột số liệu. Panel "Thiết lập" liệt kê đúng các cột trên, không có cột ẩn thêm; panel còn cho "Gom nhóm bản ghi": "Không" / "Một cấp" / "Hai cấp", và nút "Cấu hình bảng".

Cột nào là số thô, cột nào tính sẵn — kết luận từ hành vi sửa dòng và kiểm số:

- Chỉ "Số ngày phép chưa sử dụng" bị khoá; mọi cột còn lại, kể cả các cột "Tổng ...", đều cho ghi đè tay. MISA coi bảng chấm công tổng hợp là bản chụp số liệu, không phải công thức sống.
- Quan hệ số kiểm được trên nhiều dòng: "Tổng công hưởng lương" = "Công ngày thường" + "Công ngày nghỉ" + "Công ngày lễ" + "Nghỉ phép" + "Nghỉ lễ" (ví dụ 19,5 + 0 + 3 + 0 + 0 = 22,5; 17 + 0 + 0 + 1 + 0 = 18; 24,5 + 0 + 2,58 + 0 + 0,5 = 27,58 ≈ 27,57 hiển thị).
- "Số ngày nghỉ không lương" = "Số công chuẩn" − "Tổng công đi làm thực tế (ngày)" − "Nghỉ phép" − "Nghỉ lễ" (ví dụ 23 − 20,5 − 0 − 0 = 2,5; 23 − 17 − 1 − 0 = 5; 29,5 − 24,75 − 0 − 0,5 = 4,25; 23 − 0 − 0 − 1 = 22).
- "Tổng công đi làm thực tế (ngày)" lớn hơn "Công ngày thường" ở một số dòng (20,5 so với 19,5; 24,75 so với 24,5) — thành phần chênh chưa xác định được từ giao diện.
- Có thể tồn tại nhân viên "Số công chuẩn" 23 nhưng "Tổng công hưởng lương" 1 (người "Thỏa thuận chấm dứt hợp đồng", nghỉ không lương 22 ngày): bảng vẫn giữ dòng người đã nghỉ trong kỳ.

### 2.4 Các thao tác trên bảng chấm công

- "Chọn nhân viên": popup "Chọn nhân viên trong bảng tổng hợp công" liệt kê những người **chưa** có trong bảng (demo: 11 người) với cột "Mã nhân viên" · "Họ và tên" · "Vị trí công việc" · "Đơn vị công tác" · "Email"; tick chọn rồi "Đồng ý" (không bấm).
- "Nhập khẩu": ba bước "1. Tải lên tệp nhập khẩu" → "2. Ghép trường thông tin" → "3. Kiểm tra dữ liệu"; nhận .xls, .xlsx, .ods tối đa 5MB; có "Tải tệp mẫu" ("Bao gồm các trường bắt buộc và một số thông tin cơ bản khác"); lưu ý "Mỗi dòng dữ liệu trong tệp nhập khẩu tương ứng với một bản ghi". Chỉ mở bước 1, không tải tệp mẫu, không tiếp tục.
- Sửa dòng: bấm bút chì trên dòng → cả dòng chuyển thành ô nhập, xuất hiện nút lưu (xanh) và huỷ (đỏ). Phím Escape không thoát chế độ sửa; phải bấm nút huỷ.
- Menu "Chức năng khác": "Tham chiếu" · "Cập nhật" · "Xóa". Ý nghĩa của "Tham chiếu" và "Cập nhật" chưa quan sát được (không bấm).

### 2.5 Thu nhập khác

Cột danh sách: "Tên bảng thu nhập khác" · "Đơn vị áp dụng" · "Vị trí áp dụng" · "Thời gian" (dạng "Tháng 06/2026") · "Khoản thu nhập khác" · "Trạng thái".

Demo có 5 bảng: 4 bảng "Khen thưởng nhân viên" (tháng 6/2025 và 6/2026, mỗi tháng hai bảng cho hai nhóm đơn vị) và 1 bảng "Phụ cấp đêm" tháng 8/2025 cho toàn công ty. Một bảng có thể áp cho nhiều đơn vị (ví dụ "Repair and Maintenance Workshop, Văn phòng kiểm soát chất lượng"). Tất cả "Chưa khóa".

Popup "Thêm bảng thu nhập khác":

| Trường | Kiểu | Giá trị quan sát |
|---|---|---|
| "Thời gian" (bắt buộc) | chọn tháng | mặc định 09/2026 |
| "Đơn vị áp dụng" (bắt buộc) | chọn nhiều | mặc định "Công ty Cổ phần Ô tô, xe máy" |
| "Vị trí áp dụng" | chọn | "Tất cả các vị trí trong đơn vị" |
| "Nhân viên áp dụng" | radio "Tất cả nhân viên" / "Nhân viên được chọn" | mặc định tất cả |
| "Tên bảng thu nhập khác" (bắt buộc) | tự sinh "Bảng thu nhập khác tháng 9/2026 - Công ty Cổ phần Ô tô, xe máy" | sửa được |
| "Khoản thu nhập khác" (bắt buộc) | chọn một khoản từ danh mục thành phần lương | xem dưới |

Danh mục "Khoản thu nhập khác" chính là danh mục thành phần lương, hiển thị "MÃ - Tên" (phần thấy được trước khi đóng): "THANH_PHAN_TEST - thành phần test", "AN_TRUA - Ăn trưa", "KHEN_THUONG_NHAN_VIEN - Khen thưởng nhân viên", "LUONG_DOANH_SO - Lương doanh số", "LUONG_KPI - Lương KPI", "LUONG_LAM_THEM_CHIU_THUE - Lương làm thêm giờ (chịu thuế)", "LUONG_LAM_THEM_KCT - Lương làm thêm giờ (không chịu thuế)", "LUONG_NGAY_CONG_CONG_CHUAN_THEO_THANG - Lương ngày công (công chuẩn theo tháng)"… Bảng dữ liệu không có cờ chịu thuế riêng; thuộc tính chịu thuế nằm ở thành phần lương được chọn (một số khoản tách sẵn thành hai thành phần "chịu thuế" / "không chịu thuế").

Chi tiết bảng (ví dụ "Bảng thu nhập khác tháng 8/2025 - Công ty Cổ phần Ô tô, xe máy", khoản "Phụ cấp đêm"): cột "STT" · "Mã nhân viên" · "Họ và tên" · "Đơn vị công tác" · "Vị trí công việc" · "Phụ cấp đêm" (số tiền, cột mang đúng tên khoản) · dòng "Tổng cộng" (500.000). Vì chọn "Tất cả nhân viên", bảng có 91 dòng, hầu hết bằng 0, chỉ một người 500.000. Có "Chọn nhân viên", "Nhập khẩu", sửa / xoá từng dòng; menu "Chức năng khác" chỉ còn "Cập nhật" · "Xóa".

Nút "Dữ liệu khen thưởng" ở màn danh sách: bấm không mở gì trong tab khảo sát — chưa quan sát được.

### 2.6 Khấu trừ khác

Cột danh sách: "Tên bảng khấu trừ khác" · "Trạng thái" · "Đơn vị áp dụng" · "Vị trí áp dụng" · "Thời gian" · "Khoản khấu trừ khác" · "Nhân viên áp dụng" (thấy "Tất cả nhân viên"). Khác thu nhập khác ở chỗ danh sách hiện luôn cột "Nhân viên áp dụng" và đưa "Trạng thái" lên ngay sau tên.

Demo có 2 bảng "Phạt vi phạm quy trình" tháng 6/2025 và 6/2026 cho "Operation Support Block", đều "Chưa khóa".

Popup "Thêm bảng khấu trừ khác": cùng bộ trường với thu nhập khác — "Thời gian" (tháng) · "Đơn vị áp dụng" · "Vị trí áp dụng" · "Nhân viên áp dụng" (Tất cả / Nhân viên được chọn) · "Tên bảng khấu trừ khác" · "Khoản khấu trừ khác". Danh mục khoản khấu trừ (phần thấy được): "PHAT_DI_MUON - Phạt đi muộn", "PHAT_SU_CO - Phạt sự cố", "PHAT_VI_PHAM_QUY_TRINH - Phạt vi phạm quy trình", "THUE_TNCN_KHAU_TRU_THEM - Thuế TNCN khấu trừ thêm", "TRUY_THU_BHYT - Truy thu BHYT". Đóng popup bằng Escape hiện "Thoát và không lưu?" → chọn "Thoát, không lưu".

Chi tiết bảng ("Bảng khấu trừ Tháng 6/2026 - Khối hỗ trợ vận hành"): cột "STT" · "Mã nhân viên" · "Họ và tên" · "Đơn vị công tác" · "Vị trí công việc" · "Phạt vi phạm quy trình" (số tiền) · "Tổng cộng" (5.000.000); chỉ 7 dòng — những người có phát sinh (500.000 hoặc 1.000.000), không kéo toàn bộ nhân viên như bảng thu nhập khác dù danh sách ghi "Tất cả nhân viên". Nút "Dữ liệu khấu trừ": bấm không mở gì — chưa quan sát được.

### 2.7 Doanh số (lướt)

- Danh sách: "Tên bảng tổng hợp doanh số" · "Đơn vị áp dụng" · "Vị trí áp dụng" (thấy "Nhân viên kinh doanh online…" — bảng doanh số thường khoanh theo vị trí) · "Thời gian" ("Tháng 07/2026" hoặc "Cả năm/2025") · "Đối tượng tổng hợp" · "Nguồn tạo" (toàn "Tự thêm") · "Trạng thái". 29 bảng.
- Chi tiết: "STT" · "Mã nhân viên" · "Họ và tên" · "Đơn vị áp dụng" · "Vị trí áp dụng" · "Mục tiêu doanh số" · "Doanh số thực tế" · "Tỷ lệ hoàn thành doanh số". Cột tỷ lệ là cột tính sẵn: khi hai cột kia trống hiện "#DIV/0!".
- Gắn với thành phần lương "LUONG_DOANH_SO - Lương doanh số" (có trong danh mục thành phần); cách công thức đọc mục tiêu / thực tế thuộc màn Thành phần lương, ngoài phạm vi bản này.

### 2.8 KPI (lướt)

- Danh sách: "Tên bảng tổng hợp KPI" · "Đơn vị áp dụng" · "Vị trí áp dụng" · "Thời gian" ("Tháng 07/2026", "Quý I/2024"…) · "Đối tượng tổng hợp" · "Nguồn tạo" ("Tự thêm" hoặc "AMIS Đánh giá") · "Trạng thái". 9 bảng; 8 bảng mang tên "Kỳ đánh giá …" từ AMIS Đánh giá.
- Chi tiết bảng "Tự thêm" tháng 7/2026: chỉ có cột định danh "STT" · "Mã nhân viên" · "Họ và tên" · "Đơn vị công tác" · "Vị trí công việc", chưa có cột chỉ tiêu nào.
- Chi tiết bảng từ AMIS Đánh giá ("Kỳ đánh giá quý 1/2025"): thêm đúng một cột "Điểm đánh giá năng lực" (70 · 150 · 235 · 270 · 295 · 400), 73 nhân viên.
- Gắn với thành phần lương "LUONG_KPI - Lương KPI".

### 2.9 Sản phẩm (lướt)

- Danh sách: "Tên bảng tổng hợp sản phẩm" · "Đơn vị áp dụng" · "Vị trí áp dụng" · "Thời gian" (khoảng ngày) · "Tổng hợp theo" ("Theo tháng" / "Theo ngày") · "Đối tượng tổng hợp" · "Trạng thái". 3 bảng; nút "Danh mục sản phẩm/công đoạn" bấm không mở gì trong tab khảo sát — chưa quan sát được.
- Chi tiết ("Bảng tổng hợp sản lượng sản phẩm 01/08/2025 - 31/08/2025", tổng hợp theo tháng): "STT" · "Mã nhân viên" · "Họ và tên" · "Đơn vị công tác" · nhóm cột theo từng sản phẩm (demo có một sản phẩm "Dầu dừa dưỡng tóc") gồm "Số sản phẩm mục tiêu" · "Số sản phẩm thực tế" · "Số sản phẩm vượt mục tiêu" · nhóm "Tổng cộng" gồm ba cột cùng tên. 92 nhân viên, toàn 0.
- Trong bảng dữ liệu **không có** đơn giá, thành tiền hay dấu vết nghiệm thu; bảng chỉ giữ số lượng theo sản phẩm. Đơn giá và phép nhân "đơn giá × số lượng" không nằm ở đây — có thể ở "Danh mục sản phẩm/công đoạn" hoặc trong công thức thành phần lương, cả hai đều chưa quan sát được.

## 3. Luồng nghiệp vụ và điểm nối

### 3.1 Dữ liệu vào

- **Chấm công:** hai đường. (a) Bảng do "AMIS Chấm công" tạo — xuất hiện sẵn với "Nguồn tạo = AMIS Chấm công", một bảng mỗi tháng cho toàn công ty; (b) người dùng "Thêm" bảng thủ công ("Nguồn tạo = Tự thêm"), rồi điền số bằng sửa từng dòng hoặc "Nhập khẩu" tệp theo mẫu. Cả hai loại bảng đều cho sửa tay sau khi có số.
- **Thu nhập khác / Khấu trừ khác:** luôn tự thêm. Một bảng = một tháng × một phạm vi (đơn vị, vị trí, nhân viên áp dụng) × một khoản. Muốn ghi ba khoản cho cùng tháng phải tạo ba bảng. Số tiền nhập từng dòng hoặc nhập khẩu. Gán cho nhóm nhân viên bằng ba lớp lọc: "Đơn vị áp dụng" (nhiều đơn vị) → "Vị trí áp dụng" → "Nhân viên áp dụng" (tất cả hoặc chọn tay); sau khi tạo còn có "Chọn nhân viên" để thêm người vào bảng.
- **Doanh số, Sản phẩm:** tự thêm và nhập tay / nhập khẩu. **KPI:** tự thêm hoặc nhận từ "AMIS Đánh giá".
- Khoản của bảng thu nhập / khấu trừ là một thành phần lương trong danh mục; thuộc tính chịu thuế hay không đi theo thành phần đó, không đi theo bảng.

### 3.2 Khoá bảng dữ liệu

- Mọi bảng trên demo đều "Chưa khóa"; nhãn trạng thái là nút có biểu tượng ổ khoá — đây là nơi khoá / mở khoá, không bấm vì thuộc danh sách cấm.
- Không quan sát được: một bảng đã khoá trông thế nào, có còn sửa dòng hay "Cập nhật" được không, bảng lương có từ chối bảng chưa khoá hay không. Hai màn khảo sát song song (Bảng lương, Mẫu bảng lương) là nơi trả lời câu hỏi "bảng lương chỉ đọc bảng đã khoá?"; bản này không kết luận thay.

### 3.3 Bảng lương đọc dữ liệu

- Bảng chấm công, thu nhập khác, khấu trừ khác, doanh số, KPI, sản phẩm đều được khoanh theo cùng ba chiều "Thời gian" – "Đơn vị áp dụng" – "Vị trí áp dụng"; bảng lương (tạo theo kỳ và phạm vi tương tự — thấy ở tiêu đề tab khác: "Bảng lương Kỳ 1 - Tháng 9/2026 - Hệ thống showroom") ghép số liệu theo nhân viên và kỳ.
- Bảng chấm công đã tách sẵn những gì bảng lương cần để nhân: công theo loại ngày, giờ làm thêm theo khung giờ × loại ngày, giờ làm thêm chịu / không chịu thuế, số phút đi muộn. Bảng lương không cần suy diễn lại từ dữ liệu ngày.
- Danh mục khấu trừ có sẵn "PHAT_DI_MUON - Phạt đi muộn" nhưng số phút đi muộn lại nằm ở bảng chấm công: MISA để người dùng tự quyết phạt qua công thức thành phần lương hoặc qua bảng khấu trừ nhập tay.

### 3.4 Điều chỉnh sau khoá

- Chưa quan sát được trực tiếp. Từ giao diện suy ra ba đường có thể: mở khoá rồi sửa dòng; "Cập nhật" lại từ AMIS Chấm công; hoặc tạo bảng thu nhập / khấu trừ tháng sau để bù trừ. MISA không có khái niệm "phần bổ sung từ kỳ trước" hiển thị ở nhóm dữ liệu tính lương.

## 4. Đối chiếu với Connext

Nguồn đối chiếu: `erp-docs-research/output/rnd/payroll-current-state-2026-09-09.md` §4.1 (dòng chốt kỳ `timesheet_period_rows` sinh khi kế toán khoá kỳ, mỗi nhân sự một dòng) và §7 (quyết định PO phiên 09/09/2026).

### 4.1 Bảng so cột chấm công MISA ↔ `timesheet_period_rows` Connext

| Cột MISA | Cột Connext tương ứng | Kết luận |
|---|---|---|
| "Số công chuẩn" | `standard_workdays` | Có. Cả hai đều khác nhau theo từng người (MISA còn tuỳ chọn "Công chuẩn cố định"; Connext không áp trần theo RULE-ATT-10) |
| "Công ngày thường" | `worked_days` (một phần) | Có nhưng Connext gộp cả ngày làm bù; không tách ngày thường / ngày nghỉ / ngày lễ |
| "Công ngày nghỉ" | — | **Thiếu**: Connext không có công đi làm ngày nghỉ tính theo ngày (chỉ có giờ tăng ca ngày nghỉ) |
| "Công ngày lễ" | — | **Thiếu**: Connext ghi ngày lễ đi làm thành `ot_hours_holiday`, không có công ngày lễ theo ngày |
| "Làm thêm giờ hưởng lương" × 8 khung | `ot_hours_regular` / `ot_hours_dayoff` / `ot_hours_holiday` | Có 3/8. **Thiếu** tách giờ đêm "22:00 - 08:00" cho từng loại ngày (câu hỏi mở "làm đêm" ở §7) và loại ngày "lễ nghỉ bù" |
| "Làm thêm giờ nghỉ bù" × 8 khung | — | **Thiếu** hoàn toàn: Connext không có khái niệm làm thêm đổi nghỉ bù |
| "Nghỉ phép" | `paid_leave_days` (một khoá mỗi loại phép) | Có, Connext chi tiết hơn (theo loại phép) |
| "Nghỉ lễ" | `holiday_days` | Có |
| "Công tác" | — | **Thiếu** |
| "Số ngày nghỉ không lương" | `unpaid_leave_days` + `absent_days` | Có, Connext tách vắng không phép riêng |
| "Tổng công đi làm thực tế (ngày)" | `worked_days` | Có (gần tương đương) |
| "Tổng công hưởng lương" | — | Không cần: là tổng dẫn xuất; theo RULE-ATT-09 phần này thuộc module lương |
| "Công ăn ca" | — | **Thiếu** (Connext chưa có phụ cấp ăn ca theo ngày công; ST có phụ cấp `DAY` nhưng chưa rõ nhân với công nào) |
| "Công điều động" | — | **Thiếu** |
| "Tổng thời gian làm thêm hưởng lương" — "Chịu thuế" / "Không chịu thuế" / "Tổng cộng" | — | Không thuộc dòng chốt kỳ: theo PO #4 module lương nhân hệ số và tách chịu thuế (PIT) |
| "Tổng số giờ nghỉ bù" · "Tổng thời gian làm thêm" | dẫn xuất từ 3 cột giờ | Không cần lưu riêng |
| "Số ngày phép chưa sử dụng" | — | Không thuộc dòng chốt kỳ; thuộc nhánh LV, cần khi in phiếu lương |
| "Đi muộn, về sớm" — "Số lần" / "Số phút" | — | **Thiếu**: FR-ATT.001-07 chỉ tô đỏ cảnh báo, số phút không có trong dòng chốt kỳ |
| "Số lần cập nhật công" · "Số lần đi công tác" | — | Thiếu, giá trị thấp |
| — | `accepted_hours` / `accepted_output` | Connext có, MISA không đặt ở bảng chấm công (MISA tách thành bảng "Sản phẩm" chỉ có số lượng) |
| — | `period_supplements` (bổ sung kỳ trước) | Connext có, MISA không thấy ở nhóm dữ liệu tính lương |
| — | "Tính chất lao động" (cột định danh MISA) | Connext có `STAFF` / `SEASONAL` / `OUTSOURCE` ở PST, nhưng chưa có trạng thái "Thử việc" / "Chính thức" trên dòng chốt kỳ |

### 4.2 Dùng lại

- Mô hình "bảng dữ liệu theo kỳ × phạm vi (đơn vị, vị trí, nhân viên) × trạng thái khoá" khớp với quyết định PO #5 (1 kỳ lương = 1 kỳ công tháng đã khoá).
- "Khoản cộng / trừ thủ công" (PO #1) có thể lấy nguyên hình dạng bảng thu nhập khác / khấu trừ khác: một bảng = một tháng × một khoản = một thành phần lương, có "Nhân viên áp dụng" tất cả hoặc chọn tay, nhập khẩu theo mẫu, dòng "Tổng cộng". Cột số tiền mang tên khoản.
- Nhập khẩu ba bước với "Tải tệp mẫu" và "Ghép trường thông tin" — khớp thói quen kế toán làm việc trên Excel (persona Kế toán lương).
- "Chọn nhân viên" liệt kê người chưa có trong bảng — cách xử lý người vào giữa kỳ.
- Ghi "Nguồn tạo" (từ chấm công hay tự thêm) ngay ở danh sách để kế toán biết bảng nào tin được.
- Tách giờ làm thêm chịu thuế / không chịu thuế đã tính sẵn từ dữ liệu — gợi ý cho PIT: phần vượt mức lương giờ ngày thường mới được miễn thuế, cần biết ngay từ dữ liệu giờ.

### 4.3 Cải tiến so với MISA

- MISA cho ghi đè mọi ô kể cả các cột "Tổng …"; số tổng và số thành phần có thể lệch nhau mà không ai biết. Connext giữ RULE-ATT-09 và RULE-ATT-11: dòng chốt kỳ là bản chụp không sửa, sai lệch đi qua `period_supplements` thành dòng điều chỉnh kỳ sau mang ngày gốc (PO #5). Đây là lợi thế rõ, nên giữ.
- Connext tách phép theo loại (`paid_leave_days` một khoá mỗi loại) — MISA gộp một cột "Nghỉ phép"; giữ cách của Connext để phân biệt phép công ty trả và ốm đau / thai sản do BHXH trả.
- Bảng "Sản phẩm" của MISA chỉ có số lượng mục tiêu / thực tế / vượt, không có nghiệm thu; Connext có nghiệm thu theo ca với đơn giá đóng băng (PO #3). Giữ cách của Connext, không nên bắt chước bảng sản lượng nhập tay.
- Bảng thu nhập khác của MISA với "Tất cả nhân viên" kéo cả 91 người vào bảng dù chỉ một người có tiền; bảng khấu trừ lại chỉ giữ người có phát sinh. Connext nên nhất quán: chỉ lưu dòng có phát sinh.

### 4.4 Cần bổ sung vào dòng chốt kỳ Connext (khoảng trống MISA làm lộ ra)

- Công đi làm ngày nghỉ và ngày lễ theo ngày (không chỉ giờ tăng ca) — hoặc quyết định rõ rằng Connext chỉ ghi giờ.
- Giờ làm thêm ban đêm 22:00 – 08:00 tách theo loại ngày (đang là câu hỏi mở "làm đêm" ở §7) và loại ngày "lễ nghỉ bù".
- Số lần và số phút đi muộn / về sớm trên dòng chốt kỳ, nếu PO muốn có khoản "Phạt đi muộn" như danh mục MISA; hiện FR-ATT.001-07 chỉ cảnh báo.
- Công tác, công ăn ca: quyết định phụ cấp `DAY` (ST) nhân với công nào — MISA trả lời bằng cách có cột riêng "Công ăn ca".
- Trạng thái "Thử việc" / "Chính thức" trên dòng chốt kỳ để module lương áp tỷ lệ lương thử việc.

### 4.5 Bỏ qua

- Doanh số và KPI: ngoài phạm vi PO #1; nếu cần sau này, mô hình "bảng dữ liệu một khoản" ở §4.2 đủ chứa.
- "Tách công theo địa điểm làm việc", "Đối tượng tổng hợp = Đơn vị", "Hình thức chấm công: Theo ca / Theo ngày / Theo giờ" ở cấp bảng: Connext đã cố định chế độ tính công theo nhân sự (Hành chính / Công nhật / Tự do), không cần chọn lại ở bảng.
- "Công chuẩn cố định": trái với RULE-ATT-10 (công chuẩn theo lịch thực tế của từng người). Ghi nhận MISA có tuỳ chọn này để PO biết có khách quen dùng, nhưng không đưa vào phạm vi.
- "Làm thêm giờ nghỉ bù" ở dạng 8 cột: chỉ cần nếu chính sách OT của Connext có nghỉ bù; hiện chưa có, để câu hỏi mở cùng "làm đêm".

## 5. Điểm chưa quan sát được

- Bảng ở trạng thái "Đã khóa" và hành vi sau khoá (sửa dòng, "Cập nhật", bảng lương đọc).
- Ý nghĩa của "Tham chiếu" và "Cập nhật" trong "Chức năng khác" của bảng chấm công.
- Nội dung "Dữ liệu khen thưởng", "Dữ liệu khấu trừ", "Danh mục sản phẩm/công đoạn" (nút không phản hồi trong tab khảo sát).
- Tệp mẫu nhập khẩu (không tải).
- Nơi đặt đơn giá sản phẩm và cách nhân với số lượng.
