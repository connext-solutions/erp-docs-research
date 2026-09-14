# Nghiên cứu MISA AMIS Tiền lương — Thành phần lương và Mẫu bảng lương

| | |
|---|---|
| **Ngày** | 09/09/2026 |
| **Nguồn** | Demo `demoamisapp.misa.vn`, tenant "Công ty Cổ phần Ô tô, xe máy", chế độ chỉ đọc |
| **Phạm vi** | Hai màn "Thành phần lương" và "Mẫu bảng lương" — nơi MISA cấu hình công thức lương trước khi tính bảng lương |
| **Đối chiếu với** | [Hiện trạng docs Connext về lương 09/09/2026](../rnd/payroll-current-state-2026-09-09.md), quyết định PO ở §7 |
| **Giới hạn quan sát** | Hộp gợi ý công thức và danh sách trong popup "Chọn thành phần" không hiện qua thao tác tự động; ghi rõ "chưa quan sát được" ở nơi tương ứng |

> 📊 Sơ đồ liên kết thành phần lương: [diagrams/misa/salary-components.flowchart.mmd](diagrams/misa/salary-components.flowchart.mmd)

## 1. Kiểm kê màn hình

| Màn hình | Đường dẫn | Vai trò trong quy trình lương |
|---|---|---|
| Thành phần lương (danh sách) | `/payroll/salarycomposition` | Danh mục mọi "biến" có thể xuất hiện trong bảng lương: dữ liệu hồ sơ, số liệu chấm công, khoản thu nhập, khoản khấu trừ, bảo hiểm, thuế, tổng. Demo có 118 mã đang theo dõi. |
| Danh mục thành phần lương của hệ thống | `/payroll/salarycomposition/system-category` | Kho 57 thành phần MISA tạo sẵn nhưng đơn vị chưa kích hoạt; chọn để đưa vào danh mục của đơn vị. |
| Thêm / chi tiết thành phần | cùng đường dẫn, mở dạng trang riêng "Thêm thành phần" / "{Tên thành phần}" | Khai báo cách lấy giá trị (công thức tự đặt, cộng tổng theo phạm vi, hoặc công thức mặc định của chương trình), tính chất thuế, định mức, hiển thị trên phiếu lương. |
| Mẫu bảng lương (danh sách) | `/payroll/policy/salary` | Mỗi mẫu = đối tượng áp dụng + danh sách cột (thành phần) + công thức riêng của mẫu. Demo có 3 mẫu đang áp dụng. |
| Thư viện mẫu | cùng đường dẫn, nút "Thư viện mẫu" | 6 mẫu lương thời gian MISA soạn sẵn; bấm "Sử dụng" để nhân bản thành mẫu của đơn vị (không bấm trong phiên này). |
| Thêm / xem / sửa mẫu bảng lương | cùng đường dẫn, trang "Thêm mẫu bảng lương" / "Xem Mẫu bảng lương …" | Chọn đối tượng, thêm thành phần thành cột, đặt tên cột hiển thị, ghi đè công thức, ẩn/hiện cột, tạo mẫu rút gọn, xem trước. |

Vị trí trong luồng MISA: Thành phần lương → Mẫu bảng lương → (Dữ liệu tính lương: chấm công, doanh số, sản phẩm, KPI, thu nhập khác, khấu trừ khác) → Tính lương (Bảng lương theo kỳ, chọn mẫu) → Thuế TNCN → Chi trả.

## 2. Cấu trúc dữ liệu suy ra từ giao diện

### 2.1 Thành phần lương — cột trên danh sách

| Cột | Giá trị quan sát | Ghi chú |
|---|---|---|
| Mã thành phần | chuỗi viết hoa, gạch dưới, ví dụ `LUONG_CO_BAN`, `CĐP`, `KPCĐ_CONG_TY_DONG` | Có ký tự tiếng Việt trong mã hệ thống; mã bị khoá (ổ khoá) ở màn chi tiết với cả thành phần "Mặc định" lẫn "Tự thêm" |
| Tên thành phần | tiếng Việt | Cột được ghim, sắp xếp |
| Đơn vị áp dụng | tên đơn vị | Một thành phần có thể áp cho nhiều đơn vị (multi-select trong form) |
| Loại thành phần | Thông tin nhân viên · Chấm công · Doanh số · KPI · Sản phẩm · Lương · Thuế TNCN · Bảo hiểm - Công đoàn · Khác | 9 loại, cũng là bộ lọc |
| Tính chất | Thu nhập · Khấu trừ · Khác | "Khác" dành cho biến trung gian (số công, hệ số, tổng) |
| Kiểu giá trị | Tiền tệ · Số · Chữ · Ngày · Phần trăm | Tự đổi theo loại: Lương → Tiền tệ, Chấm công → Số |
| Giá trị | `_` (không có công thức) hoặc `=<công thức>` | Công thức tô màu: mã thành phần xanh, toán tử và số đỏ |
| Nguồn tạo | Mặc định · Tự thêm | "Mặc định" = MISA tạo sẵn |
| Trạng thái | Đang theo dõi | Bộ lọc "Trạng thái: Tất cả" gợi ý còn trạng thái ngừng theo dõi (chưa quan sát được giá trị) |

Thao tác trên hàng: (biểu tượng tròn — có thể là ngừng theo dõi), Nhân bản, Sửa, Xóa. Menu "…" ở màn chi tiết: Nhân bản, Xóa. Bảng có cài đặt cột (bánh răng) và bộ lọc; các cột "Chịu thuế", "Giảm trừ khi tính thuế", "Định mức", "Mô tả" xuất hiện trong popup "Chọn thành phần" của mẫu nên nhiều khả năng là cột ẩn của danh sách (chưa quan sát được trực tiếp).

### 2.2 Form "Thêm thành phần"

| Trường | Kiểu / giá trị | Bắt buộc | Ghi chú |
|---|---|---|---|
| Tên thành phần | chữ | Có | |
| Mã thành phần | chữ, placeholder "Nhập mã viết liền" | Có | |
| Đơn vị áp dụng | multi-select, mặc định tenant hiện tại | Có | |
| Loại thành phần | 1 trong 9 loại | Có | Chọn loại làm đổi mặc định của Tính chất và Kiểu giá trị |
| Tính chất | Thu nhập · Khấu trừ · Khác | Có | Với Thu nhập: radio "Chịu thuế" · "Miễn thuế toàn phần" · "Miễn thuế một phần". Với Khấu trừ và Khác: checkbox "Giảm trừ khi tính thuế" (BHXH tích, Thuế TNCN và Tạm ứng không tích) |
| Định mức | ô công thức, placeholder "Tự động gợi ý công thức và tham số khi gõ" | Không | Chỉ hiện với Tính chất Thu nhập / Khấu trừ; ẩn với loại Chấm công |
| Cho phép giá trị tính vượt quá định mức | checkbox | Không | Tooltip nguyên văn: "Nếu không tích chọn thì khi tính giá trị của thành phần lương này mà số tiền vượt quá định mức thì chương trình sẽ tự động lấy tối đa bằng định mức đã nhập" |
| Kiểu giá trị | Tiền tệ · Số · Chữ · Ngày · Phần trăm | — | Bị khoá (xám) khi loại chưa chọn; mở khi loại đã chọn |
| Giá trị | radio, 2 hoặc 3 lựa chọn | — | (a) "Tự động cộng tổng giá trị của các nhân viên" kèm phạm vi "Trong cùng đơn vị công tác" (tooltip: "Tự động tính bằng tổng giá trị của các nhân viên trong cùng đơn vị công tác") · "Dưới quyền" · "Thuộc cơ cấu tổ chức", và hộp "Chọn thành phần lương để cộng giá trị"; (b) "Tính theo công thức tự đặt" kèm ô công thức; (c) chỉ với thành phần Mặc định thuộc Bảo hiểm, Thuế, Tổng, Tạm ứng: "Theo công thức mặc định của chương trình" (có tooltip, nội dung chưa quan sát được) |
| Mô tả | văn bản dài | Không | |
| Hiển thị trên phiếu lương | Có · Không · Chỉ hiển thị nếu giá trị khác 0 | — | Mặc định "Có"; thành phần hệ thống đa số đặt "Chỉ hiển thị nếu giá trị khác 0"; biến chấm công như Số công chuẩn đặt "Không" |
| Nguồn tạo | chỉ đọc, "Tự thêm" | — | |
| Trạng thái | chỉ đọc ở màn chi tiết, "Đang theo dõi" | — | |

Nút: "Hủy bỏ" · "Lưu và thêm" · "Lưu". Hủy khi có thay đổi mở hộp "Thoát và không lưu?" với "Ở lại" / "Thoát, không lưu".

Quan sát quan trọng: MISA **không có trường "cách lấy giá trị"** kiểu nhập tay / từ chấm công / từ hồ sơ. Nguồn giá trị được suy từ **Loại thành phần**: loại Thông tin nhân viên đọc hồ sơ, loại Chấm công đọc bảng chấm công tổng hợp, loại Doanh số / Sản phẩm / KPI đọc bảng dữ liệu tương ứng, loại Bảo hiểm và Thuế chạy công thức mặc định của chương trình; thành phần loại Lương có công thức trống (ví dụ Phụ cấp điện thoại, Khen thưởng nhân viên) thì nhập tay hoặc lấy từ "Thu nhập khác" khi tính bảng lương. Tương tự, MISA không có cờ "tính vào lương đóng BH" trên thành phần — lương đóng BH là một thành phần riêng `LUONG_DONG_BH` lấy từ hồ sơ.

### 2.3 Cú pháp công thức (chép nguyên văn từ demo)

- Công thức bắt đầu bằng `=`, tham chiếu mã thành phần khác trực tiếp, toán tử `+ - * /`, so sánh `= < <= >=`, phần trăm `50%`, chuỗi trong nháy kép.
- Hàm thấy trên demo: `IF`, `AND`, `OR`, `MONTH`. Danh sách đầy đủ hàm có sẵn chưa quan sát được (hộp gợi ý không hiện).
- Không thấy điều kiện áp dụng theo đối tượng ở cấp thành phần; điều kiện theo đối tượng nằm ở **mẫu bảng lương** (đơn vị / vị trí / nhân viên) hoặc viết thẳng vào `IF` với biến hồ sơ như `TINH_CHAT_LAO_DONG`.

Ví dụ nguyên văn:

- Lương ngày công (công chuẩn theo tháng): `=(LUONG_CO_BAN*TY_LE_HUONG_LUONG*TONG_CONG_HUONG_LUONG_CONG_CHUAN_THEO_THANG)/SO_CONG_CHUAN`
- Lương ngày công (công chuẩn cố định), trong danh mục hệ thống: `=(LUONG_CO_BAN*TY_LE_HUONG_LUONG*TONG_CONG_HUONG_LUONG_CONG_CHUAN_CO_DINH)/SO_CONG_CHUAN`
- Tổng công hưởng lương (công chuẩn cố định theo ngày): `=SO_CONG_CHUAN-SO_NGAY_NGHI_KHONG_LUONG`
- Lương làm thêm giờ (chịu thuế), công thức đặt trong mẫu Showroom: `= TONG_GIO_LAM_THEM_HUONG_LUONG_CHIU_THUE*(LUONG_CO_BAN*TY_LE_HUONG_LUONG/SO_CONG_CHUAN/8)`
- Lương làm thêm giờ (không chịu thuế), cùng mẫu: `= TONG_GIO_LAM_THEM_HUONG_LUONG_KHONG_CHIU_THUE*(LUONG_CO_BAN*TY_LE_HUONG_LUONG/SO_CONG_CHUAN/8)`
- Lương doanh số (danh mục thành phần): `=IF(DOANH_SO_THUC_TE=0, 0, IF(DOANH_SO_THUC_TE<=300000000, 2000000, IF(DOANH_SO_THUC_TE<=400000000, 3000000, 4000000)))`
- Lương doanh số (ghi đè trong mẫu Showroom): `=IF(DOANH_SO_THUC_TE=0, 0, IF(DOANH_SO_THUC_TE<=100000000, 2000000, IF(DOANH_SO_THUC_TE<=1500000000, 3000000, 4000000)))`
- Thưởng KPI: `=IF(DIEM_DANH_GIA_MUC_TIEU_5<50, 50%*500000, IF(AND(DIEM_DANH_GIA_MUC_TIEU_5>=50, DIEM_DANH_GIA_MUC_TIEU_5<90), 80%*500000, 100%*500000))`
- Thưởng lễ: `=IF(OR(MONTH(THANG_TINH_LUONG) = 1, MONTH(THANG_TINH_LUONG) = 4, MONTH(THANG_TINH_LUONG) = 9), IF(TINH_CHAT_LAO_DONG = "Chính thức", 500000, 300000), 0)`
- Phụ cấp sáng: `= CONG_CA_SANG_NGAY_THUONG * 25000`
- Phạt đi muộn: `=SO_LAN_DI_MUON_VE_SOM*20000`
- Công đoàn phí: `=0.01*LUONG_DONG_BH`
- Giảm trừ gia cảnh: `=11000000+4400000*SO_NGUOI_PHU_THUOC`
- Số sản phẩm vượt mục tiêu: `=SO_SAN_PHAM_THUC_TE-SO_SAN_PHAM_MUC_TIEU`
- Tỷ lệ hoàn thành doanh số: `=DOANH_SO_THUC_TE/DOANH_SO_MUC_TIEU`
- Tổng quỹ lương chưa trừ các khoản khấu trừ: `=TONG_THU_NHAP+BHXH_CONG_TY_DONG+BHYT_CONG_TY_DONG+BHTN_CONG_TY_DONG+KPCĐ_CONG_TY_DONG`
- Lương kỳ này: `=TONG_THU_NHAP-TONG_KHAU_TRU` — Thực lĩnh: `=LUONG_KY_NAY-TAM_UNG`
- Các thành phần chạy bằng chương trình chỉ ghi `=<chính mã đó>`: `=BHXH`, `=BHYT`, `=BHTN`, `=THUE_TNCN`, `=THU_NHAP_CHIU_THUE`, `=THU_NHAP_TINH_THUE`, `=TONG_THU_NHAP`, `=TONG_KHAU_TRU`. Mô tả của BHXH: "Tự động tính dựa trên mức lương đóng BH và tỷ lệ đóng trong hồ sơ nhân viên"; của Thuế TNCN: "Tự động tính dựa trên mức thuế suất đã khai báo trong hồ sơ mỗi nhân viên".

### 2.4 Danh mục thành phần đang dùng trên demo (118 mã)

Gom theo Loại thành phần; ghi Tính chất / Kiểu giá trị; đánh dấu "(tự thêm)" với thành phần do đơn vị tạo.

**Thông tin nhân viên** (Khác, đọc từ hồ sơ): `LUONG_CO_BAN` Tiền tệ · `LUONG_DONG_BH` Tiền tệ · `DON_GIA_TIEN_LUONG` Tiền tệ · `HE_SO_LUONG` Số · `TY_LE_HUONG_LUONG` Phần trăm · `THUE_SUAT` Chữ · `LOAI_LUONG` Chữ · `TINH_CHAT_LAO_DONG` Chữ · `GIOI_TINH` Chữ · `NGAY_SINH`, `NGAY_THU_VIEC`, `NGAY_HOC_VIEC`, `NGAY_CHINH_THUC` Ngày · `THAM_NIEN_NGAY`, `THAM_NIEN_THANG`, `THAM_NIEN_NAM` Số · `PHU_CAP` Số (tự thêm) · `AN_TRUA` Thu nhập, Tiền tệ (tự thêm).

**Chấm công** (Khác, Số, đọc từ bảng chấm công tổng hợp):
- Công chuẩn: `SO_CONG_CHUAN`, `SO_CONG_CHUAN_THEO_LICH_SU_LUONG`.
- Công theo ngày: `TONG_CONG_DI_LAM_THUC_TE_THEO_NGAY`, `CONG_NGAY_THUONG_THEO_NGAY`, `CONG_NGAY_NGHI_THEO_NGAY`, `CONG_NGAY_LE_THEO_NGAY`, `CONG_DIEU_DONG`, `CONG_AN_CA`, `CONG_CA_HC_NGAY_THUONG`, `CONG_CA_SANG_NGAY_THUONG`.
- Tổng công hưởng lương: `TONG_CONG_HUONG_LUONG_CONG_CHUAN_THEO_THANG`, `TONG_CONG_HUONG_LUONG_CONG_CHUAN_CO_DINH` (= công chuẩn − nghỉ không lương).
- Nghỉ: `SO_NGAY_NGHI_PHEP`, `SO_NGAY_PHEP_CHUA_SU_DUNG`, `SO_NGAY_NGHI_LE`, `SO_NGAY_NGHI_BU`, `SO_NGAY_NGHI_KET_HON`, `SO_NGAY_NGHI_KHONG_LUONG`, `SO_NGAY_NGHI_KHONG_LUONG_CO_DON`, `SO_NGAY_NGHI_KHONG_LUONG_KHONG_CO_DON`, `SO_GIO_NGHI_BU`.
- Làm thêm: `TONG_THOI_GIAN_LAM_THEM`, `TONG_GIO_LAM_THEM_HUONG_LUONG`, `TONG_GIO_LAM_THEM_HUONG_LUONG_CHIU_THUE`, `TONG_GIO_LAM_THEM_HUONG_LUONG_KHONG_CHIU_THUE`; và 16 mã chi tiết theo **khung giờ × loại ngày × hình thức**: `SO_GIO_LAM_THEM_{HUONG_LUONG|NGHI_BU}_{17_30_22_00|22_00_08_00}_{NGAY_THUONG|NGAY_NGHI|NGAY_LE|NGAY_LE_NGHI_BU}` (8 mã "hưởng lương" là tự thêm, 8 mã "nghỉ bù" là mặc định).
- Kỷ luật, công tác: `SO_LAN_DI_MUON_VE_SOM`, `SO_PHUT_DI_MUON_VE_SOM`, `SO_LAN_CAP_NHAT_CONG`, `SO_LAN_DI_CONG_TAC`, `SO_NGAY_DI_CONG_TAC`, `DIA_DIEM_LAM_VIEC` (Chữ).

**Doanh số** (Khác): `DOANH_SO_MUC_TIEU`, `DOANH_SO_THUC_TE` Tiền tệ · `TY_LE_HOAN_THANH_DOANH_SO` Phần trăm.

**Sản phẩm** (Khác): `SO_SAN_PHAM_MUC_TIEU`, `SO_SAN_PHAM_THUC_TE`, `SO_SAN_PHAM_VUOT_MUC_TIEU` Số · `DON_GIA_SAN_PHAM` Tiền tệ.

**KPI** (Khác): `DIEM_DANH_GIA_MUC_TIEU_5`, `DIEM_DANH_GIA_NANG_LUC_5` Số · `DANH_GIA_XEP_LOAI` Chữ (tự thêm).

**Lương** (Tiền tệ):
- Thu nhập: `LUONG_NGAY_CONG_CONG_CHUAN_THEO_THANG`, `LUONG_DOANH_SO`, `LUONG_SAN_PHAM`, `LUONG_KPI`, `LUONG_LAM_THEM_CHIU_THUE`, `LUONG_LAM_THEM_KCT`, `PHU_CAP_DIEN_THOAI`, `KHEN_THUONG_NHAN_VIEN`; tự thêm: `PHU_CAP_DI_LAI`, `PHU_CAP_TRACH_NHIEM`, `PHU_CAP_DEM` ("Phụ cấp sáng"), `THUONG_KPI`, `THUONG_LE`, `THANH_PHAN_TEST`.
- Khấu trừ: `PHAT_SU_CO`; tự thêm: `PHAT_DI_MUON`.
- Khác: `TONG_THU_NHAP`, `TONG_KHAU_TRU`, `LUONG_KY_NAY`, `TAM_UNG`, `THUC_LINH`.

**Bảo hiểm - Công đoàn** (Tiền tệ): Khấu trừ (người lao động): `BHXH`, `BHYT`, `BHTN`, `CĐP`, `TRUY_THU_BHYT`. Khác (công ty đóng): `BHXH_CONG_TY_DONG`, `BHYT_CONG_TY_DONG`, `BHTN_CONG_TY_DONG`, `KPCĐ_CONG_TY_DONG`, `TRUY_THU_BHYT_CONG_TY_DONG`.

**Thuế TNCN**: `SO_NGUOI_PHU_THUOC` Số · `GIAM_TRU_GIA_CANH`, `THU_NHAP_CHIU_THUE`, `THU_NHAP_QUY_DOI`, `THU_NHAP_TINH_THUE` Tiền tệ (Khác) · `THUE_TNCN`, `THUE_TNCN_KHAU_TRU_THEM` (Khấu trừ) · `THUE_TNCN_DUOC_HOAN` (Thu nhập).

**Khác**: `THANG_TINH_LUONG` Ngày · `TONG_QUY_LUONG_CHUA_TRU_CAC_KHOAN_KHAU_TRU`, `TONG_QUY_LUONG_DA_TRU_CAC_KHOAN_KHAU_TRU` Tiền tệ · `PHAT_VI_PHAM_QUY_TRINH` Khấu trừ (tự thêm).

### 2.5 Danh mục hệ thống chưa kích hoạt (57 mã)

Cho thấy MISA hỗ trợ thêm ba mô hình chấm công (ngày / ca / giờ) và lương theo thang bảng:

- Thông tin nhân viên: `BAC`, `BAC_LUONG`, `BAC_PHU_CAP`, `HE_SO_PHU_CAP`, `CHUC_DANH`, `MA_VI_TRI_CONG_VIEC`, `KHU_VUC_LAM_VIEC`, `QUAN_LY_TRUC_TIEP`, `NGAY_NGHI_VIEC`, `SO_CON_NHO`.
- Chấm công theo **ca** và theo **giờ**: `CONG_NGAY_{THUONG|NGHI|LE}_THEO_{CA|GIO}`, `TONG_CONG_DI_LAM_THUC_TE_THEO_{CA|GIO}`, `TONG_CONG_HUONG_LUONG_THEO_{CA|GIO}`, `SO_CA_NGHI_{PHEP|LE|BU|KHONG_LUONG|KHONG_LUONG_CO_DON|KHONG_LUONG_KHONG_CO_DON}`, `SO_GIO_NGHI_{PHEP|LE|KHONG_LUONG|KHONG_LUONG_CO_DON|KHONG_LUONG_KHONG_CO_DON}`, `SO_CA_DI_CONG_TAC`, `SO_GIO_DI_CONG_TAC`, `NGAY_BAT_DAU_CHU_KY_CONG`, `NGAY_KET_THUC_CHU_KY_CONG`.
- Công và giờ làm thêm tách theo **tính chất lao động**: `TONG_CONG_HUONG_LUONG_{CHINH_THUC|THU_VIEC|HOC_VIEC|KHAC}`, `TONG_GIO_LAM_THEM_HUONG_LUONG_{CHINH_THUC|THU_VIEC|HOC_VIEC|KHAC}`.
- Lương: `LUONG_NGAY_CONG_CONG_CHUAN_CO_DINH` (có công thức sẵn), `LUONG_THEO_CA`, `LUONG_THEO_GIO`, `LUONG_LAM_THEM_GIO`, `CONG_TAC_PHI`, `PHU_CAP_AN_TRUA`, `PHU_CAP_XANG_XE`.
- Sản phẩm: `DON_GIA_CONG_DOAN`, `HE_SO_SAN_PHAM`, `THOI_GIAN_PHAN_CONG`, `THOI_GIAN_THUC_HIEN_CONG_DOAN`.
- Khác: `MA_DON_VI_CONG_TAC`, `TONG_SO_LUONG_NHAN_VIEN_CUA_DON_VI`, `TY_LE_HOAN_THANH_KPI`.

### 2.6 Mẫu bảng lương

Danh sách: cột "Tên mẫu bảng lương" · "Đơn vị áp dụng" · "Vị trí áp dụng" · "Nhân viên áp dụng" · "Trạng thái"; lọc theo trạng thái (mặc định "Đang áp dụng") và đơn vị. Ba mẫu trên demo:

| Mẫu | Đơn vị áp dụng | Vị trí / Nhân viên | Nhóm cột | Khác biệt |
|---|---|---|---|---|
| Mẫu bảng lương Công ty Cổ phần Ô tô, xe máy - Tất cả các vị trí trong đơn vị | Công ty Cổ phần Ô tô, xe máy | Tất cả / Tất cả | BẢO HIỂM NLĐ ĐÓNG · THUẾ TNCN · BẢO HIỂM CÔNG TY ĐÓNG | Lương thời gian thuần: Lương cơ bản, Lương đóng BH, Tỷ lệ hưởng lương, Số công chuẩn, Số ngày nghỉ không lương, Tổng công hưởng lương, Lương ngày công, bảo hiểm, thuế, Công đoàn phí, tổng, Tạm ứng, Thực lĩnh |
| Mẫu bảng lương cho BO + Xưởng sữa chữa | Operation Support Block; Repair and Maintenance Workshop | Tất cả / Tất cả | CÁC KHOẢN THU NHẬP · CÁC KHOẢN KHẤU TRỪ · THUẾ TNCN · CÔNG TY ĐÓNG | Thêm cột "Phụ cấp sáng" `= CONG_CA_SANG_NGAY_THUONG * 25000`, các phụ cấp cố định, Thưởng KPI, Thưởng lễ, Phạt đi muộn, Phạt vi phạm quy trình; không có OT, không doanh số |
| Mẫu bảng lương Hệ thống showroom - Bán hàng | Showroom System | Tất cả / Tất cả | như mẫu 2 | Thêm "Lương doanh số" (ghi đè ngưỡng), "Lương làm thêm giờ (chịu thuế)" và "(không chịu thuế)" với công thức đặt trong mẫu |

Trang chi tiết / thêm mẫu:

| Trường | Kiểu / giá trị | Bắt buộc | Ghi chú |
|---|---|---|---|
| Đơn vị áp dụng | multi-select đơn vị | Có | |
| Vị trí áp dụng | multi-select, đầu danh sách "Tất cả vị trí", mỗi dòng `MÃ - Tên vị trí` | Không | Placeholder "Tất cả các vị trí trong đơn vị" |
| Nhân viên áp dụng | multi-select nhân viên (avatar, tên, mã, vị trí - đơn vị) | Không | Placeholder "Tất cả các nhân viên trong đơn vị" |
| Tên mẫu bảng lương | chữ, tự sinh "Mẫu bảng lương {Đơn vị} - Tất cả các vị trí trong đơn vị" | Có | |
| Trạng thái | "Đang áp dụng" | — | Chỉ đọc ở màn xem |
| Bảng THÀNH PHẦN LƯƠNG | mỗi dòng: Tên thành phần (khoá) · Mã thành phần (khoá) · Tên cột hiển thị (sửa được) · Công thức (sửa được) · Hiển thị (checkbox) | — | Dòng có thể nằm trong nhóm cột in hoa; mẫu mới có sẵn 5 dòng tổng: Tổng thu nhập, Tổng khấu trừ, Lương kỳ này, Tạm ứng, Thực lĩnh |
| Nút chân trang | "Thêm thành phần" · "Tạo mẫu rút gọn" · "Xem trước mẫu bảng lương" · "Hủy" · "Lưu" | — | "Thêm thành phần" mở popup "Chọn thành phần" có lọc theo loại và nút "Thêm mới thành phần lương"; "Tạo mẫu rút gọn" là bản thu gọn cột cho cấp quản lý duyệt, không đổi tổng lương; "Xem trước" hiện 25 nhân viên minh hoạ, cho kéo thả đổi thứ tự cột |
| Trợ lý AI | "Tạo mẫu bảng lương bằng AVA Tiền lương": từ file Excel hoặc từ file văn bản chính sách | — | Bỏ qua theo phạm vi |

Không thấy trong mẫu: kỳ lương (tháng / nửa tháng / tuần), ngày bắt đầu kỳ, nguồn và kỳ chấm công, quy tắc làm tròn, hiệu lực theo thời gian hay phiên bản mẫu. Kỳ lương và nguồn dữ liệu được chọn khi lập bảng lương (tab khác quan sát thấy tiêu đề "Bảng lương Kỳ 1 - Tháng 9/2026 - Hệ thống showroom"), thuộc phạm vi nhóm nghiên cứu khác.

Thư viện mẫu (6 mẫu lương thời gian, chỉ xem cột, không hiện công thức): (1) công chuẩn cố định; (2) công chuẩn thay đổi hàng tháng; (3) công chuẩn cố định + thang bảng lương; (4) công chuẩn thay đổi + thang bảng lương; (5) công chuẩn cố định, có làm thêm giờ và phụ cấp; (6) công chuẩn thay đổi, có làm thêm giờ và phụ cấp. Mẫu (5) có nhóm "Làm thêm giờ" (Tổng giờ làm thêm hưởng lương chịu thuế / không chịu thuế, Lương làm thêm giờ chịu thuế / không chịu thuế) và nhóm "Phụ cấp" (điện thoại, ăn trưa, xăng xe, công tác phí). Mọi mẫu đều kết thúc bằng Tổng thu nhập, Tổng khấu trừ, Lương kỳ này, Tạm ứng, Thực lĩnh, Ghi chú, Trạng thái xác nhận, Thắc mắc phiếu lương.

Mẫu lương khoán / sản phẩm hay thuần doanh số: **không có sẵn trên demo lẫn thư viện**; MISA chỉ cung cấp biến (Số sản phẩm, Đơn giá sản phẩm, Đơn giá công đoạn, Doanh số) để tự ghép công thức trong mẫu.

## 3. Luồng nghiệp vụ và điểm nối

1. **Khai biến** ở Thành phần lương. Mỗi biến mang loại (nguồn dữ liệu ngầm định), tính chất (thu nhập / khấu trừ / trung gian), cờ thuế, định mức, công thức và cách hiện trên phiếu lương. Thành phần "Mặc định" của bảo hiểm, thuế và tổng không có công thức mở — chương trình tính theo thông số mặc định và hồ sơ.
2. **Ghép mẫu** ở Mẫu bảng lương. Mẫu chọn đối tượng (đơn vị, vị trí, nhân viên) và kéo thành phần thành cột, đặt tên cột riêng, gom nhóm, ẩn cột trung gian. **Công thức ở mẫu ghi đè công thức ở thành phần**: cùng `LUONG_DOANH_SO` nhưng ngưỡng ở mẫu Showroom khác ngưỡng ở danh mục; `LUONG_LAM_THEM_CHIU_THUE` có công thức trống ở danh mục và chỉ có công thức trong mẫu. Vì vậy một thành phần dùng lại được cho nhiều chính sách khác nhau mà không cần nhân bản mã.
3. **Bảng lương kỳ** chọn mẫu, kỳ và nguồn dữ liệu; hệ thống đổ giá trị cho từng nhân viên: loại Thông tin nhân viên đọc hồ sơ (lương cơ bản, lương đóng BH, tỷ lệ hưởng lương, tính chất lao động, số người phụ thuộc, thuế suất); loại Chấm công đọc "Bảng chấm công tổng hợp" của kỳ (số công chuẩn, công đi làm, nghỉ, giờ làm thêm theo khung giờ và loại ngày); loại Doanh số / Sản phẩm / KPI đọc bảng dữ liệu tương ứng; thu nhập khác, khấu trừ khác, tạm ứng nhập theo kỳ; bảo hiểm và thuế tính bằng chương trình. Cột đánh dấu "Hiển thị" trên phiếu lương quyết định phiếu lương của nhân viên.
4. **Mẫu rút gọn** là góc nhìn cho cấp duyệt; **Xem trước** giúp kiểm tra thứ tự cột trước khi tính.

Hai điểm nối đáng chú ý với chấm công: (a) giờ làm thêm được chấm công tách sẵn theo **khung giờ (17:30–22:00, 22:00–08:00) × loại ngày (thường, nghỉ, lễ, lễ nghỉ bù) × hình thức (hưởng lương, nghỉ bù)** và theo **chịu thuế / không chịu thuế** — phép nhân hệ số ra tiền nằm ở công thức mẫu; (b) "công chuẩn" có hai phiên bản: theo tháng (tự lịch) và cố định.

## 4. Đối chiếu với Connext

Căn cứ quyết định PO 09/09/2026 (§7 của bản hiện trạng): lương gộp + phụ cấp + OT + BHXH + thuế; PM đẩy khối lượng + đơn giá đóng băng, lương giữ phép nhân; lương nhân hệ số OT từ chính sách hiệu lực; 1 kỳ lương = 1 kỳ công tháng đã khoá; ba mã PAY / SI / PIT; công thức viết trong SRS.

### 4.1 Dùng lại

- **Tách "biến" khỏi "mẫu"**: danh mục thành phần lương là tầng biến; mẫu bảng lương là tầng chính sách theo đối tượng. Connext nên có đúng hai tầng này thay vì cột cứng trong bảng lương — đáp ứng hai nhóm văn phòng và nông trường bằng hai mẫu, không phải hai module.
- **Loại thành phần ngầm định nguồn dữ liệu**: Thông tin nhân viên ← hồ sơ / hợp đồng (CT.005 `agreedSalary`, `baseSalary`); Chấm công ← `timesheet_period_rows` (RULE-ATT-09 khớp: chỉ khối lượng); Nghiệm thu ← "dòng công ca" của PM (quyết định 3). Đây là cách ánh xạ tự nhiên với hợp đồng dữ liệu ATT đã có.
- **Công thức ở mẫu ghi đè công thức ở biến**: giải câu hỏi "ruleset theo tập nhân sự" còn treo — cùng biến `LUONG_LAM_THEM`, mẫu văn phòng nhân hệ số OT theo chính sách HRM, mẫu nông trường không có cột này vì JOB.001 đã có khung giờ OT (quyết định 4).
- **Tính chất + cờ thuế ngay trên biến**: Thu nhập kèm Chịu thuế / Miễn toàn phần / Miễn một phần với Định mức; Khấu trừ kèm "Giảm trừ khi tính thuế". Đây chính là các cờ ST.001 đang thiếu (khoảng trống 15) — nên đặt ở cấp thành phần lương, ST.001 chỉ giữ định mức tiền.
- **"Hiển thị trên phiếu lương" ba trạng thái** (Có / Không / Chỉ khi khác 0) và cột trung gian ẩn — giải luôn phiếu lương cho persona Nhân viên.
- **Năm dòng tổng có sẵn và bất biến** (Tổng thu nhập, Tổng khấu trừ, Lương kỳ này, Tạm ứng, Thực lĩnh): khớp quyết định 2 (cột tạm ứng trừ vào tổng ngay đợt này).
- **Kho hệ thống + kích hoạt theo đơn vị**: Connext nên tạo sẵn danh mục hệ thống; công ty chỉ bật những mã cần dùng.

### 4.2 Cải tiến

- **Công thức có hiệu lực theo thời gian**: MISA không có phiên bản mẫu; sửa công thức là sửa cho mọi kỳ về sau và không truy vết được kỳ cũ. Connext cần mẫu / công thức có "hiệu lực từ kỳ" vì bảng lương đã duyệt bất biến (quyết định 5) và tham số pháp lý đổi giữa năm (rủi ro đã ghi).
- **Hệ số OT là tham số chính sách, không nhúng vào chuỗi công thức**: MISA để người dùng gõ `/8` và tự nhân hệ số trong công thức mẫu; Connext đã có OT.001–OT.005 nên thành phần "Lương làm thêm" phải đọc hệ số từ chính sách hiệu lực tại kỳ (quyết định 4), công thức chỉ còn `giờ thô × đơn giá giờ × hệ số`.
- **Biến chấm công gọn hơn**: MISA sinh 16 mã giờ làm thêm theo khung × loại ngày × hình thức. Connext chỉ cần ba cột thô `ot_hours_regular / dayoff / holiday` đã có, cộng thêm biến "giờ đêm" nếu PO chốt làm đêm (câu hỏi mở). Không nên tách mã theo tính chất lao động như `..._THU_VIEC`; tỷ lệ hưởng lương thử việc là một biến hồ sơ (`TY_LE_HUONG_LUONG`) nhân vào là đủ.
- **Đối tượng áp dụng của mẫu theo loại nhân sự và chế độ tính công**: MISA chỉ có đơn vị / vị trí / nhân viên. Connext cần thêm chiều "chế độ tính công" (Hành chính / Công nhật / Tự do — PST.001) để mẫu nông trường tự bắt đúng người; đồng thời chặn một người rơi vào hai mẫu trong cùng kỳ (câu hỏi mở còn treo).
- **Biến nghiệm thu và đơn giá đóng băng**: MISA chỉ có `SO_SAN_PHAM_THUC_TE × DON_GIA_SAN_PHAM` cấp người × kỳ; Connext có đơn giá đóng băng theo từng ca nên biến phải là tổng theo người × kỳ của `giờ_nghiệm_thu × applied_rate` và `sản_lượng × base_rate` do module lương cộng dồn từ dòng công ca (khoảng trống 18).
- **Mã và tên biến thuần ASCII, có ý nghĩa**: MISA cho phép `CĐP`, `KPCĐ_CONG_TY_DONG`; Connext nên ép mã không dấu để tránh lỗi công thức.
- **Phạm vi cộng tổng "Dưới quyền / Thuộc cơ cấu tổ chức"** là cơ chế đáng học cho khoán tập thể chia theo tổ (khoảng trống 8), nhưng nên làm ở giai đoạn sau.

### 4.3 Bỏ qua

- Trợ lý AI AVA tạo mẫu từ Excel / văn bản chính sách.
- Biến KPI, doanh số và điểm đánh giá (không có nguồn trong ERP Connext hiện tại).
- Bốn mẫu thang bảng lương cho khối nhà nước.
- Tách công theo ca / giờ song song với theo ngày; Connext đã chốt công định mức theo trọng số ca (FR-WS.001-20) nên chỉ cần một hệ theo ngày.
- Thành phần "Truy thu BHYT", "Thuế TNCN được hoàn", "Thuế TNCN khấu trừ thêm" ở lát đầu; đưa vào PIT khi làm quyết toán.

### 4.4 Gợi ý danh mục thành phần lương tối thiểu cho Connext

Nhóm biến đầu vào (loại "Hồ sơ", "Chấm công", "Nghiệm thu"; tính chất Khác; không hiện trên phiếu lương trừ khi ghi rõ):

| Mã gợi ý | Nguồn | Ghi chú |
|---|---|---|
| `LUONG_THOA_THUAN`, `LUONG_CO_BAN` | Hợp đồng CT.005 | PO chốt lương đóng BHXH lấy trường nào |
| `LUONG_DONG_BHXH` | Hợp đồng (tiền đề §8) | |
| `TY_LE_HUONG_LUONG` | Hợp đồng / hồ sơ | Thử việc 85 % |
| `SO_NGUOI_PHU_THUOC`, `PHUONG_PHAP_TINH_THUE` | Hồ sơ PF.001 (tiền đề §8) | Luỹ tiến / khấu trừ 10 % / không |
| `CONG_CHUAN`, `CONG_DI_LAM`, `CONG_PHEP_HUONG_LUONG`, `CONG_LE`, `CONG_NGHI_KHONG_LUONG`, `CONG_VANG` | `timesheet_period_rows` | Hiện trên phiếu lương: Có |
| `GIO_OT_NGAY_THUONG`, `GIO_OT_NGAY_NGHI`, `GIO_OT_NGAY_LE` | `timesheet_period_rows` | Giờ thô |
| `GIO_NGHIEM_THU`, `SAN_LUONG_NGHIEM_THU`, `TIEN_NGHIEM_THU_GIO`, `TIEN_NGHIEM_THU_SAN_LUONG` | Cộng dồn dòng công ca của PM | Lương giữ phép nhân |
| `SO_NGAY_TRONG_KY`, `THANG_TINH_LUONG` | Kỳ lương | Cho phụ cấp theo ngày và thưởng theo tháng |

Nhóm thu nhập (loại "Lương", tính chất Thu nhập, mỗi biến có cờ thuế và định mức):

- `LUONG_NGAY_CONG` = `LUONG_THOA_THUAN × TY_LE_HUONG_LUONG × (CONG_DI_LAM + CONG_PHEP_HUONG_LUONG + CONG_LE) / CONG_CHUAN` — mẫu văn phòng.
- `LUONG_NGHIEM_THU` = `TIEN_NGHIEM_THU_GIO + TIEN_NGHIEM_THU_SAN_LUONG` — mẫu nông trường / dự án.
- `LUONG_OT` = `Σ GIO_OT_{loại ngày} × HE_SO_OT_{loại ngày} × LUONG_THOA_THUAN / CONG_CHUAN / 8` — chỉ mẫu văn phòng; hệ số đọc từ chính sách OT hiệu lực; tách phần chịu thuế / miễn thuế theo PIT.
- `PHU_CAP_{mã ST}` — mỗi phụ cấp ST.001 một biến; đơn vị `DAY` nhân với công do PO chốt; cờ chịu thuế và định mức miễn thuế đặt tại đây.
- `THUONG`, `KHOAN_CONG_KHAC` — nhập tay theo kỳ (khoản cộng thủ công).

Nhóm khấu trừ (tính chất Khấu trừ, cờ "Giảm trừ khi tính thuế" với bảo hiểm):

- `BHXH_NLD`, `BHYT_NLD`, `BHTN_NLD` — công thức theo tham số SI hiệu lực × `LUONG_DONG_BHXH` (có trần).
- `BHXH_CTY`, `BHYT_CTY`, `BHTN_CTY` — tính chất Khác, không vào phiếu lương, phục vụ bảng kê và chi phí.
- `KHOAN_TRU_KHAC` — nhập tay (phạt, truy thu, hoàn trả).
- `THU_NHAP_CHIU_THUE`, `GIAM_TRU_GIA_CANH`, `THU_NHAP_TINH_THUE`, `THUE_TNCN` — công thức theo tham số PIT hiệu lực.
- `TAM_UNG` — cột trừ vào tổng, giá trị nhập tay đợt này (quyết định 2).

Nhóm tổng (bất biến, có sẵn trong mọi mẫu): `TONG_THU_NHAP`, `TONG_KHAU_TRU`, `LUONG_KY_NAY`, `THUC_LINH = LUONG_KY_NAY − TAM_UNG`; thêm `DIEU_CHINH_KY_TRUOC` cho phần bổ sung kỳ trước (quyết định 5) — điểm MISA không có.

Hai mẫu bảng lương tối thiểu: **Văn phòng** (Hành chính): biến chấm công + `LUONG_NGAY_CONG` + `LUONG_OT` + phụ cấp + bảo hiểm + thuế; **Nông trường / dự án** (Công nhật, Tự do): biến nghiệm thu + `LUONG_NGHIEM_THU` + phụ cấp theo ngày nếu có + thuế theo phương pháp PO chốt, không bảo hiểm nếu không thuộc diện tham gia.

## 5. Điểm chưa quan sát được

- Hộp gợi ý hàm khi gõ công thức, danh sách hàm đầy đủ, và nội dung tooltip "Theo công thức mặc định của chương trình".
- Danh sách trong popup "Chọn thành phần" (không tải xong) và cách tạo nhóm cột in hoa trong mẫu.
- Giá trị trạng thái khác "Đang theo dõi" / "Đang áp dụng" và hành vi khi ngừng theo dõi một thành phần đang được mẫu dùng.
- Cột ẩn của danh sách thành phần (Chịu thuế, Giảm trừ khi tính thuế, Định mức, Mô tả) và cấu hình cột.
