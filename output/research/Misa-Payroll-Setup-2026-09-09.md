# Nghiên cứu MISA AMIS Tiền lương — nhóm Thiết lập tiền lương và Thông tin nhân viên

| | |
|---|---|
| **Ngày khảo sát** | 09/09/2026 |
| **Nguồn** | Demo AMIS Tiền lương, tenant "Công ty Cổ phần Ô tô, xe máy" (chỉ đọc, không ghi) |
| **Phạm vi** | Màn "Tổng quan" › "Quy trình nghiệp vụ" và 7 thẻ thiết lập; "Thiết lập" › "Thông số mặc định", "Tùy chỉnh", "Hệ thống"; màn "Nhân viên" và hồ sơ nhân viên. Có xem lướt "Thành phần lương" chỉ để trả lời câu hỏi giảm trừ và cờ chịu thuế. |
| **Đối chiếu với** | [Hiện trạng docs Connext 09/09/2026](../rnd/payroll-current-state-2026-09-09.md), quyết định PO ở §7 |

> 📊 Sơ đồ liên kết thiết lập tiền lương: [diagrams/misa/payroll-setup.flowchart.mmd](diagrams/misa/payroll-setup.flowchart.mmd)

## Tóm tắt nhanh

- MISA tổ chức thiết lập theo ba tầng: **quy tắc mặc định cấp công ty** ("Thông số mặc định") → **ghi nhận nhanh vào hồ sơ từng nhân viên** (có thể sửa riêng) → **bảng lương đọc hồ sơ tại kỳ**. Câu mô tả trên từng tab nói rõ: "để ghi nhận nhanh vào hồ sơ nhân viên và làm căn cứ tính lương".
- Hồ sơ nhân viên có tab "Lịch sử lương" nhiều dòng theo "Ngày hiệu lực", mỗi dòng tách riêng "Lương cơ bản", "Tỉ lệ hưởng lương (%)", "Lương đóng BH", "Tổng lương", loại lương NET/GROSS và "Đối tượng đóng thuế TNCN".
- Cờ chịu thuế của phụ cấp không nằm ở "Chính sách phụ cấp" mà ở danh mục "Thành phần lương" với ba trạng thái: "Chịu thuế" / "Miễn thuế toàn phần" / "Miễn thuế một phần" kèm "Định mức". Cờ tính vào lương đóng bảo hiểm là danh sách chọn ở tab "Bảo hiểm - Công đoàn".
- Mức giảm trừ gia cảnh không có màn thiết lập riêng; là công thức của thành phần lương mặc định "GIAM_TRU_GIA_CANH" = 11.000.000 + 4.400.000 × SO_NGUOI_PHU_THUOC.
- Các tham số pháp lý (lương cơ sở, trần đóng, tỷ lệ bảo hiểm, biểu thuế) chỉ có **một giá trị hiện hành** và nút "cập nhật theo quy định của nhà nước"; không quan sát thấy phiên bản theo ngày áp dụng.

## 1. Danh mục màn hình

| Màn hình (nhãn nguyên văn) | Đường dẫn | Vai trò trong quy trình lương |
|---|---|---|
| "Tổng quan" › tab "Quy trình nghiệp vụ" | `/payroll/dashboard` | Sơ đồ 7 bước: Khai báo danh mục thành phần lương → Tạo mẫu bảng lương → Khai báo dữ liệu tính lương (Chấm công, Doanh số, KPI, Sản phẩm, Thu nhập khác, Khấu trừ khác) → Lập bảng lương → Xác nhận lương / Gửi duyệt bảng lương → Chi trả. Đáy màn có 7 thẻ thiết lập, mỗi thẻ mở tab trình duyệt mới. |
| "Thiết lập" › "Thông số mặc định" | `/payroll/setting/default-param?tab=N` | Một màn gộp 7 tab: "Mức lương", "Kỳ lương", "Thang bảng lương", "Thuế TNCN", "Bảo hiểm - Công đoàn", "Phụ cấp", "Khấu trừ". Thẻ "Thiết lập mức lương trần, lương tối thiểu" mở tab "Mức lương"; thẻ "Thiết lập thuế TNCN" mở `tab=3`; các thẻ còn lại mở tab cùng tên. Mỗi tab có nút "Lấy lại mặc định" (không bấm). |
| "Thiết lập" › "Tùy chỉnh" | `/payroll/setting/option-setting` | Ba tab "Định dạng số", "Làm tròn số", "Hiển thị dòng". Làm tròn áp cho "dữ liệu tính lương, bảng lương, bảng thuế". |
| "Thiết lập" › "Hệ thống" | `/payroll/setting/system` | "Cấu hình Email", "Nhân sự quản lý tiền lương", "Bảo mật nâng cao", "Nhật ký truy cập" — không có nghiệp vụ lương, chỉ ghi để loại trừ. |
| "Nhân viên" (thẻ "Thiết lập thông tin nhân viên" mở cùng màn) | `/payroll/setting/employee?type=1` | Danh sách nhân viên với đủ cột lương/thuế/bảo hiểm; nút "Lấy lại dữ liệu" (đồng bộ từ hệ thống), "Nhập khẩu"; menu "Chức năng khác" gồm "Thiết lập trường mở rộng" và "Quản lý dữ liệu sử dụng". |
| Hồ sơ nhân viên | `/payroll/setting/employee?type=1&mode=detail&id=…` | 5 tab: "Thông tin chung", "Lịch sử lương", "Bảo hiểm - Công đoàn", "Thuế TNCN", "Thông tin gia đình". Nút "Sửa" ở góc phải. |
| "Nhân viên" › "Quản lý dữ liệu sử dụng" | `/payroll/setting/employee/usage-management` | Thống kê "Tổng nhân viên" (đồng bộ từ Hệ thống) / "Đang sử dụng" / "Không sử dụng" cho nghiệp vụ tiền lương; nút "Thiết lập quy tắc tự động". |
| "Thành phần lương" (xem lướt) | `/payroll/salarycomposition` | Danh mục thành phần: cờ chịu thuế, công thức, giảm trừ gia cảnh. Nhóm này do đợt khảo sát khác soi chi tiết. |
| Sidebar "Thuế TNCN" | — | Chỉ có "Bảng thuế" và "Quyết toán thuế"; **không có** màn thiết lập giảm trừ. |

## 2. Cấu trúc dữ liệu suy ra từ giao diện

Quy ước: "Bắt buộc?" ghi "chưa quan sát được" khi giao diện xem không hiện dấu bắt buộc. Giá trị mặc định là giá trị đang có trên demo.

### 2.1 Tab "Mức lương" — lương cơ sở, lương tối thiểu, trần đóng

Mô tả trên màn: "Thiết lập các mức lương theo quy định của nhà nước để làm căn cứ đối chiếu khi tính lương".

| Trường | Kiểu / giá trị trên demo | Bắt buộc? | Ghi chú |
|---|---|---|---|
| "Mức lương cơ sở (VND)" | Tiền tệ, 2.340.000 | chưa quan sát được | Có nút "Cập nhật mức lương cơ sở theo quy định của nhà nước" (hộp xác nhận, đã huỷ). |
| "Mức lương trần đóng BHXH, BHYT (VND)" | Tiền tệ, 46.800.000 | chưa quan sát được | Bằng 20 × lương cơ sở. Một giá trị chung toàn công ty. |
| "Mức lương tối thiểu vùng" | Lựa chọn: "Theo cơ cấu tổ chức" (đang chọn) / "Theo khu vực làm việc" | — | Quyết định lương tối thiểu gắn vào cây đơn vị hay vào trường "Khu vực làm việc" của nhân viên. |
| Bảng theo đơn vị: "Đơn vị" · "Mức lương tối thiểu (VND)" · "Mức lương trần đóng BHTN (VND)" | Cây đơn vị nhiều cấp (Công ty → Operation Support Block → BO Block / Sales & Marketing Department / Service Department …) | — | Demo để trống toàn bộ hai cột giá trị. Không có cột vùng I–IV; người dùng tự nhập số tiền cho từng đơn vị. |
| Hiệu lực theo thời gian | **chưa quan sát được** | — | Không thấy ngày áp dụng hay lịch sử; chỉ một giá trị hiện hành. |
| Đối tượng áp dụng | Lương cơ sở, trần BHXH/BHYT: toàn công ty. Lương tối thiểu, trần BHTN: theo đơn vị hoặc khu vực làm việc. | — | |

### 2.2 Tab "Kỳ lương"

Mô tả: "Thiết lập số kỳ lương trong 1 tháng của từng đơn vị (để trống nếu không có số kỳ lương cố định)".

| Trường | Kiểu / giá trị trên demo | Ghi chú |
|---|---|---|
| "Đơn vị" | Cây đơn vị | |
| "Số kỳ lương" | Số nguyên; Công ty = 1, Operation Support Block = 2, các đơn vị khác trống | Đơn vị con kế thừa nếu trống (suy đoán từ cách để trống). Bảng lương trên tab khác đặt tên "Bảng lương Kỳ 1 - Tháng 9/2026 - Hệ thống showroom", tức bảng lương lập theo đơn vị × kỳ. |

### 2.3 Tab "Thang bảng lương"

Mô tả: "Thiết lập thang bảng lương của đơn vị để quy định về mức lương, hệ số lương theo từng bậc".

| Trường | Kiểu / giá trị trên demo | Ghi chú |
|---|---|---|
| "Quản lý thang bảng lương" | Bật/tắt; đang bật | Tắt thì không dùng thang bảng. |
| "Quản lý thang bảng lương theo" | "Mức lương" / "Hệ số"; đang chọn "Hệ số" | Chọn "Hệ số" thì mỗi ô bậc là hệ số, nhân với đơn giá. |
| "Đơn giá tiền lương" | Tiền tệ; demo trống | Nút "Chi tiết theo đơn vị" mở bảng "Đơn giá tiền lương chi tiết theo đơn vị" (Đơn vị · Đơn giá tiền lương), demo trống. |
| "Phân cấp bậc lương theo" | "Chức danh" / "Vị trí công việc"; đang chọn "Vị trí công việc" | |
| "Số bậc lương tối đa" | Số; 7 | Quyết định số cột bậc. |
| Bảng "Chi tiết thang bảng lương": "Vị trí công việc" × "Bậc lương" 1…7 | Demo "Không có dữ liệu" | Nút "Thêm dòng", "Cập nhật hồ sơ" (đẩy bậc/hệ số xuống hồ sơ nhân viên), lọc "Tất cả đơn vị". |

Gắn với vị trí: mỗi dòng là một vị trí công việc (hoặc chức danh). Gắn với hồ sơ: tab "Lịch sử lương" có "Bậc lương", "Hệ số lương", "Bậc phụ cấp", "Hệ số phụ cấp"; danh mục thành phần lương có thành phần mặc định "DON_GIA_TIEN_LUONG" (loại "Thông tin nhân viên"). Công thức lương = hệ số × đơn giá là suy đoán từ các trường này, chưa thấy công thức trực tiếp.

### 2.4 Tab "Thuế TNCN"

Mô tả: "Thiết lập các quy tắc mặc định về thuế TNCN để ghi nhận nhanh vào hồ sơ nhân viên và làm căn cứ tính lương".

| Trường | Kiểu / giá trị trên demo | Ghi chú |
|---|---|---|
| "Thuế suất của nhân viên" | Bật; bảng theo tính chất lao động | Mỗi dòng: "Miễn thuế" / "10%" / "Theo biểu lũy tiến". Demo: "Thử việc" = 10%, "Học việc" = 10%. Nút "Thêm" để thêm tính chất lao động khác. |
| "Tự động sinh lịch sử thuế suất khi thay đổi tính chất lao động" | Bật/tắt; đang tắt | Tooltip: khi tính chất lao động đổi làm đổi thuế suất, chương trình tự sinh một bản ghi lịch sử thuế suất từ tháng phát sinh (ví dụ 10/03 thử việc 10% → 10/05 chính thức lũy tiến: hai bản ghi từ tháng 3 và từ tháng 5). |
| "Biểu thuế lũy tiến" | Bảng 5 bậc, cột "Phần thu nhập tính thuế/năm (VND)" Trên–Đến, "Phần thu nhập tính thuế/tháng (VND)" Trên–Đến, "Thuế suất (%)" | Có nút cập nhật theo quy định (không bấm). |
| "Bảng quy đổi thu nhập không bao gồm thuế ra thu nhập tính thuế (Áp dụng khi tính theo lương NET)" | Bảng 5 dòng, cột "Thu nhập làm căn cứ quy đổi/tháng (TNQĐ)" và "Thu nhập tính thuế" | Chỉ dùng khi hồ sơ chọn loại lương NET. |

Biểu thuế lũy tiến trên demo:

| Bậc | Năm: trên → đến | Tháng: trên → đến | Thuế suất |
|---|---|---|---|
| 1 | – → 120.000.000 | – → 10.000.000 | 5 % |
| 2 | 120.000.000 → 360.000.000 | 10.000.000 → 30.000.000 | 10 % |
| 3 | 360.000.000 → 720.000.000 | 30.000.000 → 60.000.000 | 20 % |
| 4 | 720.000.000 → 1.200.000.000 | 60.000.000 → 100.000.000 | 30 % |
| 5 | 1.200.000.000 → – | 100.000.000 → – | 35 % |

Bảng quy đổi NET: đến 9.500.000 → TNQĐ/0,95; trên 9.500.000 đến 27.500.000 → (TNQĐ − 500.000)/0,9; trên 27.500.000 đến 51.500.000 → (TNQĐ − 3.500.000)/0,8; trên 51.500.000 đến 79.500.000 → (TNQĐ − 9.500.000)/0,7; trên 79.500.000 → (TNQĐ − 14.500.000)/0,65.

Những gì **không** nằm ở tab này nhưng thuộc nghiệp vụ thuế:

- Giảm trừ bản thân / người phụ thuộc: thành phần lương mặc định "GIAM_TRU_GIA_CANH" (loại "Thuế TNCN", nguồn tạo "Mặc định", kiểu "Tiền tệ") có giá trị `=11000000+4400000*SO_NGUOI_PHU_THUOC`. Mức 11 triệu / 4,4 triệu là mức đang cấu hình trên demo; khi viết SRS cần đối chiếu mức hiện hành theo văn bản pháp luật.
- Phương pháp tính cho từng người: hồ sơ › tab "Thuế TNCN" › "Thuế suất": "Miễn thuế" / "Theo biểu lũy tiến" / "10%" / "20%"; "Giảm trừ bản thân": Có / Không; bảng "Lịch sử thay đổi thuế suất" ("Từ tháng" · "Thuế suất" · "Giảm trừ bản thân"). Tooltip ở "10%": "Chương trình sẽ chỉ khấu trừ thuế 10% nếu thu nhập của nhân viên từ 5 triệu đồng trở lên, nếu thu nhập thấp hơn thì mặc định không tính thuế".
- Thu nhập miễn thuế: ở danh mục "Thành phần lương", thành phần có "Tính chất" = "Thu nhập" mang lựa chọn "Chịu thuế" / "Miễn thuế toàn phần" / "Miễn thuế một phần", kèm "Định mức" và cờ "Cho phép giá trị tính vượt quá định mức". Demo: "PHU_CAP_DI_LAI" đang "Chịu thuế", định mức trống.
- Làm tròn: "Tùy chỉnh" › "Làm tròn số": "Quy tắc làm tròn" = "Không làm tròn" (đang chọn) / "Luôn làm tròn lên" / "Luôn làm tròn xuống" / "Theo quy tắc làm tròn số"; "Số chữ số phần thập phân" = 2; "Thiết lập quy tắc riêng cho một số thành phần lương" (bật, "Danh sách áp dụng (1)"). "Định dạng số": ngăn cách nghìn ".", thập phân ",", 2 chữ số thập phân, số âm "(n)" màu đen.

### 2.5 Tab "Bảo hiểm - Công đoàn"

Mô tả: "Thiết lập các quy tắc mặc định về bảo hiểm để ghi nhận nhanh vào hồ sơ nhân viên và làm căn cứ tính lương".

| Trường | Kiểu / giá trị trên demo | Ghi chú |
|---|---|---|
| "Nhân viên được đóng bảo hiểm" | Bật | Điều kiện tham gia mặc định. |
| — "Theo tính chất lao động" | Đang chọn; "Thử việc" ☐, "Chính thức" ☑ | Chọn tính chất lao động nào thì được đóng. |
| — "Theo thâm niên (Tháng)" | 6 | Phương án thay thế: đủ N tháng thì đóng. |
| — "Tháng đầu tiên được đóng bảo hiểm nếu" | "Tiếp nhận ngày bất kỳ trong tháng" / "Tiếp nhận trước ngày" [1]; demo chọn "trước ngày 1" | Quy tắc tháng đầu theo ngày tiếp nhận, **không** theo số ngày công. |
| "Nhân viên đóng công đoàn phí" | Bật; "Thử việc" ☐, "Chính thức" ☑ | Tháng đầu: demo chọn "Tiếp nhận ngày bất kỳ trong tháng". |
| "Lương đóng bảo hiểm (VND)" | Bật; ba phương án: "Giống lương cơ bản" / "Nhập số tiền (VND)" = 5.000.000 (đang chọn) / "Bằng Lương cơ bản + Các khoản phụ cấp tính đóng bảo hiểm" | Phương án ba có nút "Danh sách khoản phụ cấp" — chỉ bật khi chọn phương án đó; nội dung danh sách **chưa quan sát được**. Đây là nơi khai cờ "phụ cấp tính đóng bảo hiểm". |
| "Quản lý lịch sử tham gia bảo hiểm" | Tắt | Tooltip: nếu bật, tính bảo hiểm theo lịch sử tham gia từng giai đoạn (đồng bộ từ AMIS BHXH; ví dụ tháng 8 tham gia, tháng 9 không, lập bảng lương tháng 8 vẫn tính); nếu tắt, tính theo trạng thái hiện tại trên hồ sơ. |
| "Tỉ lệ đóng đối với người Việt Nam" | "Người lao động đóng": BHXH 8,00 · BHYT 1,50 · BHTN 1,00; "Doanh nghiệp đóng": BHXH 17,50 · BHYT 3,00 · BHTN 1,00 · KPCĐ 2,00 | Nút cập nhật theo quy định hiện hành (hộp xác nhận "Chương trình sẽ cập nhật lại tỷ lệ đóng bảo hiểm đối với người Việt Nam theo quy định hiện hành của nhà nước…", đã "Hủy bỏ"). |
| "Tỉ lệ đóng đối với người nước ngoài" | NLĐ: 8,00 · 1,50 · "_"; DN: 17,50 · 3,00 · "_" · 2,00 | BHTN không áp cho người nước ngoài. |
| Hiệu lực theo thời gian | **chưa quan sát được** | Không có ngày áp dụng cho tỷ lệ. |
| Điều kiện số ngày công tối thiểu | **không có** | MISA không dùng ngày công làm điều kiện tham gia. |

Trên hồ sơ (tab "Bảo hiểm - Công đoàn" của nhân viên): "Tham gia công đoàn" Có/Không; "Tham gia bảo hiểm" ("Đang tham gia" / "Không tham gia"); "Lương đóng BH"; "Tỷ lệ đóng bảo hiểm của nhân viên" và "của doanh nghiệp" theo từng người (BHXH/BHYT/BHTN) — tức có thể ghi đè theo người.

Thành phần lương mặc định liên quan (xem lướt): "BHXH", "BHYT", "BHTN" (tính chất "Khấu trừ"), "BHXH_CONG_TY_DONG", "BHYT_CONG_TY_DONG", "BHTN_CONG_TY_DONG" (tính chất "Khác"), "CĐP" — "Công đoàn phí" = `0.01*LUONG_DONG_BH` (khấu trừ của người lao động 1 %; KPCĐ 2 % là phần doanh nghiệp).

### 2.6 Tab "Phụ cấp" — chính sách phụ cấp

Mô tả: "Khai báo chính sách phụ cấp áp dụng cho từng vị trí công việc để ghi nhận nhanh vào thông tin lương của nhân viên".

Danh sách: "Tên chính sách" · "Đơn vị áp dụng" · "Khoản phụ cấp" · "Trạng thái"; lọc "Trạng thái: Đang áp dụng", "Tất cả đơn vị"; nút "Thêm mới". Demo có 3 chính sách, đều áp toàn công ty: "Phụ cấp đi lại", "Phụ cấp điện thoại", "Phụ cấp trách nhiệm".

Chi tiết "Xem Chính sách Phụ cấp đi lại - Công ty Cổ phần Ô tô, xe máy":

| Trường | Kiểu / giá trị trên demo | Ghi chú |
|---|---|---|
| "Đơn vị áp dụng" | Công ty Cổ phần Ô tô, xe máy | Đối tượng cấp đơn vị. |
| "Khoản phụ cấp" | "Phụ cấp đi lại" | Chọn từ danh mục thành phần lương (mã "PHU_CAP_DI_LAI"). |
| "Tên chính sách" | Chuỗi | |
| "Trạng thái" | "Đang áp dụng" / "Ngừng áp dụng" | |
| "Giá trị phụ cấp" › "Quản lý theo thang bảng phụ cấp" | Bật/tắt; đang tắt | Bật thì dùng "Bậc phụ cấp"/"Hệ số phụ cấp" (thấy ở hồ sơ). |
| Bảng "Vị trí công việc" · "Định mức" · "Giá trị" | 3 dòng: "Nhân viên kinh doanh; Trưởng phòng kinh doanh" 500.000/500.000; "Giám đốc văn phòng; Phó giám đốc văn phòng" 1.000.000/1.000.000; "Tổng giám đốc; Phó tổng giám đốc" 2.000.000/2.000.000 | Một dòng gom nhiều vị trí. "Định mức" và "Giá trị" tách riêng (định mức dùng cho miễn thuế một phần). |
| Cách tính (cố định tháng / theo ngày công / theo giờ / %) | **không có ở chính sách** | Nằm ở thành phần lương ("Giá trị": "Tự động cộng tổng giá trị của các nhân viên" hoặc "Tính theo công thức tự đặt") và mẫu bảng lương. |
| Cờ chịu thuế | **không có ở chính sách** | Ở thành phần lương (§2.4). |
| Cờ tính vào lương đóng BH | **không có ở chính sách** | Ở tab "Bảo hiểm - Công đoàn" › "Danh sách khoản phụ cấp". |
| Hiệu lực | **không có ngày hiệu lực ở chính sách** | Khi ghi vào hồ sơ, khoản phụ cấp nằm trong dòng "Lịch sử lương" có "Ngày hiệu lực". |

### 2.7 Tab "Khấu trừ" — chính sách khấu trừ

Cùng khuôn với Phụ cấp: "Tên chính sách" · "Đơn vị áp dụng" · "Khoản khấu trừ" · "Trạng thái"; mô tả "Khai báo chính sách khấu trừ áp dụng cho từng vị trí công việc để ghi nhận nhanh vào thông tin lương của nhân viên". Demo: "Không có dữ liệu". Trên hồ sơ có nút "Thêm khoản khấu trừ" trong dòng Lịch sử lương. Form chi tiết chưa quan sát được vì không có bản ghi.

### 2.8 Màn "Nhân viên" và hồ sơ nhân viên

Danh sách (lọc "Trạng thái: Đang làm việc", tổng 89): "Mã nhân viên" · "Họ và tên" · "Đơn vị công tác" · "Vị trí công việc" · "Khu vực làm việc" · "Mã số thuế" · "Email cơ quan" · "Email cá nhân" · "Ngày học việc" · "Ngày thử việc" · "Ngày chính thức" · "Trạng thái" · "Tính chất lao động" · "Lương cơ bản" · "Lương đóng BH" · "Thuế suất" · "Số người phụ thuộc" · "Giảm trừ bản thân" · "Tham gia công đoàn" · "Tham gia bảo hiểm".

Quan sát trên demo: "Khu vực làm việc" trống toàn bộ; "Lương đóng BH" mọi người = 5.000.000 (đúng bằng quy tắc "Nhập số tiền" ở §2.5); "Thuế suất" đa số "Theo biểu lũy tiến", một người "10%" và "Giảm trừ bản thân" = "-"; "Tính chất lao động" có "Chính thức", "Thử việc", "Khác".

Hồ sơ nhân viên (ví dụ "DHBAC - Đặng Hồng Bắc"):

| Tab | Trường (nguyên văn) | Ghi chú |
|---|---|---|
| "Thông tin chung" | "Mã nhân viên", "Họ và tên" (có biểu tượng khoá), "Đơn vị công tác", "Vị trí công việc", "Nhóm vị trí", "Bậc", "Khu vực làm việc", "Mã số thuế", "Giới tính", "Ngày sinh", "Quốc tịch", "Điện thoại", "Quản lý trực tiếp", "Email cơ quan", "Email cá nhân", "Tài khoản ngân hàng", "Mở tại ngân hàng", "Chi nhánh", "Ngày học việc", "Ngày thử việc", "Ngày chính thức", "Trạng thái lao động", "Tính chất lao động", "Ngày nghỉ việc", "Mật khẩu phiếu lương" | Biểu tượng khoá ở "Họ và tên" cho thấy trường do hệ thống nhân sự quản lý; trường nào khác bị khoá **chưa quan sát được** (không mở form Sửa). |
| "Lịch sử lương" | Danh sách dòng theo "Ngày hiệu lực" (nút "Thêm", "Nhân bản", "Xóa"). Mỗi dòng: "Ngày hiệu lực" (21/12/2023), "Loại lương" NET / GROSS (NET), "Đối tượng đóng thuế TNCN" "Nhân viên đóng" / "Công ty đóng", "Đơn vị công tác", "Vị trí công việc", "Chức danh", "Tính chất lao động", "Phụ cấp" (trường mở rộng tự thêm, kiểu Số), "Bậc lương", "Hệ số lương", "Bậc phụ cấp", "Hệ số phụ cấp", "Lương cơ bản" (21.000.000), "Tỉ lệ hưởng lương (%)" (100), "Lương đóng BH" (5.000.000), "Tổng lương" (21.000.000, có tooltip), "Ghi chú"; nút "Thêm khoản phụ cấp", "Thêm khoản khấu trừ" | Đây chính là "lịch sử lương theo hiệu lực". Đơn vị và vị trí cũng nằm trong dòng lịch sử, tức thay đổi vị trí kéo theo một dòng lương mới. |
| "Bảo hiểm - Công đoàn" | "Tham gia công đoàn" Có/Không; "Tham gia bảo hiểm"; "Lương đóng BH"; "Tỷ lệ đóng bảo hiểm của nhân viên" BHXH 8 / BHYT 1,5 / BHTN 1; "của doanh nghiệp" 17,5 / 3 / 1 | Ghi đè theo người. |
| "Thuế TNCN" | "Thuế suất": Miễn thuế / Theo biểu lũy tiến / 10% / 20%; "Giảm trừ bản thân" Có/Không; bảng "Lịch sử thay đổi thuế suất" ("Từ tháng" · "Thuế suất" · "Giảm trừ bản thân"), nút "Thêm" | "20%" dành cho cá nhân không cư trú (suy đoán từ pháp luật, giao diện không chú thích). |
| "Thông tin gia đình" | "Họ và tên" · "Quan hệ" · "Ngày sinh" · "Là người phụ thuộc" · "Thời điểm tính giảm trừ" (Tháng 01/2024) · "Thời điểm kết thúc giảm trừ"; nút "Thêm" | Số người phụ thuộc đếm theo tháng hiệu lực → nuôi công thức GIAM_TRU_GIA_CANH. |

"Thiết lập trường mở rộng" (menu "Chức năng khác"): thêm trường tuỳ chỉnh cho nhóm "Thông tin chung" và "Lịch sử lương" ("Tên trường" · "Loại trường" · "Kiểu dữ liệu"); demo có trường "Phụ cấp" loại "Tự thêm" kiểu "Số" ở Lịch sử lương.

"Quản lý dữ liệu sử dụng": 107 "Tổng nhân viên" ("Tất cả nhân viên đang làm việc được đồng bộ từ Hệ thống"), 89 "Đang sử dụng", 18 "Không sử dụng"; bảng nhân viên với "Trạng thái", "Tính chất lao động", "Ngày thử việc", "Ngày chính thức", "Ngày nghỉ việc".

Nhập tại đâu: danh sách được **đồng bộ từ hệ thống nhân sự** (nút "Lấy lại dữ liệu"; thống kê "đồng bộ từ Hệ thống"); phần lương / thuế / bảo hiểm / gia đình có nút "Sửa" ngay trong Tiền lương; lịch sử tham gia bảo hiểm đến từ AMIS BHXH khi bật tuỳ chọn. Ranh giới chính xác trường nào chỉ đọc chưa quan sát được.

## 3. Luồng nghiệp vụ và điểm nối

Luồng chuẩn MISA vẽ trên màn "Quy trình nghiệp vụ": khai báo danh mục thành phần lương → tạo mẫu bảng lương → khai báo dữ liệu tính lương → lập bảng lương → xác nhận / gửi duyệt → chi trả. Nhóm thiết lập đứng trước bước một và nuôi hồ sơ nhân viên.

Điểm nối từ từng thiết lập tới nơi tiêu thụ:

- "Mức lương" → bảng lương: trần 46.800.000 chặn lương đóng BHXH/BHYT; "Mức lương trần đóng BHTN" theo đơn vị chặn BHTN; lương tối thiểu để "đối chiếu" (chưa thấy chặn cứng ở đâu).
- "Kỳ lương" → "Lập bảng lương": số bảng lương một tháng của mỗi đơn vị (Kỳ 1 / Kỳ 2).
- "Thang bảng lương" → hồ sơ ("Cập nhật hồ sơ" đẩy "Bậc lương", "Hệ số lương") → thành phần "DON_GIA_TIEN_LUONG" → công thức mẫu bảng lương.
- "Thuế TNCN" → hồ sơ (thuế suất mặc định theo tính chất lao động, có thể tự sinh lịch sử) → "Bảng thuế" (biểu lũy tiến, quy đổi NET) → "Quyết toán thuế". Người phụ thuộc → SO_NGUOI_PHU_THUOC → GIAM_TRU_GIA_CANH.
- "Bảo hiểm - Công đoàn" → hồ sơ ("Tham gia bảo hiểm", "Lương đóng BH", tỷ lệ) → thành phần BHXH / BHYT / BHTN / *_CONG_TY_DONG / CĐP → bảng lương. Khi bật "Quản lý lịch sử tham gia bảo hiểm", nguồn là AMIS BHXH thay vì trạng thái hồ sơ.
- "Phụ cấp" / "Khấu trừ" → hồ sơ ("Thêm khoản phụ cấp" / "Thêm khoản khấu trừ" trong dòng Lịch sử lương) → thành phần "PHU_CAP_*" → mẫu bảng lương. Cờ chịu thuế và định mức đi theo thành phần, không theo chính sách.
- "Tùy chỉnh" › "Làm tròn số" → mọi bảng tính (dữ liệu tính lương, bảng lương, bảng thuế), có ngoại lệ theo từng thành phần.
- Hồ sơ "Lịch sử lương" → bảng lương đọc dòng có "Ngày hiệu lực" phù hợp kỳ (suy đoán từ cấu trúc; chưa quan sát cách chọn dòng khi đổi lương giữa kỳ).

Sơ đồ tổng hợp: [diagrams/misa/payroll-setup.flowchart.mmd](diagrams/misa/payroll-setup.flowchart.mmd).

## 4. Đối chiếu với Connext (khách hàng nông trường + văn phòng)

### 4.1 Dùng lại

| Ý tưởng MISA | Áp vào Connext |
|---|---|
| Ba tầng: quy tắc mặc định cấp công ty → ghi nhận vào hồ sơ có ghi đè → bảng lương đọc hồ sơ tại kỳ | Đúng với hướng PAY / SI / PIT: BRD SI và PIT khai quy tắc cấp công ty; PF.001 / CT.005 mang giá trị đã ghi nhận; SRS bảng lương chỉ đọc hồ sơ và cảnh báo thiếu dữ liệu. |
| "Lịch sử lương" theo "Ngày hiệu lực" tách "Lương cơ bản", "Tỉ lệ hưởng lương", "Lương đóng BH", "Tổng lương" | Trả lời câu hỏi mở "lương đóng BHXH lấy trường nào": MISA dùng **trường riêng "Lương đóng BH"**, giá trị mặc định do quy tắc (giống lương cơ bản / số cố định / lương cơ bản + phụ cấp tính BH). Đề xuất CT.005 và PF thêm trường lương đóng bảo hiểm riêng, không lấy thẳng `baseSalary` hay `agreedSalary`; giữ quy tắc mặc định ở BRD SI. |
| Cờ thuế của phụ cấp ở danh mục khoản, ba trạng thái "Chịu thuế / Miễn thuế toàn phần / Miễn thuế một phần" + "Định mức" + "Cho phép giá trị tính vượt quá định mức" | ST.001 thêm `tax_treatment` (ba giá trị) và `tax_exempt_limit`; phần vượt định mức mới chịu thuế. Đây là câu trả lời cho khoảng trống 15. |
| Cờ "phụ cấp tính đóng bảo hiểm" là danh sách chọn ở thiết lập bảo hiểm, tách khỏi cờ thuế | ST.001 thêm `is_insurance_base` hoặc BRD SI giữ danh sách khoản cộng vào lương đóng BH; hai cờ độc lập nhau. |
| Thuế suất mặc định theo tính chất lao động (thử việc / học việc 10 %) + lựa chọn theo người (Miễn / lũy tiến / 10 % / 20 %) + ngưỡng 5 triệu cho 10 % + "Lịch sử thay đổi thuế suất" theo tháng | Trả lời "cách tính thuế cho Công nhật / Tự do": đặt phương pháp thuế theo người với mặc định theo loại đối tượng (SEASONAL → 10 %, ngưỡng 5 triệu, có thể "Miễn thuế" khi có cam kết). PF.001 cấu trúc hoá `tax_method`, `personal_deduction_applied`, lịch sử theo tháng. |
| Người phụ thuộc có "Thời điểm tính giảm trừ" / "Thời điểm kết thúc giảm trừ" theo tháng | PF.001 thêm bảng người phụ thuộc với tháng bắt đầu / kết thúc; số người phụ thuộc tính theo tháng của kỳ lương. |
| Điều kiện tham gia BH: theo tính chất lao động hoặc thâm niên, cộng quy tắc tháng đầu theo ngày tiếp nhận ("trước ngày N" hay "ngày bất kỳ") | Thay câu hỏi "số ngày công tối thiểu" bằng quy tắc ngày tiếp nhận; CT.005 thêm cờ tham gia và ngày bắt đầu (đã dự kiến ở §8 hiện trạng). |
| Hai bảng tỷ lệ (người Việt Nam / người nước ngoài), tỷ lệ theo người có thể ghi đè | BRD SI: bảng tỷ lệ theo quốc tịch; SRS cho phép ghi đè theo người khi có căn cứ. |
| Làm tròn cấp công ty + ngoại lệ theo thành phần | SRS bảng lương: quy tắc làm tròn một chỗ, mặc định không làm tròn, 2 chữ số thập phân. |
| "Kỳ lương" theo đơn vị (1 hoặc 2 kỳ/tháng) | PO đã chốt 1 kỳ lương = 1 kỳ công tháng; ghi nhận đây là hướng mở rộng khi có đơn vị trả hai kỳ. |

### 4.2 Cải tiến so với MISA

- **Hiệu lực theo thời gian của tham số pháp lý:** MISA chỉ giữ một giá trị hiện hành cho lương cơ sở, trần đóng, tỷ lệ bảo hiểm, biểu thuế, mức giảm trừ; đổi giữa năm phải bấm "cập nhật theo quy định" và tính lại. Connext đã quyết định mọi tham số có hiệu lực theo ngày ngay từ bản đầu — giữ nguyên, đây là lợi thế cho kế toán khi mức đổi giữa năm (rủi ro đã nêu ở persona Kế toán lương).
- **Lương tối thiểu vùng theo địa điểm:** MISA gán theo cây đơn vị hoặc "Khu vực làm việc" của nhân viên, không có khái niệm vùng I–IV. Khách nông trường có người làm ở nhiều nông trường thuộc vùng khác nhau → gán vùng theo dự án / nông trường (PRJ) và cho phép hồ sơ ghi đè, thay vì theo phòng ban.
- **Giảm trừ gia cảnh là tham số có hiệu lực, không phải công thức chôn trong thành phần lương:** MISA để 11.000.000 và 4.400.000 trong công thức GIAM_TRU_GIA_CANH; đổi mức là sửa công thức. Connext nên đưa hai mức này vào BRD PIT như tham số có ngày hiệu lực.
- **Lịch sử tham gia bảo hiểm:** MISA lấy từ AMIS BHXH; Connext không có nguồn này nên thay bằng ngày bắt đầu / kết thúc tham gia trên hợp đồng và tính theo tháng của kỳ.
- **Thang bảng lương:** demo trống, mô hình bậc × hệ số × đơn giá phù hợp doanh nghiệp lớn. Với nông trường + văn phòng nhỏ, bỏ qua đợt đầu; giữ lương thoả thuận ở hợp đồng (CT.005) và đơn giá ca ở JOB.001.

### 4.3 Bỏ qua

- "Cấu hình Email", "Bảo mật nâng cao", "Nhật ký truy cập", "Mật khẩu phiếu lương", "Thiết lập trường mở rộng".
- Bảng quy đổi lương NET và "Đối tượng đóng thuế TNCN: Công ty đóng" — chỉ cần nếu PO quyết định hỗ trợ lương NET; đề xuất đợt đầu chỉ GROSS và ghi câu hỏi mở.
- "Quản lý dữ liệu sử dụng" (chọn nhân viên nào tham gia tính lương) — Connext dùng loại đối tượng và chế độ tính công đã có (STAFF / SEASONAL / OUTSOURCE, Hành chính / Công nhật / Tự do).

### 4.4 Trả lời các câu hỏi mở của Connext (§7 hiện trạng)

| Câu hỏi | Trả lời từ nhóm thiết lập MISA |
|---|---|
| Lương đóng BHXH lấy `baseSalary` hay `agreedSalary`? | Không lấy trực tiếp; là trường riêng "Lương đóng BH" trên hồ sơ, mặc định theo quy tắc cấp công ty (giống lương cơ bản / số cố định / lương cơ bản + phụ cấp tính BH), chặn bởi trần 20 × lương cơ sở (BHXH/BHYT) và trần theo đơn vị (BHTN). |
| Phụ cấp chịu thuế? | Ba trạng thái theo khoản + định mức miễn; cờ đóng BH tách riêng. |
| Phụ cấp `DAY` nhân với công nào? | Không quyết định ở thiết lập; do công thức thành phần lương và mẫu bảng lương — cần đợt khảo sát "Thành phần lương / Mẫu bảng lương" trả lời. |
| Cách tính thuế cho Công nhật / Tự do? | Phương pháp theo người: "10%" (chỉ khấu trừ khi thu nhập ≥ 5 triệu) hoặc "Miễn thuế"; mặc định theo tính chất lao động. |
| Làm đêm và OT ban đêm? | **Chưa quan sát được** trong nhóm thiết lập; tiêu đề tab của đợt khác cho thấy có thành phần "LUONG_LAM_THEM_CHIU_THUE" (lương làm thêm giờ chịu thuế), tức phần miễn thuế của OT xử lý ở thành phần lương. |
| Người vừa lương tháng vừa lương ca trong cùng kỳ? | Hồ sơ MISA chỉ có một "Lương cơ bản" và "Tỉ lệ hưởng lương" mỗi dòng hiệu lực; không thấy cơ chế hai chế độ song song — chưa trả lời được. |
| Khoán tập thể chia theo tổ; ruleset đơn giá theo tập nhân sự? | Ngoài phạm vi nhóm thiết lập. |

## 5. Ghi chú kiểm chứng

- Khảo sát chỉ đọc: mọi hộp thoại "cập nhật theo quy định" đều chọn "Hủy bỏ" hoặc Escape; không bấm "Lưu", "Sửa", "Lấy lại dữ liệu", "Nhập khẩu", "Lấy lại mặc định", "Cập nhật hồ sơ". Ô tìm kiếm ở "Thành phần lương" có gõ chữ "Phụ cấp" để lọc danh sách (không lưu). Demo giữ nguyên trạng.
- Chưa quan sát được: nội dung "Danh sách khoản phụ cấp" (tab Bảo hiểm), form Sửa của hồ sơ nhân viên (trường nào khoá), form chính sách khấu trừ, cách bảng lương chọn dòng Lịch sử lương khi đổi lương giữa kỳ, tab "Hiển thị dòng" của Tùy chỉnh.
