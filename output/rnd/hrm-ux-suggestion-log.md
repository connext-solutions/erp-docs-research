# Sổ góp ý UX theo màn — HRM (sổ sống, cập nhật theo từng đợt thiết kế)

## 1. Thông tin

| | |
|---|---|
| **Lập sổ** | 20/08/2026 — mọi góp ý UX được thống kê và phân loại theo từng màn, không đưa thẳng vào wireframe; PO duyệt từng góp ý, việc vẽ làm ở đợt riêng. |
| **Phân loại** | Bố cục · Thao tác · Điều hướng · Hiển thị dữ liệu · Nghiệp vụ/phân quyền |
| **Trạng thái** | Đề xuất (chưa hỏi/chưa quyết) · Đang hỏi · **Duyệt** (chờ vẽ) · **Đã vẽ** · **Bác** (kèm lý do) |
| **Liên quan** | [Khảo sát UI/UX HRM 19/08](./hrm-ui-refactor-audit-2026-08-19.md) — bối cảnh và bảng bố cục gốc |

## 2. Quy tắc nghiệp vụ đã chốt khi rà góp ý (đầu vào cho SRS sau này)

**Cách tính công khi bản ghi chấm công thiếu dữ liệu:**
1. Thiếu giờ vào hoặc giờ ra → công của ca đó = 0, coi như không đi làm.
2. Chưa chấm công cả ngày → công = 0, coi như không đi làm.
3. Giờ vào/ra ngoài khung cho phép → không xảy ra từ máy chấm (đã chặn); chỉ có thể xuất hiện qua thao tác sửa công.
4. Phủ đủ các ca cần thiết → tính đủ công như bình thường.

→ Hệ quả thiết kế: **không cần luồng "rà lỗi chấm công"** — mọi trạng thái đều đã có nghĩa trên bảng công; việc sửa bản ghi chỉ phát sinh khi nhân viên khiếu nại. Nhãn "Lỗi chấm công" trong chú giải màu hiện tại nên hiểu là "ngày công 0 do thiếu dữ liệu", không phải lỗi chờ xử lý.

## 3. Sổ góp ý theo màn

### ① Bảng chấm công — người dùng chính: Chuyên viên nhân sự (phụ: Trưởng phòng nhân sự)

| # | Góp ý | Phân loại | Trạng thái |
|---|---|---|---|
| 1.1 | Bấm ô ngày mở hộp thoại sửa bản ghi (thay vì chuyển sang xem theo ngày) | Thao tác | **Đã vẽ** |
| 1.2 | Bấm tên nhân sự mở màn chi tiết chấm công của người đó | Điều hướng | **Đã vẽ** |
| 1.3 | Ghim cột tên nhân sự khi cuộn ngang qua các ngày | Hiển thị dữ liệu | **Duyệt** 20/08 — chờ vẽ |
| 1.4 | Lọc nhanh "Chỉ hiện lỗi chấm công" kèm chip đếm | Thao tác | **Bác** 20/08 — không tồn tại hàng đợi lỗi cần rà (quy tắc §2); sửa công chỉ phát sinh từ khiếu nại |
| 1.5 | Nút "Lưu và sang lỗi kế tiếp" trong hộp thoại sửa | Thao tác | **Bác** 20/08 — cùng lý do 1.4 |

### ② Chi tiết chấm công một nhân sự — người dùng chính: Chuyên viên nhân sự

| # | Góp ý | Phân loại | Trạng thái |
|---|---|---|---|
| 2.1 | Nút ‹ trước / sau › chuyển nhanh sang nhân sự kế tiếp trong danh sách đang lọc | Điều hướng | Đang hỏi |

### ③ Phân công lịch làm việc — người dùng chính: Chuyên viên nhân sự

| # | Góp ý | Phân loại | Trạng thái |
|---|---|---|---|
| 3.1 | Hộp thoại Tạo phân công có liên kết sang "Danh sách lịch làm việc" khi thiếu lịch mẫu | Điều hướng | **Đã vẽ** |
| 3.2 | "Sao chép phân công kỳ trước" trong hộp thoại Tạo phân công | Thao tác | Đang hỏi |

### ④ Danh sách lịch làm việc — người dùng chính: Trưởng phòng nhân sự

| # | Góp ý | Phân loại | Trạng thái |
|---|---|---|---|
| 4.1 | Giữ trang tạo/sửa riêng (form 2 cột: thông tin ca · quy tắc chấm công) | Bố cục | **Đã vẽ** |

### ⑤ Lịch nghỉ lễ — người dùng chính: Trưởng phòng nhân sự

| # | Góp ý | Phân loại | Trạng thái |
|---|---|---|---|
| 5.1 | Thêm/sửa bằng hộp thoại giữa màn (giữ hiện trạng) | Bố cục | **Đã vẽ** |

### ⑥ Loại phép nghỉ — người dùng chính: Chuyên viên nhân sự

| # | Góp ý | Phân loại | Trạng thái |
|---|---|---|---|
| 6.1 | Tạo/sửa bằng panel trượt phải (slideover) | Bố cục | **Đã vẽ** |
| 6.2 | Chuyên viên nhân sự có quyền thêm/sửa loại phép nghỉ (không chỉ Trưởng phòng) | Nghiệp vụ/phân quyền | **Duyệt** 20/08 — đưa vào phân quyền khi viết SRS |

### ⑦ Phép tồn — người dùng chính: Chuyên viên nhân sự

_Chưa có góp ý mới (giữ bố cục hiện tại: bảng + mở trang chi tiết từng người; không liên kết chéo sang Loại phép nghỉ)._

### Chung (mọi màn / khung ứng dụng)

| # | Góp ý | Phân loại | Trạng thái |
|---|---|---|---|
| C.1 | Phiên đăng nhập hết hạn quá nhanh (2 lần trong ~10 phút khảo sát) | Nghiệp vụ/khác | Đề xuất (ghi nhận từ khảo sát 19/08) |
| C.2 | Popup mời cài ứng dụng che màn lặp lại nhiều lần trong một phiên | Hiển thị dữ liệu | Đề xuất (ghi nhận từ khảo sát 19/08) |

## 4. Cách dùng sổ

- Interview thiết kế (`/interview-me`) đề xuất cải tiến → hỏi PO → ghi vào đây với trạng thái PO trả lời. **Không vẽ góp ý chưa Duyệt.**
- Trước mỗi đợt vẽ: lọc các dòng **Duyệt** của những màn trong đợt → đưa vào bảng bố cục giao agent vẽ → sau khi vẽ chuyển trạng thái **Đã vẽ**.
- Góp ý dạng nghiệp vụ/phân quyền (như 6.2) đồng thời là đầu vào cho SRS của màn đó.
