# MISA AMIS Tiền lương — Tổng hợp hệ thống: từ đầu vào đến bảng lương

| | |
|---|---|
| **Ngày khảo sát** | 09/09/2026 |
| **Nguồn** | Demo `demoamisapp.misa.vn`, tenant "Công ty Cổ phần Ô tô, xe máy", phiên đăng nhập của PO, chỉ đọc. Năm tài liệu submodule bên dưới. |
| **Hai câu hỏi PO đặt** | (1) Luồng làm lương hoàn chỉnh của MISA cần những đầu vào gì, mỗi đầu vào nằm ở module nào. (2) MISA dùng các đầu vào đó để dựng bảng lương như thế nào. |
| **Phạm vi** | Chỉ nghiệp vụ tiền lương. Bỏ Ngân sách lương, Phân bổ lương, Quyết toán thuế, Báo cáo, AI, thông báo, phân quyền. |
| **Tài liệu submodule** | [Thiết lập + Nhân viên](Misa-Payroll-Setup-2026-09-09.md) · [Thành phần lương + Mẫu bảng lương](Misa-Salary-Components-And-Templates-2026-09-09.md) · [Dữ liệu tính lương](Misa-Salary-Data-Inputs-2026-09-09.md) · [Bảng lương, Tạm ứng, Tổng hợp](Misa-Payroll-Run-2026-09-09.md) · [Thuế TNCN + Chi trả](Misa-Tax-And-Payment-2026-09-09.md) |
| **Đối chiếu với** | [Hiện trạng docs Connext 09/09/2026](../rnd/payroll-current-state-2026-09-09.md) (§7 quyết định PO) |

> 📊 Sơ đồ liên kết giữa các submodule: [diagrams/misa/system-linkage.flowchart.mmd](diagrams/misa/system-linkage.flowchart.mmd)

## 1. Tóm tắt điều hành

- **MISA tách rõ hai tầng cấu hình và một tầng dữ liệu.** Tầng "biến" là danh mục *Thành phần lương* (mỗi biến biết nguồn dữ liệu, tính chất thu nhập / khấu trừ, cờ thuế, định mức và công thức). Tầng "chính sách" là *Mẫu bảng lương* (đối tượng áp dụng + danh sách cột + công thức ghi đè). Tầng dữ liệu là các *bảng dữ liệu tính lương theo kỳ* (chấm công, thu nhập khác, khấu trừ khác, sản phẩm, doanh số, KPI, tạm ứng), mỗi bảng có trạng thái khoá riêng.
- **Bảng lương là ảnh chụp.** Khi lập, MISA nạp các bảng nguồn đã chọn, đọc hồ sơ nhân viên tại kỳ, chạy công thức của mẫu và ghi giá trị vào từng ô. Nguồn đổi sau đó không tự chảy vào; người làm lương "Cập nhật" hoặc "Kiểm tra sai lệch". Mọi ô, kể cả ô công thức, đều ghi đè tay được.
- **Hồ sơ nhân viên là nguồn của mọi tham số theo người**: lương cơ bản, tỉ lệ hưởng lương, *lương đóng BH là trường riêng*, thuế suất theo người, người phụ thuộc theo tháng hiệu lực, tài khoản ngân hàng. Thiết lập cấp công ty chỉ là quy tắc mặc định để "ghi nhận nhanh vào hồ sơ".
- **Thuế và bảo hiểm được tính bằng công thức đóng của chương trình** (`=BHXH`, `=THUE_TNCN`) dựa trên hồ sơ và thông số mặc định; người dùng không mở được công thức. Giảm trừ gia cảnh lại là công thức mở trong thành phần lương (`11000000 + 4400000 × SO_NGUOI_PHU_THUOC`).
- **Sau bảng lương** có ba nhánh: phiếu lương gửi nhân viên xác nhận; bảng thuế tháng gom nhiều bảng lương rồi đẩy sang AMIS Thuế TNCN để kê khai; bảng chi trả bám một bảng lương, chia đợt "lần n", phần chi thiếu thành nợ trả ở đợt sau.
- **Đối chiếu Connext**: mô hình hai tầng biến – mẫu, cờ thuế trên biến, lương đóng BH là trường riêng, trạng thái xác nhận cấp dòng, bảng thuế gom nhiều bảng lương và chi trả nhiều đợt là những thứ nên dùng lại. Connext đã quyết định tốt hơn MISA ở ba chỗ: dòng chốt kỳ bất biến thay vì ghi đè tay, tham số pháp lý có hiệu lực theo thời gian, đơn giá đóng băng theo ca cho lương nghiệm thu.

## 2. Câu hỏi 1 — Luồng làm lương hoàn chỉnh: đầu vào nào, nằm ở module nào

Sơ đồ MISA công bố trên màn Tổng quan: **Khai báo danh mục thành phần lương → Tạo mẫu bảng lương → Khai báo dữ liệu tính lương → Lập bảng lương → Xác nhận lương / Gửi duyệt bảng lương → Chi trả**, với bảy thiết lập đứng trước bước một.

| # | Đầu vào | Module MISA sở hữu | Cách vào Tiền lương | Dùng ở bước nào | Tương ứng Connext |
|---|---|---|---|---|---|
| 1 | Danh sách nhân viên, đơn vị, vị trí, tính chất lao động, ngày vào / nghỉ | AMIS Nhân sự (Hệ thống) | Đồng bộ, nút "Lấy lại dữ liệu"; chọn người "Đang sử dụng" cho tiền lương | Lập bảng lương (phạm vi), thuế suất mặc định, điều kiện BH | PF.001, PT, PST.001 (STAFF / SEASONAL / OUTSOURCE) |
| 2 | Lịch sử lương theo ngày hiệu lực: lương cơ bản, tỉ lệ hưởng lương, lương đóng BH, NET / GROSS, bậc / hệ số, phụ cấp và khấu trừ gắn người | Hồ sơ nhân viên trong Tiền lương (sửa tại Tiền lương) | Nhập tay, nhập khẩu, hoặc "ghi nhận nhanh" từ thiết lập mặc định và chính sách phụ cấp | Biến loại "Thông tin nhân viên" | CT.005 `agreedSalary` / `baseSalary` + phụ cấp chốt lúc ký; **thiếu** lương đóng BH, tỉ lệ hưởng lương |
| 3 | Thuế suất theo người, giảm trừ bản thân, người phụ thuộc theo tháng hiệu lực, mã số thuế | Hồ sơ nhân viên, tab "Thuế TNCN" và "Thông tin gia đình" | Nhập tay; mặc định theo tính chất lao động | Bảng lương, bảng thuế | PF.001 `tax_code` (chuỗi); **thiếu** người phụ thuộc, phương pháp thuế |
| 4 | Tham gia BH, lương đóng BH, tỷ lệ theo người, tham gia công đoàn | Hồ sơ nhân viên, tab "Bảo hiểm - Công đoàn"; lịch sử tham gia từ AMIS BHXH (tuỳ chọn) | Nhập tay hoặc mặc định | Biến BHXH / BHYT / BHTN / CĐP | PF.001 `social_insurance_*` (chuỗi); **thiếu** cấu trúc |
| 5 | Tham số pháp lý: lương cơ sở, trần BHXH / BHYT, lương tối thiểu và trần BHTN theo đơn vị, tỷ lệ BH hai phía (Việt Nam / nước ngoài), biểu thuế luỹ tiến, bảng quy đổi NET, làm tròn, số kỳ lương / tháng | Tiền lương › Thiết lập › Thông số mặc định, Tùy chỉnh | Nhập tay; nút "cập nhật theo quy định nhà nước"; **một giá trị hiện hành, không có ngày hiệu lực** | Công thức đóng BH / thuế, chặn trần | Chưa có; PO đã quyết tham số có hiệu lực theo thời gian (SI, PIT) |
| 6 | Danh mục thành phần lương (118 mã đang dùng + 57 mã hệ thống): mã, loại (= nguồn), tính chất, cờ thuế, định mức, công thức, hiển thị phiếu lương | Tiền lương › Thành phần lương | Kích hoạt từ kho hệ thống hoặc tự thêm | Mọi bước | Chưa có; ST.001 chỉ là định mức tiền phụ cấp |
| 7 | Mẫu bảng lương: đối tượng (đơn vị / vị trí / nhân viên), cột, công thức ghi đè, mẫu rút gọn | Tiền lương › Mẫu bảng lương | Tự tạo hoặc "Thư viện mẫu" (6 mẫu lương thời gian) | Lập bảng lương | Chưa có |
| 8 | Bảng chấm công tổng hợp theo kỳ: công chuẩn, công theo loại ngày, 16 cột giờ làm thêm theo khung giờ × loại ngày × hưởng lương / nghỉ bù, phép, lễ, công tác, không lương, ăn ca, điều động, giờ OT chịu / không chịu thuế, đi muộn về sớm (lần, phút) | AMIS Chấm công (nguồn tạo) hoặc tự thêm + nhập khẩu | Xuất hiện sẵn theo tháng; sửa tay từng ô | Biến loại "Chấm công" | ATT.001 `timesheet_period_rows` — có công chuẩn, công đi làm, phép theo loại, lễ, không lương, vắng, 3 cột giờ OT thô; **thiếu** giờ đêm, nghỉ bù, đi muộn (phút), công tác, ăn ca |
| 9 | Thu nhập khác / Khấu trừ khác: một bảng = một tháng × một khoản (= một thành phần lương) × tập nhân viên | Tiền lương › Dữ liệu tính lương | Nhập tay, nhập khẩu 3 bước | Cột thu nhập / khấu trừ tương ứng | Chưa có; PO đã thêm "khoản cộng / trừ thủ công theo kỳ" |
| 10 | Sản phẩm (số lượng mục tiêu / thực tế theo sản phẩm), Doanh số, KPI (từ AMIS Đánh giá) | Dữ liệu tính lương | Nhập tay / nhập khẩu / đồng bộ | Công thức mẫu (không có đơn giá trong bảng) | PM: nghiệm thu ca + đơn giá đóng băng (TMB.004, LOGIC.TMB.001) — Connext mạnh hơn |
| 11 | Tạm ứng: bảng theo tháng × tập nhân viên, số tiền, lý do | Tiền lương › Tính lương › Tạm ứng; chứng từ từ AMIS Kế toán | Nhập tay; nạp vào bảng lương như một nguồn | Cột "Tạm ứng" trừ trước "Thực lĩnh" | PO: đợt này chỉ là cột; làm bảng tạm ứng sau ở phần đơn từ |

Nhận xét: MISA không có "hợp đồng dữ liệu" hình thức giữa chấm công và lương; bảng chấm công tổng hợp là **bản chụp có thể sửa tay**, và người làm lương chịu trách nhiệm chọn đúng bảng nguồn khi lập bảng lương. Connext đã có hợp đồng rõ hơn (RULE-ATT-09, RULE-ATT-11, `period_supplements`).

## 3. Câu hỏi 2 — MISA dựng bảng lương từ các đầu vào như thế nào

### 3.1 Sáu bước và cơ chế bên trong

| Bước | Cơ chế quan sát được | Điểm đáng chú ý |
|---|---|---|
| **1. Khai biến** (Thành phần lương) | Mỗi biến có *Loại* (Thông tin nhân viên · Chấm công · Doanh số · KPI · Sản phẩm · Lương · Thuế TNCN · Bảo hiểm - Công đoàn · Khác) — loại ngầm định nguồn dữ liệu; *Tính chất* Thu nhập (Chịu thuế / Miễn toàn phần / Miễn một phần + Định mức) hoặc Khấu trừ (cờ "Giảm trừ khi tính thuế"); *Giá trị* = công thức tự đặt, cộng tổng theo phạm vi tổ chức, hoặc công thức đóng của chương trình; *Hiển thị trên phiếu lương* Có / Không / Chỉ khi khác 0. | Không có trường "cách lấy giá trị" — nguồn suy từ loại. Không có cờ "tính vào lương đóng BH" trên biến; lương đóng BH là biến riêng từ hồ sơ. |
| **2. Ghép mẫu** (Mẫu bảng lương) | Chọn đối tượng (đơn vị, vị trí, nhân viên), kéo biến thành cột, đặt tên cột, gom nhóm, ẩn cột trung gian. **Công thức trong mẫu ghi đè công thức của biến** (cùng `LUONG_DOANH_SO` nhưng ngưỡng khác giữa danh mục và mẫu Showroom; `LUONG_LAM_THEM_CHIU_THUE` trống ở danh mục, chỉ có công thức trong mẫu). Năm dòng tổng bất biến: Tổng thu nhập, Tổng khấu trừ, Lương kỳ này, Tạm ứng, Thực lĩnh. | Mẫu **không** có kỳ lương, nguồn chấm công, làm tròn, hiệu lực theo thời gian. Hệ số OT bị "chôn" trong chuỗi công thức: `giờ × (lương cơ bản × tỉ lệ / công chuẩn / 8)` — người dùng tự nhân hệ số. |
| **3. Chốt dữ liệu kỳ** (Dữ liệu tính lương) | Mỗi bảng = kỳ × phạm vi (đơn vị → vị trí → nhân viên) × trạng thái Chưa khoá / Đã khoá; danh sách ghi "Nguồn tạo". Bảng chấm công tách sẵn những gì bảng lương cần nhân (công theo loại ngày, giờ OT theo khung, chịu / không chịu thuế, phút đi muộn). | Mọi ô số ghi đè được, kể cả "Tổng công hưởng lương"; không có khái niệm điều chỉnh kỳ trước. |
| **4. Lập và tính bảng lương** | Popup "Thêm": kỳ lương (tháng), đơn vị / vị trí / tính chất lao động, danh sách bảng nguồn ("Dữ liệu tính lương": Chấm công, Doanh số, KPI, Sản phẩm, Thu nhập khác, Khấu trừ khác, Tạm ứng). Mẫu gắn theo đơn vị / vị trí (cơ chế chọn chưa quan sát được). Hệ thống sinh một dòng mỗi nhân viên, tính mọi ô một lần và lưu thành **ảnh chụp**; "Tham chiếu" ghi mẫu và các bảng nguồn; bảng nguồn nhúng thành tab con. Ô lấy từ hồ sơ có popover "Xem lịch sử lương". "Quy tắc tính lương" xử lý người điều chuyển đơn vị trong tháng, hai bảng lương một tháng, thuế 10 % tính trên thu nhập chịu thuế hay tổng thu nhập, BH khi nghỉ không lương ≥ 14 ngày. | Không hiện công thức tại ô. Sửa tay mọi ô. "Kiểm tra sai lệch" so "Giá trị hiện tại" với "Giá trị chương trình tính" (demo: 13/52 người lệch). Nhiều kỳ / tháng: bảng lương chi tiết từng kỳ rồi "Bảng lương tổng hợp" gộp theo nhân viên để tính thuế, BH cả tháng. |
| **5. Xác nhận và duyệt** | Trạng thái bảng chỉ có "Chưa khóa" / "Đã khóa". Cấp dòng: "Chưa gửi phiếu lương / Chưa xác nhận / Đã xác nhận / Không cần xác nhận" + "Thắc mắc phiếu lương"; gửi phiếu qua ứng dụng / email / AMIS Chat. "Gửi duyệt bảng lương" nằm trong menu; trạng thái sau duyệt không lộ ra danh sách. Khoá làm mờ thêm người, nhập khẩu, cập nhật, xoá; vẫn cho gửi phiếu, trả lương. | Xác nhận lương và gửi duyệt là hai nhánh song song theo sơ đồ MISA. |
| **6. Thuế và chi trả** | Bảng thuế tháng: "Sao chép từ bảng lương" gom **nhiều bảng lương** cùng tháng; 19 cột từ thu nhập chịu thuế theo thành phần → giảm trừ (gia cảnh, BHTN, BHXH, BHYT) → thu nhập tính thuế → thuế; phân biệt người chỉ qua cột "Thuế suất" (luỹ tiến / 10 %); "Cập nhật vào bảng lương" đẩy thuế ngược về bảng lương; kê khai đẩy sang AMIS Thuế TNCN. Bảng chi trả bám một bảng lương, đợt "Lần n", trả theo tỉ lệ hoặc số tiền, tiền mặt / chuyển khoản, cột ngân hàng ẩn sẵn; chi thiếu thành "Số còn nợ" trả ở đợt sau; "Tổng hợp chi trả" theo cây đơn vị để chuyển kế toán. | AMIS Tiền lương không tự xuất mẫu kê khai; không có báo cáo thuế hay bảng kê BHXH trong danh mục Báo cáo. |

### 3.2 Hợp đồng dữ liệu giữa các khối (bên ghi / bên đọc)

| Dữ liệu | Bên ghi | Bên đọc | Ràng buộc quan sát được |
|---|---|---|---|
| Danh sách nhân viên, đơn vị, vị trí | AMIS Nhân sự | Hồ sơ trong Tiền lương | Đồng bộ một chiều; trường "Họ và tên" khoá |
| Lịch sử lương, thuế suất, người phụ thuộc, BH theo người | Hồ sơ nhân viên (Tiền lương) | Bảng lương, bảng thuế | Bảng lương đọc dòng lịch sử theo ngày hiệu lực (cách chọn khi đổi giữa kỳ chưa quan sát được) |
| Thông số mặc định (lương cơ sở, trần, tỷ lệ, biểu thuế) | Thiết lập | Công thức đóng BH / thuế | Một giá trị hiện hành; không hiệu lực theo ngày |
| Biến và công thức | Thành phần lương | Mẫu bảng lương, bảng thuế (cột con chịu thuế) | Mẫu ghi đè công thức biến |
| Bảng chấm công tổng hợp | AMIS Chấm công / tự thêm | Bảng lương (tab con) | Bảng chưa khoá vẫn lập được bảng lương (demo) |
| Thu nhập khác, khấu trừ khác, tạm ứng, sản phẩm, doanh số, KPI | Dữ liệu tính lương | Bảng lương | Một bảng một khoản; chọn tay khi lập bảng lương |
| Bảng lương | Tính lương | Phiếu lương, bảng thuế, bảng chi trả, bảng tổng hợp lương | Ảnh chụp; bảng thuế có thể ghi ngược thuế vào bảng lương |
| Bảng thuế | Thuế TNCN | AMIS Thuế TNCN | Một bảng / tháng; trạng thái "Chưa chuyển" |
| Bảng chi trả | Chi trả | Ngân hàng (xuất tệp / kết nối), Tổng hợp chi trả → Kế toán | "Chưa thanh toán" / "Đã thanh toán"; nợ chuyển đợt sau |

## 4. Đối chiếu tổng thể với thiết kế Connext

| Khối MISA | Connext hiện có | Mức khớp | Khác biệt kiến trúc và hướng xử lý |
|---|---|---|---|
| Thiết lập tham số pháp lý một giá trị | Chưa có; PO quyết định tham số có hiệu lực theo ngày (SI, PIT) | Khớp mục đích, Connext tốt hơn | Giữ hiệu lực theo ngày; đưa mức giảm trừ gia cảnh vào tham số PIT thay vì công thức |
| Hồ sơ: lịch sử lương theo hiệu lực, lương đóng BH riêng, thuế suất theo người, người phụ thuộc theo tháng | CT.005 lương thoả thuận / cơ bản; PF.001 thuế, BH dạng chuỗi | Một phần | Tiền đề PF.001 / CT.005 ở §8 hiện trạng: thêm lương đóng BH, tỉ lệ hưởng lương, phương pháp thuế, người phụ thuộc có tháng hiệu lực, tài khoản ngân hàng |
| Thành phần lương (biến) + Mẫu bảng lương (chính sách) | Chưa có | Không | Dùng lại hai tầng; đối tượng mẫu thêm chiều chế độ tính công (Hành chính / Công nhật / Tự do); công thức có hiệu lực theo kỳ |
| Cờ thuế ba trạng thái + định mức trên biến; cờ đóng BH ở thiết lập BH | ST.001 chỉ có định mức tiền | Không | Đặt cờ ở cấp thành phần lương; ST.001 giữ định mức và bổ sung liên kết tới thành phần |
| Bảng chấm công tổng hợp 43 cột, sửa tay | `timesheet_period_rows` bất biến + `period_supplements` | Khớp vai trò, Connext chặt hơn | Giữ cách Connext; cân nhắc bổ sung cột giờ đêm, phút đi muộn, công tác, trạng thái thử việc (§6) |
| Bảng lương ảnh chụp có "Tham chiếu", truy vết ô, sửa tay mọi ô, "Kiểm tra sai lệch" | Chưa có | Không | Dùng lại ảnh chụp + tham chiếu + truy vết; **cấm ghi đè ô công thức**, chỉ nhập ở khoản cộng / trừ thủ công; hiện công thức và tham số tại ô |
| Trạng thái bảng Chưa khoá / Đã khoá; xác nhận cấp dòng | PO: bảng đã duyệt bất biến, điều chỉnh sang kỳ sau | Một phần | Vòng đời tường minh: Nháp → Đã tính → Chờ duyệt → (Trả về) → Đã duyệt → Đã chi trả; xác nhận cấp dòng giữ như MISA |
| Nhiều kỳ / tháng + Bảng lương tổng hợp | PO: 1 kỳ lương = 1 kỳ công tháng | Không cần | Giải nhu cầu trả hai lần bằng nhiều đợt chi trả trên một bảng lương |
| Sản phẩm: số lượng nhập tay, đơn giá trong công thức | PM: nghiệm thu ca + đơn giá đóng băng; lương giữ phép nhân | Connext tốt hơn | Biến nghiệm thu = tổng theo người × kỳ của giờ × `applied_rate` và sản lượng × `base_rate` từ dòng công ca |
| OT: 16 cột giờ theo khung × loại ngày × hình thức; hệ số trong công thức mẫu | OT.001–008 hệ số theo chính sách; ATT xuất 3 cột giờ thô; PO: lương nhân hệ số | Khớp mục đích | Công thức chỉ còn `giờ thô × đơn giá giờ × hệ số chính sách`; tách phần chịu / miễn thuế ở PIT |
| Bảng thuế tháng gom nhiều bảng lương, 19 cột, đẩy sang AMIS Thuế | PO: PIT là submodule riêng, xuất bảng kê tháng | Khớp | Giữ thứ tự cột MISA để đối chiếu Excel; thêm "Thu nhập miễn thuế" và "Bảng lương nguồn"; không tái tạo phần kê khai |
| Chi trả nhiều đợt, nợ chuyển đợt sau, tổng hợp chi trả, kết nối ngân hàng | Chưa có | Không | Một bảng chi trả / bảng lương, đợt "lần n", xuất Excel theo mẫu ngân hàng; bỏ kết nối điện tử, tổng hợp chi trả, gửi duyệt chi trả riêng |
| Tạm ứng: bảng riêng nạp vào bảng lương | PO: cột tạm ứng đợt này | Khớp | Bảng tạm ứng làm sau ở phần đơn từ |

## 5. Các câu hỏi mở nội bộ mà khảo sát soi sáng được

| Câu hỏi mở (§7 hiện trạng) | MISA làm gì | Gợi ý cho Connext |
|---|---|---|
| Lương đóng BHXH lấy `baseSalary` hay `agreedSalary`? | Trường riêng "Lương đóng BH" trên hồ sơ; mặc định theo ba quy tắc cấp công ty (giống lương cơ bản / số cố định / lương cơ bản + phụ cấp tính BH); chặn trần 20 × lương cơ sở | CT.005 thêm trường lương đóng BHXH riêng; BRD SI giữ quy tắc mặc định và danh sách phụ cấp cộng vào |
| Phụ cấp chịu thuế? | Ba trạng thái trên biến + định mức + "Cho phép vượt định mức"; cờ đóng BH tách riêng | Cờ thuế ở cấp thành phần lương; hai cờ độc lập |
| Phụ cấp `DAY` nhân với công nào? | Không cố định; MISA có cột riêng "Công ăn ca" trong bảng chấm công và viết công thức `CONG_CA_SANG_NGAY_THUONG × 25000` trong mẫu | Cần PO chốt: nhân với `worked_days` (mặc định) và cho phép chọn cơ sở khác theo từng phụ cấp |
| Làm đêm và OT ban đêm? | Chấm công tách 8 cột "22:00 - 08:00" theo loại ngày; hệ số đêm nằm trong công thức mẫu; có cả "làm thêm giờ nghỉ bù" | Nếu PO cần, ATT bổ sung cột giờ đêm (và nghỉ bù) vào dòng chốt kỳ; nếu không, ghi rõ ngoài phạm vi |
| Cách tính thuế cho Công nhật / Tự do? | Thuế suất theo người: Miễn / luỹ tiến / 10 % / 20 %; mặc định theo tính chất lao động; 10 % chỉ khấu trừ khi thu nhập ≥ 5 triệu; quy tắc 10 % tính trên thu nhập chịu thuế hay tổng thu nhập | Phương pháp thuế theo người với mặc định theo loại đối tượng (SEASONAL → 10 %, ngưỡng 5 triệu; có cam kết → Miễn) |
| Người vừa lương tháng vừa lương ca trong cùng kỳ? | Không hỗ trợ hai chế độ song song; mỗi người một dòng lịch sử lương hiệu lực | Giữ RULE-PM-04 (Hành chính không vào bảng phân công); mẫu bảng lương bắt theo chế độ tính công, chặn một người rơi vào hai mẫu |
| Khoán tập thể chia theo tổ? | Không có; chỉ có phạm vi cộng tổng "Dưới quyền / Thuộc cơ cấu tổ chức" cho biến | Để giai đoạn sau |
| Ruleset đơn giá theo tập nhân sự? | Không có đơn giá theo người; chính sách phụ cấp gán theo đơn vị × vị trí; mẫu ghi đè công thức theo đối tượng | Cơ chế "công thức trong mẫu ghi đè biến" đủ thay ruleset cho khác biệt theo nhóm; đơn giá theo người vẫn ngoài phạm vi |
| Đi muộn / về sớm có trừ tiền? | Số lần và số phút có trong bảng chấm công; khoản "Phạt đi muộn" là biến khấu trừ với công thức `SO_LAN × 20000` | Nếu PO muốn phạt, ATT cần đưa số lần / phút vào dòng chốt kỳ; nếu không, chỉ là khoản trừ thủ công |

## 6. Khoảng trống MISA không giải — Connext phải tự thiết kế

- **Bảng lương bất biến và điều chỉnh kỳ sau.** MISA cho sửa tay, "Cập nhật", "Xử lý sai lệch" trên chính bảng; không có dòng điều chỉnh mang ngày gốc. Connext tự định nghĩa thực thể điều chỉnh từ `period_supplements` và từ sai lệch nguồn sau duyệt.
- **Tham số có hiệu lực theo thời gian** cho lương cơ sở, trần, tỷ lệ, biểu thuế, giảm trừ, hệ số OT, công thức mẫu.
- **Lương nghiệm thu với đơn giá đóng băng theo ca**, cộng dồn theo người × kỳ và truy vết về ca, việc, đơn giá, người nghiệm thu.
- **Hiện công thức và tham số tại ô** để tổ trưởng và công nhân chất vấn được số tiền theo ca.
- **Đường tiền cho lao động thuê ngoài** (đối soát nhà thầu): MISA không có khái niệm này.
- **Kê khai thuế và bảng kê BHXH**: MISA đẩy sang sản phẩm khác; Connext chỉ cần bảng kê tháng xuất Excel, ghi rõ kê khai nằm ngoài hệ thống.

## 7. Điểm chưa quan sát được (tổng hợp)

Cơ chế gắn mẫu khi lập bảng lương; trạng thái sau "Gửi duyệt" và cách mở khoá; hành vi bảng dữ liệu đã khoá; nội dung "Danh sách khoản phụ cấp" tính đóng BH; hộp gợi ý hàm công thức; mẫu phiếu lương và tên mẫu xuất (bảng lương, bảng thuế, lệnh chi); trạng thái bảng thuế sau khi chuyển; luồng gửi duyệt chi trả; xử lý cá nhân không cư trú; "Danh mục sản phẩm / công đoạn"; quy tắc chọn kỳ khấu trừ tạm ứng.

## 8. Đề xuất bước kế tiếp

1. PO trả lời vòng phỏng vấn adopt / adapt (§9).
2. Giai đoạn 3 — phân tích khoảng trống: dùng bảng §2, §4, §5 làm nguồn MISA; tra pháp lý hiện hành (Điều 98 BLLĐ 2019, thuế TNCN, BHXH 2024, lương tối thiểu vùng) để kiểm các mức số MISA đang cấu hình (11.000.000 / 4.400.000, 8 / 1,5 / 1 %, trần 46.800.000).
3. Giai đoạn 4 — chia lát; Giai đoạn 5 — viết tiền đề rồi BRD PAY / SI / PIT. Thứ tự SRS đề xuất từ khảo sát: thành phần lương và mẫu bảng lương (PAY.001) trước, vì mọi thứ khác đọc từ đó.

## 9. Quyết định PO sau interview

Phỏng vấn ngày 09/09/2026, hai vòng: theo khối (A) và theo khớp nối giữa module (B).

| # | Câu hỏi | Lựa chọn | Ghi chú |
|---|---|---|---|
| A1 | Mô hình cấu hình lương | Dùng lại hai tầng Thành phần lương (biến) + Mẫu bảng lương (chính sách theo đối tượng), thêm hiệu lực theo kỳ | Hai mẫu Văn phòng / Nông trường bắt theo chế độ tính công; hệ số OT đọc từ chính sách OT, không chôn trong công thức |
| A2 | Cờ thuế và lương đóng BHXH | Dùng lại cả hai | Cờ thuế ba trạng thái + định mức miễn trên từng khoản; hợp đồng có trường lương đóng BHXH riêng, mặc định theo quy tắc cấp công ty, chặn trần |
| A3 | Chỉnh tay trên bảng lương | Cấm ghi đè ô công thức; chỉ nhập ở khoản cộng / trừ thủ công có lý do | Ô công thức chỉ đọc, hiện công thức và tham số tại ô; mọi điều chỉnh là dòng riêng có vết |
| A4 | Xác nhận phiếu lương cấp dòng | Có hạn và có hành động | Gửi phiếu ở trạng thái Đã tính, đặt hạn; thắc mắc tạo mục xử lý gắn dòng; hết hạn = đồng ý; tổ trưởng xác nhận thay người không có tài khoản; gửi duyệt khi hết thắc mắc mở |
| A5 | Người duyệt | HR Manager duyệt bảng lương; Kế toán trưởng duyệt chi | Khớp persona HR Manager (rà và ký mùng 5–7) và Finance Manager (ký trước khi tiền ra) |
| A6 | Vòng đời cấp bảng | Nháp → Đã tính → Chờ duyệt → (Trả về) → Đã duyệt → Đã chi trả | Đã duyệt bất biến, không mở khoá; sai lệch sau đó thành dòng điều chỉnh kỳ sau. Vì chi trả thuộc FM (B5), "Đã chi trả" là trạng thái nhận về từ FM, không phải thao tác của module Lương |
| B1 | Cột bổ sung vào dòng chốt kỳ ATT | Trạng thái thử việc / chính thức trong kỳ; số lần và số phút đi muộn / về sớm | Giờ làm đêm, OT ngày nghỉ, ngày lễ sẽ do đợt refactor OT trong chấm công cấu hình; module Lương chỉ đọc kết quả |
| B2 | Phụ cấp theo ngày (`DAY`) | Mặc định × công đi làm thực tế; mỗi phụ cấp chọn được cơ sở khác | Cơ sở: công đi làm / công hưởng lương (đi làm + phép + lễ) / công chuẩn |
| B3 | Phụ cấp cố định tháng (`MONTH`) khi vào / nghỉ giữa tháng | Chia theo tỉ lệ công hưởng lương / công chuẩn | Cùng cách với lương tháng |
| B4 | Vị trí thiết lập phụ cấp | Chuyển từ phần cài đặt (ST.001 dưới hồ sơ) thành một mục của module Lương | Cùng cách MISA đặt "Chính sách phụ cấp" trong Tiền lương; là thay đổi cấu trúc, cần bảng ánh xạ và sidebar |
| B5 | Chi trả lương | Chi trả ở module FM; module Lương kết thúc ở xuất bảng lương | Không có bảng chi trả trong PAY; bảng kê ngân hàng / đợt chi là việc của FM sau này |
| B6 | Phương pháp khấu trừ thuế theo người | Ghi Open Question; giải quyết khi refactor Hồ sơ nhân sự và Hợp đồng lao động để đủ đầu vào | PIT đợt này ghi rõ phụ thuộc: phương pháp thuế, cam kết, người phụ thuộc, mã số thuế do hai module đó cung cấp |

Điểm vẫn mở sau interview: 20 % cho cá nhân không cư trú; ngưỡng khấu trừ 10 % theo văn bản hiện hành (MISA demo dùng 5 triệu, cần kiểm); khoán tập thể chia theo tổ; ruleset đơn giá theo tập nhân sự; một người vừa lương tháng vừa lương ca.
