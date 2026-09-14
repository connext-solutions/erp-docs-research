# MISA AMIS Tiền lương — Thuế TNCN và Chi trả (khảo sát 09/09/2026)

Khảo sát trực tiếp trên demo `demoamisapp.misa.vn`, tenant "Công ty Cổ phần Ô tô, xe máy", chế độ chỉ đọc. Nhãn cột, nút và trạng thái được ghi nguyên văn trong dấu nháy. Phần "Quyết toán thuế" bỏ qua theo quyết định PO.

> 📊 Sơ đồ liên kết thuế và chi trả: [diagrams/misa/tax-and-payment.flowchart.mmd](diagrams/misa/tax-and-payment.flowchart.mmd)

## 1. Danh mục màn hình

| Màn hình | Đường dẫn | Vai trò trong quy trình |
|---|---|---|
| Danh sách "Bảng thuế" | `/payroll/salary/tax` | Mỗi dòng là một bảng thuế theo tháng và đơn vị; nút "Thêm" |
| Chi tiết bảng thuế | `/payroll/salary/tax/{id}/{đơn vị}` (ví dụ `576/40286`) | Bảng theo nhân viên: thu nhập chịu thuế, giảm trừ, thu nhập tính thuế, thuế; đẩy sang AMIS Thuế TNCN |
| Danh sách "Chi trả" (Bảng chi trả) | `/payroll/payment` | Mỗi dòng là một đợt chi trả của một bảng lương; trạng thái thanh toán |
| Chi tiết bảng chi trả lương | `/payroll/payment/{id}/{đơn vị}` (ví dụ `2418/40315`) | Bảng theo nhân viên: số phải trả, số trả, tỷ lệ, nợ; nút thanh toán |
| Danh sách "Bảng tổng hợp chi trả" | `/payroll/payment/payment-summary` | Gom bảng chi trả theo đơn vị để chuyển kế toán |
| Chi tiết bảng tổng hợp chi trả | `/payroll/payment/payment-summary/{id}/{đơn vị}` | Cây đơn vị với một cột tổng chi trả; nút "Chuyển kế toán" |
| "Báo cáo" | `/payroll/report` | Danh mục báo cáo lương (không có mẫu kê khai thuế ở đây) |

Điểm cần lưu ý về vị trí: bảng thuế nằm trong nhóm sidebar "Thuế TNCN" nhưng đường dẫn vẫn thuộc nhánh `salary`; kê khai thuế không nằm trong AMIS Tiền lương mà được đẩy sang sản phẩm riêng "AMIS Thuế TNCN" qua nút "Chuyển sang AMIS Thuế TNCN".

## 2. Cấu trúc dữ liệu suy ra từ giao diện

### 2.1 Bảng thuế — danh sách

| Cột | Ghi nhận |
|---|---|
| "Tên bảng thuế" | Tự sinh theo mẫu "Bảng thuế tháng M/YYYY - {Đơn vị}" |
| "Kỳ thuế" | Tháng, ví dụ "Tháng 06/2025" |
| "Đơn vị áp dụng" | Một đơn vị (demo luôn là công ty gốc) |

Danh sách không có cột trạng thái. Trạng thái chỉ xuất hiện ở đầu trang chi tiết dưới dạng nhãn "Chưa chuyển" (nghĩa là chưa chuyển sang AMIS Thuế TNCN). Nhãn sau khi chuyển: chưa quan sát được. Demo có 13 bảng thuế (01/2024–12/2024 và 06/2025), mỗi tháng đúng một bảng.

### 2.2 Popup "Thêm bảng thuế"

| Trường | Bắt buộc | Ghi nhận |
|---|---|---|
| "Kỳ thuế" | Có | Chọn tháng/năm, mặc định tháng hiện tại |
| "Đơn vị áp dụng" | Có | Chọn nhiều đơn vị (dạng thẻ) |
| "Tên bảng thuế" | Có | Tự sinh, sửa được |
| "Sao chép từ bảng lương" | Ô tick | Khi tick, hiện thêm khối "Bảng lương" (bắt buộc) liệt kê các bảng lương được chọn, mỗi dòng có nút xóa, và liên kết "Chọn bảng lương" để thêm dòng |

Kết luận quan trọng: **một bảng thuế gom được nhiều bảng lương** cùng kỳ. Demo mặc định đưa sẵn hai bảng lương "Bảng lương Kỳ 1 - Tháng 9/2026 - Khối hỗ trợ vận hành; Xưởng sửa chữa và bảo trì" và "Bảng lương Kỳ 1 - Tháng 9/2026 - Hệ thống showroom". Bảng thuế không tự nhận diện mọi bảng lương trong tháng; người dùng chọn tay. Thoát popup khi đã nhập sẽ hiện hộp "Thoát và không lưu?" với hai lựa chọn "Ở lại" / "Thoát, không lưu".

### 2.3 Bảng thuế — chi tiết (bảng theo nhân viên)

Cột hiển thị mặc định, đúng thứ tự trên màn hình:

| # | Cột | Nhóm cột cha | Ghi nhận |
|---|---|---|---|
| 1 | "STT" | — | |
| 2 | "Mã nhân viên" | — | |
| 3 | "Họ và tên" | — | Click mở thẻ nhân viên, không mở chi tiết thuế |
| 4 | "Đơn vị công tác" | — | Phòng ban của nhân viên |
| 5 | "Mã số thuế" | — | Hiện "_" khi trống |
| 6 | "Thuế suất" | — | Hai giá trị thấy trên demo: "Theo biểu lũy tiến" và "10%" |
| 7 | "Khen thưởng nhân viên" | "Các khoản thu nhập chịu thuế" | Cột con động, mỗi cột là một thành phần lương được đánh dấu chịu thuế |
| 8 | "Lương ngày công" | "Các khoản thu nhập chịu thuế" | Như trên |
| 9 | "Tổng thu nhập" | — | |
| 10 | "Tổng thu nhập chịu thuế" | — | |
| 11 | "Số người phụ thuộc" | — | Số nguyên |
| 12 | "Giảm trừ gia cảnh" | "Các khoản giảm trừ" | Demo: 11.000.000 bản thân + 4.400.000 mỗi người phụ thuộc (ví dụ 3 người → 24.200.000) |
| 13 | "BHTN" | "Các khoản giảm trừ" | Phần người lao động đóng |
| 14 | "BHXH" | "Các khoản giảm trừ" | Như trên |
| 15 | "BHYT" | "Các khoản giảm trừ" | Như trên |
| 16 | "Tổng giảm trừ" | — | Tổng bốn cột giảm trừ |
| 17 | "Thu nhập quy đổi" | — | Cột dành cho lương NET quy đổi ra thu nhập tính thuế; demo toàn 0 |
| 18 | "Thu nhập tính thuế" | — | |
| 19 | "Thuế TNCN" | — | Số thuế phải khấu trừ |

Cột có trong "Tùy chỉnh" nhưng ẩn mặc định: "Vị trí công việc", "Email". Không có cột nào mang nhãn cư trú / không cư trú, cam kết 08/CK-TNCN, thu nhập miễn thuế hay thuế theo bậc; các phân biệt đó (nếu có) được thể hiện qua giá trị của cột "Thuế suất" ("10%" tương ứng khấu trừ tại nguồn cho lao động không ký hợp đồng hoặc hợp đồng dưới 3 tháng; thuế suất 20% cho không cư trú: chưa quan sát được).

Hàng "Tổng cộng" cố định ở chân bảng; bảng có phân trang "Số dòng/trang" 25, tổng 96 nhân viên. Bộ lọc cho phép lọc theo mọi cột số và chữ ở trên. "Gom nhóm bản ghi" có ba mức: "Không", "Một cấp", "Hai cấp".

Chỉnh sửa: mỗi dòng có icon sửa và xóa; sửa là sửa tại chỗ (các ô số của dòng biến thành ô nhập), xác nhận bằng icon lưu hoặc hủy bằng icon X đỏ. Cột "Thuế suất" không chuyển thành ô nhập khi sửa dòng.

Nút ở đầu trang chi tiết: "Chọn nhân viên" (thêm nhân viên chưa có trong bảng thuế; popup có cột "Mã nhân viên", "Họ và tên", "Vị trí công việc", "Đơn vị công tác", "Email"; nút "Hủy bỏ" / "Đồng ý"), "Nhập khẩu", "Chuyển sang AMIS Thuế TNCN", và menu "Chức năng khác" gồm "Tham chiếu", "Cập nhật vào bảng lương", "Cập nhật", "Xóa". Thanh công cụ: "Bộ lọc", "Xuất khẩu", phóng to, "Thiết lập" cột. Tên mẫu xuất (05/KK-TNCN, bảng kê…) chưa quan sát được vì nút "Xuất khẩu" tải tệp trực tiếp và không có menu chọn mẫu; danh mục "Báo cáo" cũng không có báo cáo thuế.

### 2.4 Bảng chi trả — danh sách

| Cột | Giá trị thấy trên demo |
|---|---|
| "Tên bảng chi trả" | "Bảng chi trả lương Kỳ 1 - tháng MM/YYYY lần n - {Đơn vị}" |
| "Kỳ chi trả" | "Lần 1", "Lần 2" |
| "Đơn vị áp dụng" | Một hoặc nhiều đơn vị, nối bằng ";" |
| "Vị trí áp dụng" | "Tất cả các vị trí trong đơn vị" |
| "Hình thức thanh toán" | "Chuyển khoản" (demo không có dòng "Tiền mặt") |
| "Trạng thái" | "Chưa thanh toán" (cam), "Đã thanh toán" (xanh) |

Demo có 24 bảng; tháng 09/2024 của một đơn vị có cả "lần 1" (Chưa thanh toán) và "lần 2" (Đã thanh toán) — chứng tỏ một bảng lương có thể chia nhiều đợt chi. Nút đầu trang: "Kết nối ngân hàng điện tử", "Thiết lập ban đầu" (bấm không mở gì trên demo — chưa quan sát được nội dung), "Thêm".

### 2.5 Popup "Thêm bảng chi trả lương"

| Trường | Bắt buộc | Ghi nhận |
|---|---|---|
| "Bảng lương" | Có | Chọn một bảng lương, kèm ô chọn tháng bên cạnh để lọc |
| "Đơn vị áp dụng" | Không | Mặc định "Tất cả đơn vị" |
| "Vị trí áp dụng" | Không | Mặc định "Tất cả các vị trí trong đơn vị" |
| "Nhân viên áp dụng" | — | Radio "Tất cả" / "Nhân viên được chọn" |
| "Tên bảng chi trả lương" | Có | Tự sinh |
| "Kỳ chi trả" | Có | Số lần (tự tăng) + ngày chi (mặc định ngày hiện tại) |
| "Trả lương theo" | — | Dropdown "Tỉ lệ" / "Số tiền"; kèm ô "100 %" khi chọn Tỉ lệ |
| "Hình thức thanh toán" | — | Mặc định "Tiền mặt"; giá trị khác thấy trong danh sách: "Chuyển khoản". Khi chọn Chuyển khoản, cây giao diện có thêm trường "Số tài khoản" (tài khoản nguồn của công ty; chưa quan sát trực tiếp) |

Kết luận: **một bảng chi trả bám một bảng lương**, chia đợt bằng "Kỳ chi trả" lần n và "Trả lương theo" tỉ lệ hoặc số tiền cố định. Cách chia "tạm ứng / cuối kỳ" của MISA chính là "lần 1 trả X %" rồi "lần 2 trả phần còn lại"; tạm ứng ngoài kỳ nằm ở màn "Tạm ứng" trong nhóm "Tính lương" (`/payroll/salary/salary-advance`, ngoài phạm vi khảo sát này).

### 2.6 Bảng chi trả — chi tiết (bảng theo nhân viên)

Cột hiển thị mặc định:

| # | Cột | Ghi nhận |
|---|---|---|
| 1 | "STT" | |
| 2 | "Mã nhân viên" | |
| 3 | "Họ và tên" | |
| 4 | "Đơn vị công tác" | |
| 5 | "Số phải trả đợt này" | Số thực nhận từ bảng lương nhân với tỉ lệ đợt |
| 6 | "Số trả" | Số thực chi trong đợt, sửa được từng dòng |
| 7 | "Tỷ lệ trả (%)" | 100,00 khi trả đủ; 0,00 khi số phải trả bằng 0 |
| 8 | "Số còn nợ đợt này" | Phải trả trừ số trả |
| 9 | "Trả nợ lương" | Số trả cho nợ các đợt trước |
| 10 | "Tổng chi trả" | Số trả cộng trả nợ lương |
| 11 | "Ghi chú" | |

Cột ẩn trong "Tùy chỉnh": "Vị trí công việc", "Trạng thái lao động", "Tính chất lao động", "Email", "Tên chủ thẻ", "Số tài khoản", "Mở tại ngân hàng", "Chi nhánh", "Mã ngân hàng". Như vậy thông tin ngân hàng của nhân viên có sẵn trong bảng chi trả nhưng ẩn mặc định. Hàng "Tổng cộng" hiện tổng "Số phải trả đợt này", "Số trả", "Tổng chi trả". Số tiền hiển thị hai chữ số thập phân (ví dụ 9.766.481,48).

Nút đầu trang chi tiết (giống nhau ở cả bảng "Chưa thanh toán" lẫn "Đã thanh toán"): nhãn trạng thái, "Chọn nhân viên", "Nhập khẩu", "Thanh toán lương", "Trả nợ lương", menu "Chức năng khác" gồm "Thanh toán lương", "Trả nợ lương", "Tham chiếu", "Tổng hợp chi trả", "Gửi duyệt bảng chi trả lương". Thanh công cụ: "Bộ lọc", "Xuất khẩu", phóng to, "Thiết lập" cột. Tên mẫu lệnh chi ngân hàng chưa quan sát được (nút "Xuất khẩu" tải tệp trực tiếp; "Kết nối ngân hàng điện tử" không mở vì là thao tác cấu hình).

### 2.7 Bảng tổng hợp chi trả

Danh sách: "Tên bảng tổng hợp", "Ngày tổng hợp", "Kỳ lương" (tháng), "Kỳ tổng hợp" ("Lần 1 - 25/12/2024"), "Đơn vị áp dụng", "Hình thức thanh toán". Mỗi bảng tổng hợp tương ứng đúng một bảng chi trả (demo 24 – 24).

Popup "Thêm bảng tổng hợp chi trả": "Bảng chi trả lương" (bắt buộc, kèm ô lọc tháng), "Đơn vị áp dụng", "Tên bảng tổng hợp" (tự sinh), "Kỳ tổng hợp" ("Lần 1" + ngày), "Hình thức thanh toán".

Chi tiết: bảng cây theo đơn vị với hai cột "Tên đơn vị" và "Tổng chi trả", mở rộng được từng cấp (ví dụ "Operation Support Block" 297.798.650 gồm "BO Block", "Sales & Marketing Department", "Service Department"). Nút: "Cập nhật", "Chuyển kế toán" (có chấm đỏ cảnh báo), "Xuất khẩu", in. Không có cột theo nhân viên — đây là bảng đầu ra cho kế toán hạch toán chi phí lương theo đơn vị, không phải để chi tiền.

### 2.8 Danh mục "Báo cáo"

Tám báo cáo: "Tổng hợp thu nhập nhân viên", "Thống kê lương theo thời gian", "Phân tích cơ cấu thu nhập", "Tổng hợp chi phí lương", "Tổng hợp chi trả lương", "Lịch sử lương của nhân viên", "Tổng hợp công nợ", "Tình hình thực hiện ngân sách lương". Có tab "Lịch gửi báo cáo định kỳ". Không có báo cáo thuế hay bảng kê BHXH.

## 3. Luồng nghiệp vụ và điểm nối

### 3.1 Bảng lương đã duyệt → bảng thuế → kê khai

1. Người làm lương tạo bảng thuế theo tháng và đơn vị, tick "Sao chép từ bảng lương" rồi chọn một hay nhiều bảng lương của tháng đó (các bảng lương của nhiều khối / kỳ 1, kỳ 2 gộp vào một bảng thuế tháng).
2. Bảng thuế lấy các thành phần lương chịu thuế (mỗi thành phần một cột con dưới "Các khoản thu nhập chịu thuế"), số người phụ thuộc và bảo hiểm người lao động, tính "Tổng giảm trừ", "Thu nhập tính thuế", "Thuế TNCN" theo "Thuế suất" của từng người ("Theo biểu lũy tiến" hoặc "10%").
3. Người dùng có thể "Chọn nhân viên" để thêm người chưa có trong bảng lương (ví dụ người nhận thu nhập ngoài bảng lương), "Nhập khẩu" dữ liệu hoặc sửa tại chỗ từng dòng.
4. "Cập nhật vào bảng lương": số thuế tính ở bảng thuế được đẩy ngược về cột thuế của bảng lương — đây là điểm nối hai chiều giữa bảng thuế và bảng lương. "Cập nhật" tính lại bảng thuế từ nguồn.
5. "Chuyển sang AMIS Thuế TNCN": bảng thuế đổi trạng thái từ "Chưa chuyển" và sản phẩm AMIS Thuế TNCN mới là nơi lập tờ khai 05/KK-TNCN, quyết toán và bảng kê. AMIS Tiền lương không tự xuất mẫu kê khai.

### 3.2 Bảng lương → bảng chi trả → ngân hàng

1. Từ một bảng lương, tạo "Bảng chi trả lương" chọn đợt ("Kỳ chi trả" lần n, ngày chi), phạm vi đơn vị / vị trí / nhân viên, "Trả lương theo" tỉ lệ hoặc số tiền, "Hình thức thanh toán" tiền mặt hoặc chuyển khoản.
2. Bảng chi trả sinh dòng cho từng nhân viên với "Số phải trả đợt này"; người dùng có thể sửa "Số trả" từng người, phần chưa trả thành "Số còn nợ đợt này".
3. "Gửi duyệt bảng chi trả lương" đưa bảng vào luồng duyệt (chi tiết luồng duyệt chưa quan sát được).
4. "Thanh toán lương" xác nhận chi; trạng thái bảng chuyển "Chưa thanh toán" → "Đã thanh toán". Với chuyển khoản, "Xuất khẩu" tạo tệp cho ngân hàng hoặc dùng "Kết nối ngân hàng điện tử" để chuyển thẳng (tên mẫu và ngân hàng hỗ trợ chưa quan sát được).
5. "Trả nợ lương" xử lý phần "Số còn nợ" của các đợt trước trong một bảng chi trả sau, cộng vào "Tổng chi trả".
6. "Tổng hợp chi trả" gom bảng chi trả thành bảng theo cây đơn vị rồi "Chuyển kế toán" để hạch toán.
7. Trạng thái "Đã thanh toán" có đổ ngược về bảng lương hay không: chưa quan sát được từ phía chi trả (cần đối chiếu ở màn bảng lương do nhóm khác khảo sát).

### 3.3 Điều chỉnh

- Bảng thuế và bảng chi trả đều cho sửa tại chỗ từng dòng và "Chọn nhân viên" thêm dòng; có "Cập nhật" để tính lại từ nguồn — nghĩa là chỉnh tay có thể bị ghi đè khi tính lại (cách MISA khóa chỉnh tay chưa quan sát được).
- Chi thiếu trong một đợt không sửa bảng lương mà thành "Số còn nợ đợt này" và được trả ở đợt sau qua "Trả nợ lương".
- Bảng thuế chỉ có một bản mỗi tháng trên demo; điều chỉnh thuế kỳ trước được xử lý bằng cách sửa dòng rồi "Cập nhật vào bảng lương" hoặc chuyển lại sang AMIS Thuế TNCN (chưa quan sát được luồng chuyển lần hai).

## 4. Đối chiếu với Connext

Căn cứ: quyết định PO ngày 09/09/2026 trong `output/rnd/payroll-current-state-2026-09-09.md` §7 — ba submodule PAY / SI / PIT, mỗi submodule một BRD; phạm vi có bảng kê BHXH / thuế tháng và xuất Excel đối chiếu MISA; bảng lương đã duyệt bất biến, bổ sung kỳ trước thành dòng điều chỉnh kỳ kế tiếp; tạm ứng làm sau nhưng bảng lương có cột tạm ứng.

### 4.1 Dùng lại

- Tách bảng thuế thành thực thể riêng theo tháng, lập từ **nhiều bảng lương đã duyệt** của cùng tháng; đúng với quyết định PIT là submodule riêng và với thực tế Connext có nhiều bảng lương (lương tháng, lương ca) trong một kỳ công.
- Cấu trúc cột bảng thuế của MISA (thu nhập chịu thuế theo thành phần → tổng chịu thuế → số người phụ thuộc → giảm trừ gia cảnh + BHXH/BHYT/BHTN → tổng giảm trừ → thu nhập tính thuế → thuế) là chuẩn để đối chiếu Excel với MISA; giữ nguyên thứ tự này trong bảng kê thuế tháng của Connext để người làm lương so cột được.
- Cột "Thuế suất" với giá trị "Theo biểu lũy tiến" / "10%" là cách gọn để phân biệt lao động ký hợp đồng và lao động khấu trừ tại nguồn; phù hợp câu hỏi mở "cách tính thuế cho Công nhật / Tự do".
- Mô hình chi trả: một bảng lương → nhiều đợt "Lần n" với "Trả lương theo" tỉ lệ hoặc số tiền, hai trạng thái "Chưa thanh toán" / "Đã thanh toán", và "Số còn nợ" chuyển sang đợt sau thay vì sửa bảng lương — khớp nguyên tắc bảng lương đã duyệt bất biến.
- Thông tin tài khoản ngân hàng ("Tên chủ thẻ", "Số tài khoản", "Mở tại ngân hàng", "Chi nhánh", "Mã ngân hàng") gắn vào dòng chi trả để xuất lệnh chi; Connext cần các trường này trong hồ sơ nhân sự (hiện PF.001 chưa có).

### 4.2 Cải tiến

- MISA tách "Bảng thuế" (theo nhân viên) và đẩy kê khai sang sản phẩm khác; Connext chỉ cần **một bảng kê thuế tháng** xuất Excel để kế toán nhập vào phần mềm khai thuế, không cần tái tạo AMIS Thuế TNCN. Ghi rõ trong BRD PIT rằng kê khai và quyết toán năm nằm ngoài hệ thống.
- MISA cho sửa tại chỗ từng ô của bảng thuế và có "Cập nhật" tính lại — dễ mất chỉnh tay. Connext nên khóa bảng kê thuế theo bảng lương đã duyệt, mọi chênh lệch là dòng điều chỉnh có lý do, đúng quyết định §7-5.
- MISA dùng cột "Thu nhập quy đổi" cho lương NET; Connext nếu không có lương NET thì bỏ cột này để bảng gọn.
- Trạng thái thanh toán của MISA ở cấp bảng, không có mốc thời gian / người xác nhận hiển thị ở danh sách; Connext nên ghi ngày chi thực tế và người xác nhận trên từng đợt, và cân nhắc trạng thái cấp dòng (nhân viên nào chưa nhận được do sai tài khoản).
- MISA có thêm tầng "Bảng tổng hợp chi trả" theo cây đơn vị chỉ để chuyển kế toán; Connext chưa có kế toán tích hợp nên gộp nhu cầu này thành một báo cáo tổng chi trả theo đơn vị / đợt, không cần thực thể riêng.
- "Vị trí áp dụng" và "Nhân viên áp dụng" khi lập bảng chi trả là tiện nhưng làm tăng số bảng; Connext chỉ cần phạm vi theo bảng lương và (tùy chọn) danh sách nhân viên loại trừ.

### 4.3 Bỏ qua

- "Kết nối ngân hàng điện tử" và chuyển lệnh chi trực tiếp: ngoài phạm vi; Connext xuất Excel theo mẫu ngân hàng là đủ đợt đầu.
- "Chuyển sang AMIS Thuế TNCN", "Chuyển kế toán": không có sản phẩm tương ứng.
- "Gửi duyệt bảng chi trả lương": Connext dùng luồng duyệt bảng lương làm cổng duyệt duy nhất; chi trả chỉ là ghi nhận đã chi.
- "Trả nợ lương" như một thao tác riêng: đợt đầu Connext ghi phần chưa trả thành dòng điều chỉnh kỳ sau (theo §7-5) thay vì cơ chế nợ lương riêng.
- Lịch gửi báo cáo định kỳ, gom nhóm bản ghi nhiều cấp.

### 4.4 Cột tối thiểu đề xuất cho bảng kê thuế tháng của Connext

| # | Cột | Ghi chú |
|---|---|---|
| 1 | Mã nhân viên | |
| 2 | Họ và tên | |
| 3 | Đơn vị | Phòng ban tại thời điểm chốt kỳ |
| 4 | Mã số thuế | Trống thì đánh dấu để HR bổ sung |
| 5 | Cách tính thuế | "Biểu lũy tiến" / "Khấu trừ 10%" (mở rộng "20% không cư trú" khi có căn cứ) |
| 6 | Tổng thu nhập | Tổng các khoản trả trong tháng, gồm cả khoản không chịu thuế |
| 7 | Thu nhập miễn thuế | Phần phụ cấp trong ngưỡng miễn (cần cờ chịu thuế ở ST.001) |
| 8 | Thu nhập chịu thuế | 6 − 7 |
| 9 | Số người phụ thuộc | Lấy từ hồ sơ, hiệu lực trong tháng |
| 10 | Giảm trừ bản thân | Theo tham số hiệu lực kỳ |
| 11 | Giảm trừ người phụ thuộc | 9 × mức hiệu lực |
| 12 | BHXH + BHYT + BHTN người lao động | Từ bảng kê BHXH cùng kỳ |
| 13 | Tổng giảm trừ | 10 + 11 + 12 |
| 14 | Thu nhập tính thuế | 8 − 13, không âm |
| 15 | Thuế TNCN phải khấu trừ | Theo cách tính ở cột 5 |
| 16 | Bảng lương nguồn | Để truy vết từng dòng về bảng lương đã duyệt |

Thứ tự cột 6–15 giữ tương ứng với MISA để đối chiếu Excel; cột 7 và 16 là phần Connext thêm.

### 4.5 Cột tối thiểu đề xuất cho bảng chi trả của Connext

| # | Cột | Ghi chú |
|---|---|---|
| 1 | Mã nhân viên | |
| 2 | Họ và tên | |
| 3 | Đơn vị | |
| 4 | Số tài khoản | Từ hồ sơ nhân sự |
| 5 | Ngân hàng | Tên ngân hàng + chi nhánh |
| 6 | Tên chủ tài khoản | Để đối chiếu khi lệnh chi bị trả về |
| 7 | Thực nhận theo bảng lương | Từ bảng lương đã duyệt, bất biến |
| 8 | Đã chi các đợt trước | Cộng dồn trong cùng kỳ |
| 9 | Số chi đợt này | Theo tỉ lệ hoặc số tiền của đợt, sửa được |
| 10 | Còn lại sau đợt | 7 − 8 − 9 |
| 11 | Hình thức | "Chuyển khoản" / "Tiền mặt" |
| 12 | Trạng thái dòng | "Chưa chi" / "Đã chi" / "Lỗi" kèm ghi chú |

Thông tin cấp bảng: bảng lương nguồn, đợt (lần n), ngày chi dự kiến, ngày chi thực tế, người xác nhận, tổng số tiền, tệp lệnh chi đã xuất.

## Chưa quan sát được

- Nhãn trạng thái bảng thuế sau khi đã chuyển sang AMIS Thuế TNCN; tên mẫu xuất của bảng thuế và bảng chi trả; nội dung "Thiết lập ban đầu" và "Kết nối ngân hàng điện tử"; trường "Số tài khoản" nguồn khi chọn "Chuyển khoản"; luồng "Gửi duyệt bảng chi trả lương"; cách phân biệt cá nhân không cư trú; việc trạng thái "Đã thanh toán" đổ ngược về bảng lương.
