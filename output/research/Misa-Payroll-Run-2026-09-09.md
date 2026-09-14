# Nghiên cứu MISA AMIS Tiền lương — nhóm Tính lương: Bảng lương · Tạm ứng · Tổng hợp lương

- Ngày khảo sát: 09/09/2026, trên demo `demoamisapp.misa.vn`, tenant "Công ty Cổ phần Ô tô, xe máy".
- Phương pháp: chỉ đọc giao diện. Mở popup, menu và tooltip rồi đóng bằng "Hủy bỏ" / "Đóng" / Escape; không bấm nút ghi dữ liệu. Demo giữ nguyên.
- Ngoài phạm vi theo quyết định PO: "Phân bổ lương", "Ngân sách lương". Trợ lý AI, thông báo, chat, phân quyền bỏ qua.
- Câu hỏi trung tâm: MISA dùng đầu vào để dựng bảng lương thế nào, và vòng đời một bảng lương đi qua những mốc nào.

> 📊 Sơ đồ vòng đời bảng lương: [diagrams/misa/payroll-run.flowchart.mmd](diagrams/misa/payroll-run.flowchart.mmd)

## 1. Inventory màn hình

### 1.1 Màn hình và đường dẫn

| Màn hình | Đường dẫn | Ghi chú |
|---|---|---|
| Danh sách bảng lương | `/payroll/salary` | Nút "Quy tắc tính lương", "Thêm"; lọc theo loại bảng lương và đơn vị |
| Quy tắc tính lương | `/payroll/salary/salary-rule` | Trang thiết lập riêng, mở từ nút trên danh sách |
| Chi tiết bảng lương | `/payroll/salary/{bảng}/{đơn vị}` | Mở bằng double-click dòng; có tab con nhúng bảng dữ liệu nguồn |
| Danh sách tạm ứng | `/payroll/salary/salary-advance` | Nút "Chứng từ tạm ứng", "Thêm" |
| Chi tiết bảng tạm ứng | `/payroll/salary/salary-advance/{bảng}/{đơn vị}/1` | Mở bằng click tên bảng |
| Chứng từ tạm ứng | `/payroll/salary/advance-voucher` | Chỉ hiện dữ liệu chuyển từ AMIS Kế toán; demo trống |
| Danh sách bảng tổng hợp lương | `/payroll/salary/salary-summary` | Nút "Thêm" |
| Chi tiết bảng tổng hợp lương | `/payroll/salary/salary-summary/{bảng}/{đơn vị}` | Dạng cây theo đơn vị công tác |
| Tổng quan, tab "Quy trình nghiệp vụ" | `/payroll/dashboard` | Sơ đồ quy trình chuẩn của MISA (xem 1.3) |

### 1.2 Vai trò suy ra từ giao diện

MISA không hiện tên vai trò trên các màn này (phân quyền bỏ qua). Từ nút bấm và trạng thái suy ra bốn vai:

- Người làm lương (HR / C&B): lập bảng lương, chọn nhân viên, nhập khẩu, sửa tay, kiểm tra sai lệch, gửi phiếu lương, gửi duyệt, khoá.
- Nhân viên: nhận phiếu lương qua ứng dụng / email / AMIS Chat, xác nhận hoặc thắc mắc (cột "Trạng thái xác nhận", "Thắc mắc phiếu lương"; ô "Phản hồi phiếu lương" trên Tổng quan).
- Người duyệt: nhận "Gửi duyệt bảng lương" — màn duyệt không quan sát được trên demo.
- Kế toán / thủ quỹ: "Trả lương" chuyển sang nhóm Chi trả (ngoài phạm vi bản này).

### 1.3 Quy trình chuẩn MISA công bố trên Tổng quan

"Khai báo danh mục thành phần lương" → "Tạo mẫu bảng lương" → "Khai báo dữ liệu tính lương" (Chấm công · Doanh số · KPI · Sản phẩm · Thu nhập khác · Khấu trừ khác) → "Lập bảng lương" → "Xác nhận lương" và "Gửi duyệt bảng lương" (hai nhánh song song từ "Lập bảng lương") → "Chi trả". Hàng thiết lập bên dưới: "Thiết lập thông tin nhân viên", "Thiết lập mức lương trần, lương tối thiểu", "Thiết lập thang bảng lương", "Thiết lập thuế TNCN", "Thiết lập bảo hiểm - công đoàn", "Thiết lập chính sách phụ cấp", "Thiết lập chính sách khấu trừ".

## 2. Cấu trúc dữ liệu suy ra từ giao diện

Chỉ ghi những gì thấy thật trên demo. Nhãn nguyên văn để trong dấu nháy.

### 2.1 Danh sách bảng lương

- Cột: "Tên bảng lương" · "Đơn vị áp dụng" · "Kỳ lương" · "Vị trí áp dụng" · "Tính chất lao động" · "Loại bảng lương" · "Tính vào báo cáo" · "Quy tắc tính lương" · "Trạng thái".
- Giá trị "Kỳ lương" tồn tại trên demo: "Kỳ 1 - Tháng 09/2026", "Kỳ 2 - Tháng 06/2025", "Tháng 07/2026" — tức một tháng có thể có nhiều kỳ, hoặc một kỳ trọn tháng.
- "Loại bảng lương": "Bảng lương chi tiết" / "Bảng lương tổng hợp" (30/30 bảng demo là chi tiết).
- "Tính vào báo cáo": "Có" (tất cả bảng demo).
- "Quy tắc tính lương": "Gộp chung trên 1 bảng lương" (tất cả bảng demo).
- "Trạng thái" quan sát được: "Chưa khóa" (29 bảng, icon ổ khoá mở) và "Đã khóa" (1 bảng, icon ổ khoá đóng, màu đỏ). Không thấy trạng thái nào khác trên danh sách; các trạng thái duyệt / chi trả (nếu có) chưa quan sát được.
- Bộ lọc: ô tìm kiếm; "Loại bảng lương: Tất cả / Bảng lương chi tiết / Bảng lương tổng hợp"; "Tất cả đơn vị"; panel "Bộ lọc" thêm điều kiện theo "Tên bảng lương", "Kỳ lương", "Vị trí áp dụng", "Tính chất lao động", "Tính vào báo cáo", "Quy tắc tính lương", "Trạng thái" với nút "Bỏ lọc" / "Áp dụng".
- Hover dòng hiện icon thùng rác (xoá bảng) ở cuối dòng.

### 2.2 Popup "Thêm bảng lương"

| Trường | Bắt buộc | Quan sát |
|---|---|---|
| Công tắc "Không tính vào báo cáo" | — | Tooltip: "Bảng lương này sẽ không được thống kê vào TẤT CẢ các báo cáo (trừ báo cáo Lịch sử lương của nhân viên và Tổng hợp công nợ)" |
| "Loại bảng lương" | — | Radio "Bảng lương chi tiết" (mặc định) / "Bảng lương tổng hợp". Tooltip: nếu đơn vị tính lương nhiều lần một tháng thì chọn bảng lương chi tiết để tính từng kỳ, cuối tháng tạo bảng lương tổng hợp để tính tổng lương cả tháng và các khoản thuế, bảo hiểm (câu bị cắt ở cuối) |
| "Kỳ lương" | — | Chọn tháng/năm, mặc định "09/2026" (tháng hiện tại). Không thấy chọn số kỳ trong tháng ở popup; tên "Kỳ 1 / Kỳ 2" nhiều khả năng do người dùng đặt trong tên hoặc do quy tắc "Quản lý 2 bảng lương khác nhau trong cùng 1 tháng" — chưa quan sát được |
| "Đơn vị áp dụng" | có | Chọn nhiều đơn vị (chip), mặc định công ty |
| "Vị trí áp dụng" | — | Mặc định "Tất cả các vị trí trong đơn vị" |
| "Tính chất lao động" | — | Mặc định "Tất cả tính chất lao động" |
| "Tên bảng lương" | có | Tự sinh "Bảng lương tháng 9/2026 - Công ty Cổ phần Ô tô, xe máy"; chuyển sang loại tổng hợp thì tự đổi thành "Bảng lương tổng hợp Tháng 9/2026 - …" |
| "Dữ liệu tính lương" | có | Chỉ có ở loại chi tiết. Tự gợi ý "Bảng chấm công tổng hợp 01/09/2026 - 30/09/2026 - Công ty Cổ phần Ô tô, xe máy". Nút "Thêm dữ liệu" mở danh sách loại nguồn: "Chấm công" · "Doanh số" · "KPI" · "Sản phẩm" · "Thu nhập khác" · "Khấu trừ khác" · "Tạm ứng". Mỗi dòng có icon thùng rác để bỏ nguồn |
| "Tổng hợp từ" | có | Chỉ có ở loại tổng hợp, thay cho "Dữ liệu tính lương". Tự liệt kê các bảng lương chi tiết cùng kỳ ("Bảng lương Kỳ 1 - Tháng 9/2026 - Hệ thống showroom", "… - Khối hỗ trợ vận hành; Xưởng sửa chữa và bảo trì") và nút "Thêm bảng lương chi tiết" |

- Nút "Hủy bỏ" / "Lưu". Escape hoặc "Hủy bỏ" khi đã có dữ liệu hiện hộp "Thoát và không lưu?" với "Ở lại" / "Thoát, không lưu".
- Không có trường chọn mẫu bảng lương trong popup. Popup "Tham chiếu" của bảng đã lập cho thấy mẫu được gắn sẵn ("Mẫu bảng lương Hệ thống showroom - Bán hàng"), nên nhiều khả năng mẫu được suy từ đơn vị / vị trí áp dụng — chưa quan sát được cơ chế chọn.
- Kỳ dữ liệu: bảng chấm công nguồn được gợi ý đúng tháng của "Kỳ lương"; không thấy chọn kỳ dữ liệu lệch tháng trên popup.

### 2.3 Trang "Quy tắc tính lương"

Phụ đề: "Thiết lập quy tắc tính lương cho nhân viên trong các trường hợp đặc biệt". Bốn nhóm:

- "Tính lương cho nhân viên điều chuyển công tác trong tháng" (tooltip: "Khi nhân viên có nhiều lịch sử lương với đơn vị công tác khác nhau trong kỳ tính lương"): "Gộp chung trên 1 bảng lương" (đang chọn) hoặc "Tách lương riêng từng đơn vị". Khi tách:
  - "Các khoản lương, phụ cấp, khấu trừ tính theo công hưởng lương: Phân bổ theo số công hưởng lương tại từng đơn vị".
  - "Các khoản lương, phụ cấp, khấu trừ là số tiền cố định hoặc không tính theo số công": "Tính cho đơn vị cũ" / "Tính cho đơn vị mới" / "Tính cho đơn vị làm việc sau ngày [1] của tháng".
  - "Các khoản bảo hiểm, công đoàn": ba lựa chọn tương tự.
  - "Thuế TNCN": ba lựa chọn tương tự.
- "Quản lý 2 bảng lương khác nhau trong cùng 1 tháng": "Có" (đang chọn) / "Không".
- "Tính thuế TNCN cho nhân viên chịu thuế 10%": "Thu nhập chịu thuế * Thuế suất" (đang chọn) / "Tổng thu nhập * Thuế suất".
- "Tính bảo hiểm cho nhân viên nghỉ không lương từ 14 ngày trở lên": "Có" / "Không" (giá trị đang chọn chưa quan sát được vì bị cắt khung hình).

### 2.4 Chi tiết bảng lương (mẫu quan sát: "Bảng lương Kỳ 1 - Tháng 9/2026 - Hệ thống showroom", 52 nhân viên)

Thanh tiêu đề: tên bảng · icon bút "Chỉnh sửa" · nhãn trạng thái "Chưa khóa" · "Phân tích lương" (AI, bỏ qua) · "Chọn nhân viên" · "Nhập khẩu" · "Gửi phiếu lương" (dropdown "Qua ứng dụng" / "Qua email" / "Qua AMIS Chat") · "Trả lương" · "⋯" tooltip "Chức năng khác" · icon "Phản hồi".

Menu "Chức năng khác" (thứ tự nguyên văn): "Tạm ứng" · "Tổng hợp lương" · "Phân bổ lương" · "Tạo bảng thuế" · "Tham chiếu" · "Gửi duyệt bảng lương" · "Kiểm tra sai lệch" · "In bảng lương" · "In phiếu lương" · "Sao lưu và phục hồi" · "Cập nhật" · "Xóa".

Khung "Tóm tắt bảng lương" (AI sinh, đọc để lấy loại cảnh báo): tổng thực lĩnh, mức cao nhất / thấp nhất / trung bình, số người có "Lương kỳ này < 0", "Thực lĩnh < 0", và thành phần gặp "lỗi tính toán #DIV/0!" kèm mã thành phần (ví dụ `TY_LE_HOAN_THANH_DOANH_SO`, `LUONG_NGAY_CONG_CONG_CHUAN_THEO_THANG`, `LUONG_LAM_THEM_KCT`, `LUONG_LAM_THEM_CHIU_THUE`).

Bộ lọc dòng: tìm kiếm · "Trạng thái: Tất cả / Chưa gửi phiếu lương / Đã xác nhận / Chưa xác nhận / Không cần xác nhận" · "Tất cả đơn vị" · icon lọc · icon "Xuất khẩu" · icon toàn màn hình · icon "Thiết lập" mở panel "Tùy chỉnh" ("Gom nhóm bản ghi": "Không" / "Một cấp" / "Hai cấp"; "Cột hiển thị" có tìm kiếm và checkbox từng cột; nút "Cấu hình bảng", "Lưu").

Toàn bộ cột theo thứ tự trên bảng (nhóm cha in đậm, cột con liệt kê sau dấu hai chấm):

1. "STT" · "Mã nhân viên" · "Họ và tên" · "Đơn vị công tác"
2. "Tổng giờ làm thêm hưởng lương" · "Doanh số thực tế" · "Doanh số mục tiêu" · "Tỷ lệ hoàn thành doanh số" · "Lương cơ bản" · "Lương đóng BH" · "Tổng công hưởng lương"
3. **"Các khoản thu nhập"**: "Lương ngày công" · "Lương doanh số" · "Lương làm thêm giờ (không chịu thuế)" · "Lương làm thêm giờ (chịu thuế)" · "Phụ cấp đi lại" · "Phụ cấp trách nhiệm" · "Phụ cấp điện thoại" · "Khen thưởng nhân viên" · "Thưởng KPI" · "Thưởng lễ"
4. **"Các khoản khấu trừ"**: "Phạt đi muộn" · "Phạt vi phạm quy trình" · "Công đoàn phí" · "BHTN" · "BHYT" · "BHXH"
5. **"Thuế TNCN"**: "Số người phụ thuộc" · "Giảm trừ gia cảnh" · "Thu nhập chịu thuế" · "Thu nhập tính thuế" · "Thuế TNCN"
6. **"Công ty đóng"**: "BHXH" · "BHYT" · "BHTN" · "KPCĐ (Công ty đóng)"
7. "Tổng thu nhập" · "Tổng khấu trừ" · "Lương kỳ này" · "Tạm ứng" · "Thực lĩnh" · "Ghi chú"
8. **"Xác nhận lương"**: "Hình thức gửi phiếu lương" · "Trạng thái xác nhận" · "Thắc mắc phiếu lương"

Dòng cuối "Tổng cộng" cộng theo từng cột số. Bảng "Kỳ 1 - Tháng 1/2025" (mẫu khác) có thêm cột "Điểm đánh giá mục tiêu", "Điểm đánh giá năng lực" và hai tab nguồn "Kỳ đánh giá tháng 1/2025 - Cô… (73)", "Kỳ đánh giá quý 1/2025 - Côn… (73)" — chứng tỏ tập cột do mẫu bảng lương quyết định, mỗi mẫu một bộ cột.

Cột nào từ dữ liệu, cột nào là công thức — quan sát được qua popover khi bấm vào ô:

- Ô "Lương cơ bản": popover "01/09/2024 - 30/09/2024 : 9.000.000" và nút "Xem lịch sử lương" → lấy từ lịch sử lương của hồ sơ nhân viên (demo lấy nhầm năm 2024).
- Ô "Tỷ lệ hoàn thành doanh số": popover giá trị đầy đủ "105,00843" và nút "Xem bảng doanh số" → công thức từ hai cột doanh số, nhưng popover chỉ dẫn về nguồn, không hiện công thức.
- "Tổng công hưởng lương" và giờ làm thêm: lấy từ tab "Chấm công" (bảng chấm công tổng hợp). "Số người phụ thuộc", "Lương đóng BH": từ hồ sơ. Các ô còn lại (lương ngày công, bảo hiểm, thuế, tổng) là công thức theo mẫu; công thức cụ thể nằm ở "Mẫu bảng lương" / "Thành phần lương", không hiện tại ô.
- Không có chỗ xem công thức hay giải thích từng ô ngay trên bảng lương — chưa quan sát được.

Chỉnh tay giá trị ô:

- Bấm ô → ô được chọn, hiện hai icon: "Sao chép dữ liệu cho các dòng dưới" và "Ghi chú".
- Hover dòng → icon bút chì: cả dòng chuyển thành ô nhập (kể cả cột công thức như "Tỷ lệ hoàn thành doanh số" bị xoá trắng để nhập), cuối dòng có nút lưu (xanh) và huỷ (đỏ). Tức MISA cho ghi đè mọi ô bằng tay. Icon thùng rác cạnh đó xoá nhân viên khỏi bảng.
- "Nhập khẩu" cho phép nạp giá trị từ file (chỉ đọc tên nút).

Tab con dưới bảng: "Bảng lương (52)" · "Chấm công (88)" · "Doanh số (103)".

- Tab "Chấm công" nhúng nguyên "Bảng chấm công tổng hợp 01/09/2026 - 30/09/2026 - Công ty Cổ phần Ô tô, xe máy" (trạng thái "Chưa khóa"; cột "STT", "Mã nhân viên", "Họ và tên", "Thời gian", "Tính chất lao động", "Đơn vị công tác", "Số công chuẩn", "Công ngày thường", "Công ngày nghỉ", "Công ngày lễ", …). 88 người vì bảng chấm công là toàn công ty, bảng lương chỉ lấy 52 người thuộc đơn vị áp dụng.
- Tab "Doanh số" nhúng "Bảng tổng hợp doanh số tháng 9/2024 - Khối hỗ trợ vận hành; Hệ thống showroom - Nhân viên kinh doanh" (nội dung không tải kịp khi khảo sát).

Popup "Tham chiếu" ("Danh sách mẫu bảng lương và các bảng dữ liệu tham chiếu đến bảng lương này"):

| Loại | Tên bảng |
|---|---|
| "Mẫu bảng lương" | "Mẫu bảng lương Hệ thống showroom - Bán hàng" |
| "Tổng hợp lương" | "Bảng tổng hợp lương Tháng 9/2026 - Công ty Cổ phần Ô tô, xe máy" |
| "Thuế" | "Bảng thuế tháng 9/2026 - Công ty Cổ phần Ô tô, xe máy" |
| "Phân bổ lương" | "Bảng phân bổ lương tháng 09/2026 - Công ty Cổ phần Ô tô, xe máy" |
| "Chấm công" | "Bảng chấm công tổng hợp 01/09/2026 - 30/09/2026 - Công ty Cổ phần Ô tô, xe máy" |
| "Doanh số" | "Bảng tổng hợp doanh số tháng 9/2026 - Khối hỗ trợ vận hành; Hệ thống showroom - Nhân viên kinh doanh" |

Popup "Kiểm tra sai lệch dữ liệu": "Có 13 nhân viên sai lệch số liệu tiền lương so với kết quả tính toán của chương trình". Mỗi người hai dòng: "Giá trị hiện tại" (đen) và "Giá trị chương trình tính" (xanh); chỉ hiện các cột có lệch ("Lương cơ bản", "Lương đóng BH", "Lương ngày công (công chuẩn theo tháng)", "Thưởng lễ", "Công đoàn phí", "BHTN", "BHYT", "BHXH", "Thu nhập chịu thuế", "Thu nhập tính thuế", "Thuế TNCN", bốn khoản "(Công ty đóng)", "Tổng thu nhập", "Tổng khấu trừ", "Lương kỳ này", "Thực lĩnh"). Nút "Xuất khẩu", "Xử lý sai lệch" (không bấm), "Đóng". Đây là bằng chứng bảng lương là ảnh chụp: giá trị trên bảng có thể khác giá trị công thức tính lại từ nguồn hiện tại.

Popup "Sao lưu và phục hồi": "Không có bản sao lưu"; nút "Sao lưu dữ liệu" (không bấm); lọc "Tất cả thời gian"; ghi chú "Mỗi bản sao lưu chỉ được lưu trữ tối đa trong 7 ngày".

Popup "Chọn nhân viên" ("Chọn nhân viên trong bảng lương kì này"): danh sách 39 người chưa nằm trong bảng, cột "Mã nhân viên", "Họ và tên", "Vị trí công việc", "Đơn vị công tác", "Email"; "Hủy bỏ" / "Đồng ý". Dùng để thêm người vào bảng đã lập (ví dụ người vào giữa kỳ).

Bảng ở trạng thái "Đã khóa" ("Bảng lương Kỳ 1 - Tháng 1/2025 - Khối hỗ trợ vận hành; Xưởng sửa chữa và bảo trì"): "Chọn nhân viên" và "Nhập khẩu" mờ; trong menu, "Sao lưu và phục hồi", "Cập nhật", "Xóa" mờ. Vẫn bật: "Gửi phiếu lương", "Trả lương", "Tạm ứng", "Tổng hợp lương", "Phân bổ lương", "Tạo bảng thuế", "Tham chiếu", "Gửi duyệt bảng lương", "Kiểm tra sai lệch", "In bảng lương", "In phiếu lương". Nút chuyển "Chưa khóa" ↔ "Đã khóa" chưa quan sát được (không bấm nhãn trạng thái).

Bảng trạng thái quan sát được:

| Cấp | Trạng thái | Ghi chú |
|---|---|---|
| Bảng lương | "Chưa khóa" | Sửa được: thêm người, nhập khẩu, sửa ô, cập nhật, xoá |
| Bảng lương | "Đã khóa" | Khoá sửa dữ liệu; vẫn gửi phiếu lương, gửi duyệt, trả lương |
| Dòng nhân viên ("Trạng thái xác nhận") | "Chưa gửi phiếu lương" / "Chưa xác nhận" / "Đã xác nhận" / "Không cần xác nhận" | Ba giá trị sau chưa thấy trên dữ liệu, chỉ thấy trong bộ lọc |
| Dòng nhân viên ("Thắc mắc phiếu lương") | "Không thắc mắc" | Giá trị khác chưa quan sát được |
| Dòng nhân viên ("Hình thức gửi phiếu lương") | "_" (chưa gửi) | Có thể nhận "Qua ứng dụng" / "Qua email" / "Qua AMIS Chat" — suy từ dropdown |

Chưa quan sát được: trạng thái sau "Gửi duyệt bảng lương" (chờ duyệt / đã duyệt / từ chối), điều kiện để "Trả lương" mở, và có mở lại bảng sau duyệt hay không.

### 2.5 Tạm ứng

Danh sách: "Tên bảng tạm ứng" · "Thời gian" · "Đơn vị áp dụng" · "Vị trí áp dụng" · "Tạm ứng từ bảng lương" · "Diễn giải". Ví dụ: "Bảng tạm ứng tháng 06/2026" — "Tháng 06/2024" — "Công ty Cổ phần Ô tô, xe máy" — "Tất cả" — "Bảng lương Kỳ 1 - Tháng 6/2026 - Văn phòng kiểm soát chất lượng; Văn phòng sản xuất; Văn phòng phát…" — "_". Không có cột trạng thái.

Chi tiết bảng tạm ứng: "STT" · "Mã nhân viên" · "Họ và tên" · "Đơn vị công tác" · "Lý do tạm ứng" (demo: "Tạm ứng lý do cá nhân") · "Số tiền" (5.000.000,00 mỗi người, "Tổng cộng" 40.000.000). Thanh công cụ "Chọn nhân viên", "Nhập khẩu", menu "⋯": "Tham chiếu" · "Nhân bản" · "Xóa"; hover dòng có bút chì / thùng rác.

Popup "Thêm bảng tạm ứng": "Thời gian" (năm + "Tháng 9") · "Đơn vị áp dụng" (bắt buộc) · "Vị trí áp dụng" · "Nhân viên áp dụng": "Tất cả nhân viên" / "Nhân viên được chọn" · "Tên bảng tạm ứng" (bắt buộc, tự sinh "Bảng tạm ứng tháng 9/2026 - Công ty Cổ phần Ô tô, xe máy") · "Diễn giải". "Hủy bỏ" / "Lưu".

"Chứng từ tạm ứng": trang "Danh sách chứng từ tạm ứng lương", demo báo "Chưa có dữ liệu chứng từ tạm ứng nào được chuyển từ ứng dụng AMIS Kế toán".

Cách khấu trừ vào bảng lương: bảng lương có cột "Tạm ứng" và "Thực lĩnh" = "Lương kỳ này" − "Tạm ứng" (khớp số trên demo, tạm ứng bằng 0). "Tạm ứng" là một loại "Dữ liệu tính lương" gắn vào bảng lương lúc "Thêm" (hoặc mục "Tạm ứng" trong menu bảng lương), nên bảng tạm ứng của tháng nào được nạp vào bảng lương của tháng đó; cột "Tạm ứng từ bảng lương" ghi lại bảng lương đã nhận khấu trừ. Quy tắc tự động chọn kỳ khấu trừ (ví dụ trừ vào kỳ 2 của cùng tháng) chưa quan sát được.

### 2.6 Tổng hợp lương

Danh sách "Bảng tổng hợp lương": "Ngày tổng hợp" · "Tên bảng tổng hợp" · "Kỳ lương" · "Đơn vị áp dụng" · "Vị trí áp dụng". Demo có 12 bảng "Bảng tổng hợp lương Tháng 1…12/2024 - Công ty Cổ phần Ô tô, xe máy", đều "Ngày tổng hợp" 25/12/2024.

Chi tiết: bảng dạng cây theo "Đơn vị công tác" (Công ty → "Operation Support Block", "Showroom System", "Repair and Maintenance Workshop"), mỗi dòng là tổng của đơn vị. Nhóm cột: "Các khoản thu nhập" ("Khen thưởng nhân viên", "Lương doanh số", "Lương làm thêm giờ (chịu thuế)", "Lương làm thêm giờ (không chịu thuế)", "Lương ngày công", "Phụ cấp đi lại", "Phụ cấp điện thoại", "Phụ cấp trách nhiệm", "Thưởng KPI", "Thưởng lễ") · "Các khoản khấu trừ" ("BHTN", "BHXH", "BHYT", "Công đoàn phí", "Phạt đi muộn", "Phạt vi phạm quy trình", "Thuế TNCN") · "Công ty đóng" ("BHTN", "BHXH", "BHYT", "KPCĐ (Công ty đóng)") · "Tổng thu nhập" · "Tổng khấu trừ" · "Lương kỳ này" · "Tạm ứng" · "Thực lĩnh". Thanh công cụ: "Cập nhật" (tính lại từ các bảng lương nguồn — không bấm), menu "⋯": "Tham chiếu" · "Xóa"; icon "Xuất khẩu", toàn màn hình, thiết lập cột.

Popup "Thêm bảng tổng hợp lương": "Kỳ lương" (bắt buộc, "09/2026") · "Bảng lương" (bắt buộc; tự liệt kê các bảng lương chi tiết cùng kỳ, nút "Thêm bảng lương") · "Đơn vị" · "Vị trí" · "Tên bảng tổng hợp" (bắt buộc, tự sinh) · "Ngày tổng hợp" (mặc định hôm nay). "Hủy bỏ" / "Lưu".

Dùng cho ai: kế toán và ban lãnh đạo xem tổng chi phí lương theo đơn vị của một kỳ, làm đầu vào cho "Phân bổ lương" và hạch toán. Cần phân biệt hai khái niệm trùng chữ:

- "Bảng tổng hợp lương" (màn Tổng hợp lương): gộp **theo đơn vị**, không có dòng nhân viên.
- "Bảng lương tổng hợp" (loại bảng lương): gộp **theo nhân viên** nhiều kỳ trong tháng để tính thuế và bảo hiểm cả tháng.

## 3. Luồng nghiệp vụ và điểm nối

### 3.1 Luồng chuẩn trên MISA

1. Chốt dữ liệu nguồn ở "Dữ liệu tính lương": bảng chấm công tổng hợp theo tháng (có trạng thái "Chưa khóa" riêng), bảng doanh số, KPI, sản phẩm, thu nhập khác, khấu trừ khác, tạm ứng. Mỗi bảng nguồn gắn với một tháng và một tập đơn vị.
2. "Thêm" bảng lương: chọn kỳ lương, đơn vị / vị trí / tính chất lao động, nạp các bảng nguồn ("Dữ liệu tính lương"). Mẫu bảng lương được gắn theo đơn vị / vị trí; mẫu quyết định bộ cột và công thức. Bảng lương được sinh với một dòng cho mỗi nhân viên thuộc phạm vi.
3. Tính: giá trị mỗi ô được tính ngay lúc lập và **lưu thành ảnh chụp**. Nguồn thay đổi sau đó không tự chảy vào bảng; người làm lương dùng "Cập nhật" để lấy lại, hoặc "Kiểm tra sai lệch" để so "Giá trị hiện tại" với "Giá trị chương trình tính" và "Xử lý sai lệch" theo từng người.
4. Hiệu chỉnh: "Chọn nhân viên" thêm người vào bảng, "Nhập khẩu" nạp giá trị, sửa tay từng dòng, "Ghi chú" từng ô, "Sao chép dữ liệu cho các dòng dưới". Khung "Tóm tắt bảng lương" cảnh báo giá trị âm và lỗi "#DIV/0!".
5. Xác nhận lương: "Gửi phiếu lương" qua ứng dụng / email / AMIS Chat; từng dòng chuyển "Chưa gửi phiếu lương" → "Chưa xác nhận" → "Đã xác nhận" (hoặc "Không cần xác nhận"); nhân viên có thể thắc mắc, tập trung ở ô "Phản hồi phiếu lương" trên Tổng quan. "In phiếu lương" là bản giấy.
6. "Gửi duyệt bảng lương" (song song với xác nhận lương theo sơ đồ MISA). Trạng thái sau gửi duyệt chưa quan sát được trên demo.
7. Khoá: bảng chuyển "Đã khóa" — không thêm người, không nhập khẩu, không cập nhật, không xoá; vẫn gửi phiếu lương, gửi duyệt, in, trả lương.
8. "Tạo bảng thuế" từ bảng lương → nhóm Thuế TNCN; "Tổng hợp lương" → bảng tổng hợp theo đơn vị; "Phân bổ lương" (ngoài phạm vi); "Trả lương" → nhóm Chi trả (bảng chi trả có tên dạng "Bảng chi trả lương Kỳ 1 - tháng 01/2024 lần 1 - Hệ thống showroom", tức một bảng lương trả được nhiều lần).
9. Nhiều kỳ trong tháng: lập bảng lương chi tiết cho từng kỳ ("Kỳ 1", "Kỳ 2"), cuối tháng lập "Bảng lương tổng hợp" gộp các bảng chi tiết để tính thuế và bảo hiểm cả tháng. Quy tắc "Quản lý 2 bảng lương khác nhau trong cùng 1 tháng" bật để cho phép việc này.

### 3.2 Tính lại và điều chỉnh

- Sửa dữ liệu chấm công sau khi lập bảng lương: bảng lương không đổi. Người làm lương phải "Cập nhật" hoặc chạy "Kiểm tra sai lệch" rồi "Xử lý sai lệch". Trên demo có 13 người lệch, chứng tỏ MISA chấp nhận tình trạng bảng lương khác nguồn cho đến khi người dùng chủ động xử lý.
- "Sao lưu và phục hồi" cho phép chụp bản bảng lương trước khi cập nhật hàng loạt, giữ tối đa 7 ngày.
- Sau khi "Đã khóa": không sửa tại chỗ. Cách xử lý sai lệch sau khoá (mở khoá lại hay điều chỉnh sang kỳ sau) chưa quan sát được; nút mở khoá không bấm.
- Người vào / nghỉ giữa kỳ: không thấy quy tắc riêng trên màn Tính lương; số công đi qua "Tổng công hưởng lương" từ bảng chấm công, người mới thêm bằng "Chọn nhân viên". Xử lý bảo hiểm cho người nghỉ không lương từ 14 ngày là một quy tắc bật/tắt.
- Người thuộc hai đơn vị trong tháng: quy tắc "Gộp chung trên 1 bảng lương" hoặc "Tách lương riêng từng đơn vị" với cách chia từng nhóm khoản (theo công, cố định, bảo hiểm, thuế) — xem 2.3.
- Tạm ứng: lập bảng tạm ứng theo tháng và tập nhân viên, nạp vào bảng lương như một nguồn, trừ ở cột "Tạm ứng" trước khi ra "Thực lĩnh".

### 3.3 Điểm nối quan sát được

| Từ | Đến | Cơ chế |
|---|---|---|
| Bảng chấm công tổng hợp (tháng) | Bảng lương | Chọn làm "Dữ liệu tính lương"; nhúng thành tab con; cột "Tổng công hưởng lương", giờ làm thêm |
| Doanh số / KPI / Sản phẩm / Thu nhập khác / Khấu trừ khác | Bảng lương | Cùng cơ chế; mỗi nguồn một tab con và một nhóm cột |
| Hồ sơ nhân viên (lịch sử lương, người phụ thuộc, lương đóng BH) | Bảng lương | Ô có popover "Xem lịch sử lương" |
| Mẫu bảng lương | Bảng lương | Quyết định bộ cột và công thức; xem trong "Tham chiếu" |
| Bảng tạm ứng | Bảng lương | Nguồn "Tạm ứng", cột "Tạm ứng" trừ vào "Thực lĩnh" |
| Bảng lương chi tiết (nhiều kỳ) | Bảng lương tổng hợp | Trường "Tổng hợp từ" |
| Bảng lương | Bảng thuế | Menu "Tạo bảng thuế"; hiện trong "Tham chiếu" |
| Bảng lương | Bảng tổng hợp lương (theo đơn vị) | Menu "Tổng hợp lương" / popup "Thêm" ở màn Tổng hợp lương; "Cập nhật" tính lại |
| Bảng lương | Bảng chi trả | Nút "Trả lương"; một bảng lương có thể trả nhiều lần |
| Bảng lương | Nhân viên | "Gửi phiếu lương" qua ứng dụng / email / AMIS Chat; phản hồi về Tổng quan |

## 4. Đối chiếu Connext

Căn cứ: quyết định PO 09/09/2026 (tài liệu hiện trạng §7): kỳ lương = kỳ công tháng đã khoá; bảng lương đã duyệt bất biến, sai lệch thành dòng điều chỉnh kỳ kế tiếp mang ngày gốc; tạm ứng đợt này chỉ là một cột; PM đẩy khối lượng + đơn giá đóng băng, module lương giữ phép nhân và nhân hệ số OT; không tạo LOGIC riêng, công thức viết trong SRS.

### 4.1 Dùng lại

- **Bảng lương là ảnh chụp có tham chiếu nguồn rõ ràng.** MISA ghi lại đúng bảng nguồn nào đã nạp ("Tham chiếu") và tính giá trị một lần lúc lập. Connext làm giống: bảng lương tham chiếu đúng dòng chốt kỳ `timesheet_period_rows` của kỳ công đã khoá, ghi lại phiên bản chính sách (hệ số OT, mức đóng BHXH, biểu thuế) hiệu lực tại kỳ; đây là nền cho "bảng lương đã duyệt bất biến".
- **Truy vết từng ô.** Popover "Xem lịch sử lương" / "Xem bảng doanh số" đáp đúng khoảng trống "truy vết từng dòng" (§5.1 mục 1). Connext nên có ở mỗi ô: nguồn (dòng chốt kỳ, ca nghiệm thu, hợp đồng, phụ cấp) và tham số đã dùng.
- **Cảnh báo hợp lệ trước khi gửi.** Không cần AI, nhưng nên có kiểm tra cứng: "Lương kỳ này < 0", "Thực lĩnh < 0", công thức lỗi, người thiếu hợp đồng hiệu lực, người có công nhưng không có trong bảng.
- **Trạng thái xác nhận cấp dòng và phiếu lương gửi qua ứng dụng / email.** Bộ giá trị "Chưa gửi phiếu lương / Chưa xác nhận / Đã xác nhận / Không cần xác nhận" và cột "Thắc mắc phiếu lương" dùng lại được gần nguyên; kênh AMIS Chat bỏ.
- **Cột "Tạm ứng" trừ trước "Thực lĩnh".** Khớp quyết định PO #2; bảng tạm ứng riêng theo tháng + tập nhân viên là mô hình đơn giản để làm sau ở phần đơn từ.
- **Cờ "Không tính vào báo cáo".** Hữu ích cho bảng chạy thử và bảng điều chỉnh; giữ.
- **Khoá làm mờ nút sửa.** Hành vi "Đã khóa" của MISA (không thêm người, không nhập khẩu, không cập nhật, không xoá; vẫn in, gửi phiếu, trả lương) là hình mẫu cho trạng thái "Đã duyệt" của Connext.
- **"Chọn nhân viên" để thêm người vào bảng đã lập** — cần cho người vào giữa kỳ; nhưng Connext nên sinh tự động từ dòng chốt kỳ và chỉ dùng thêm tay như ngoại lệ có lý do.

### 4.2 Cải tiến

- **Không cho ghi đè ô công thức.** MISA cho sửa tay mọi ô rồi phát hiện lệch bằng "Kiểm tra sai lệch"; hệ quả là 13/52 người trên demo lệch khỏi công thức mà không ai biết lý do. Connext: chỉ cho nhập ở "khoản cộng / trừ thủ công theo kỳ" (thưởng, phạt, truy thu, hoàn trả — PO #1) có lý do và người nhập; các ô công thức chỉ đọc. Nhu cầu "sửa tay" của người làm lương được chuyển thành một dòng điều chỉnh có vết.
- **Hiện công thức và tham số tại ô.** MISA chỉ dẫn về nguồn, không hiện công thức. Vì Connext "giữ phép nhân" (khối lượng × đơn giá đóng băng, giờ OT thô × hệ số), mỗi ô tiền cần hiện được biểu thức và giá trị từng vế; đây là điểm khác biệt trực tiếp với MISA cho ngách nông trường, nơi tổ trưởng và công nhân hay chất vấn số tiền theo ca.
- **Vòng đời trạng thái rõ ở cấp bảng.** MISA chỉ có "Chưa khóa" / "Đã khóa", còn gửi duyệt nằm trong menu và trạng thái sau đó không lộ ra danh sách. Connext định nghĩa vòng đời tường minh (4.4) và gắn quyền theo từng bước.
- **Không cần tầng "Bảng lương tổng hợp" gộp kỳ.** Vì một kỳ lương = một kỳ công tháng (PO #5), Connext chỉ có một bảng lương mỗi tháng cho mỗi tập nhân sự; thuế và bảo hiểm tính ngay trong bảng đó. Nếu sau này cần trả hai lần trong tháng, giải bằng "nhiều lần chi trả trên một bảng lương" như bảng chi trả của MISA ("lần 1", "lần 2"), không tách kỳ lương.
- **Sai lệch nguồn sau khi lập đi thành dòng điều chỉnh, không "Cập nhật" tại chỗ.** MISA để người dùng "Cập nhật" hoặc "Xử lý sai lệch" trên chính bảng. Connext: khi bảng còn "Nháp", cho tính lại toàn bộ từ nguồn (không sửa từng ô); khi đã duyệt, `period_supplements` của ATT thành dòng điều chỉnh ở kỳ kế tiếp mang ngày gốc (PO #5). Có thể giữ một màn "So sánh với nguồn hiện tại" chỉ đọc, giống "Kiểm tra sai lệch", để người làm lương thấy chênh lệch trước khi quyết định.
- **Nguồn lương nông trường.** MISA có loại nguồn "Sản phẩm" (sản lượng) nhưng tiền vẫn tính bằng công thức trong mẫu, không có đơn giá đóng băng theo ca. Connext nhận từ PM "khối lượng + đơn giá đóng băng" theo ca đã nghiệm thu, cộng dồn theo người × kỳ ngay trong module lương (đáp khoảng trống §5.2 mục 18). Khoán tập thể chia theo tổ vẫn là câu hỏi mở.
- **Người thuộc hai đơn vị trong tháng.** Quy tắc gộp / tách của MISA rất chi tiết vì phục vụ phân bổ chi phí. Giai đoạn đầu Connext chọn "Gộp chung trên 1 bảng lương" và ghi đơn vị tại ngày cuối kỳ; tách theo đội / nông trường để khi làm phân bổ chi phí.
- **Vào / nghỉ giữa kỳ.** MISA dựa hoàn toàn vào số công từ chấm công; Connext làm giống nhưng thêm kiểm tra: hợp đồng hiệu lực trong kỳ, ngày vào / ngày nghỉ, số ngày tính bảo hiểm (quy tắc "nghỉ không lương từ 14 ngày trở lên" của MISA là gợi ý cho một tham số chính sách BHXH).

### 4.3 Bỏ qua

- "Phân bổ lương", "Ngân sách lương", "Bảng tổng hợp lương" theo đơn vị (giai đoạn đầu chỉ cần xuất Excel và tổng cộng theo đơn vị ngay trên bảng lương).
- "Bảng lương tổng hợp" gộp nhiều kỳ; quy tắc "Quản lý 2 bảng lương khác nhau trong cùng 1 tháng".
- Nguồn "Doanh số", "KPI", kỳ đánh giá; "Phân tích lương" AI; "Tóm tắt bảng lương" AI.
- "Chứng từ tạm ứng" từ AMIS Kế toán; "Nhân bản" bảng tạm ứng.
- "Sao lưu và phục hồi" 7 ngày — thay bằng lịch sử thay đổi có vết.
- Gửi phiếu lương qua AMIS Chat; "Gom nhóm bản ghi" hai cấp trên bảng.

### 4.4 Gợi ý vòng đời trạng thái bảng lương cho Connext

| Trạng thái | Ai chuyển | Điều kiện vào | Được làm gì |
|---|---|---|---|
| Nháp | Người làm lương lập | Kỳ công tháng đã khoá; có dòng chốt kỳ cho tập nhân sự | Tính lại toàn bộ từ nguồn; nhập khoản cộng / trừ thủ công; thêm người ngoại lệ có lý do; xem so sánh với nguồn hiện tại |
| Đã tính | Hệ thống sau khi tính xong không lỗi | Không còn ô lỗi, không còn cảnh báo chặn | Gửi phiếu lương; nhân viên xác nhận / thắc mắc; sửa khoản thủ công thì quay về Nháp |
| Chờ duyệt | Người làm lương gửi duyệt | Đã tính; tuỳ chính sách: đủ xác nhận hoặc hết hạn xác nhận | Chỉ đọc; người duyệt xem, duyệt hoặc trả về |
| Trả về | Người duyệt | — | Về Nháp kèm lý do; giữ lịch sử |
| Đã duyệt | Người duyệt | — | Bất biến. Xuất bảng lương, bảng kê BHXH / thuế, phiếu lương; tạo bảng chi trả; sai lệch nguồn về sau thành dòng điều chỉnh ở kỳ kế tiếp mang ngày gốc |
| Đã chi trả | Kế toán / thủ quỹ | Đã duyệt; bảng chi trả hoàn tất (có thể nhiều lần) | Chỉ đọc; phiếu lương ghi trạng thái đã trả |

Ghi chú: "Đã khóa" của MISA tương ứng "Đã duyệt" của Connext; Connext không có bước "mở khoá" — mọi sửa sau duyệt là dòng điều chỉnh ở kỳ sau. Trạng thái xác nhận cấp dòng giữ như MISA và độc lập với trạng thái bảng.

## Điểm chưa quan sát được

- Cơ chế chọn / gắn mẫu bảng lương cho một bảng lương mới.
- Trạng thái và màn hình sau "Gửi duyệt bảng lương"; điều kiện mở "Trả lương"; cách mở khoá bảng "Đã khóa".
- Giá trị của "Trạng thái xác nhận" khác "Chưa gửi phiếu lương" trên dữ liệu thật; mẫu phiếu lương và nội dung gửi.
- Danh sách mẫu xuất khẩu (icon "Xuất khẩu" và "In bảng lương" / "In phiếu lương" không bấm).
- Quy tắc tự động chọn kỳ khấu trừ tạm ứng; quy tắc riêng cho người vào / nghỉ giữa kỳ.
- Nội dung tab "Doanh số" trong bảng lương (không tải kịp).
