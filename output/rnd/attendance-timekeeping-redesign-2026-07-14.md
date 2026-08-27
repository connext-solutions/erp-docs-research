# R&D — Thiết kế lại hệ thống Chấm công (Chấm công · Lịch làm việc · Nghỉ lễ · Nghỉ phép)

## 1. Thông tin nghiên cứu

| | |
|---|---|
| **Ngày nghiên cứu** | 14/07/2026 |
| **Người nghiên cứu** | BA/PO — hieudt |
| **Bài toán** | Thiết kế lại 4 module (Chấm công, Lịch làm việc, Nghỉ lễ, Nghỉ phép) để đầu ra là **một bảng công duy nhất** — input cho module tính lương. |
| **Phạm vi** | Nghiệp vụ + kiến trúc dữ liệu ở mức R&D. Không phải SRS; không tham chiếu hiện trạng code/spec (chỉ đạo PO). |

## 2. Tóm tắt (Executive Summary)

- Doanh nghiệp cần hỗ trợ đồng thời **3 chế độ chấm công**: hành chính cố định, công khoán (làm xong việc là được về), và chấm công đa địa điểm với đơn giá theo công việc.
- Dữ liệu chấm công đến từ **nhiều nguồn song song**: app điện thoại có định vị GPS, máy chấm công tại chỗ (import file), và sửa tay của kế toán/giám sát.
- Nghiên cứu so sánh **3 phương án tổ chức nghiệp vụ**: (A) mỗi chế độ một luồng riêng, (B) một bộ máy hợp nhất 4 tầng, (C) xoay quanh import + hiệu chỉnh của kế toán.
- **Đề xuất: Phương án B** — Lịch làm việc là tầng *kế hoạch*, ghi nhận chấm công là tầng *sự kiện thô*, bảng công là tầng *suy ra tự động* rồi chốt 2 bước. Cùng nguyên lý với các hệ quản trị nhân sự lớn (SAP Time Management: đối chiếu giờ thực tế với lịch kế hoạch để tính ra kết quả công).
- Phương án B là phương án duy nhất cho phép **một người làm lẫn 2 chế độ trong cùng kỳ công** (ví dụ nhân viên chính thức xuống nông trường 1 tuần) mà không phải cộng tay 2 bảng.

## 3. Bối cảnh & Bài toán

### 3.1 Hiện trạng và cái giá đang trả

Theo khảo sát DongBac (26/01/2026, xem đề xuất tính năng DongBac):

- Bảng chấm công nằm rải rác dưới dạng file Excel trên nhiều máy chấm công ở nhiều địa điểm. Kế toán mất nhiều thời gian tổng hợp cuối kỳ.
- Máy chấm công dễ bị lách: nhân công chấm xong rời đi nơi khác hoặc không thực sự làm việc.
- Giao việc khoán bằng miệng, không có chứng từ hoàn thành. Cuối tháng tính lương khoán thường tranh cãi vì không ai chứng minh được tổ đã làm gì, làm đến đâu.
- Kế toán vẫn phải đối chiếu thủ công với giám sát/người làm để ra bảng công cuối cùng.

### 3.2 Ba chế độ chấm công phải hỗ trợ

| # | Chế độ | Mô tả | Đơn vị ghi công |
|---|---|---|---|
| 1 | **Hành chính** | 8h–17h hoặc 9h–18h, nghỉ trưa, thứ 2–thứ 6 (một số công ty làm nửa hoặc cả thứ 7). | Công theo ngày (0.5 / 1) |
| 2 | **Công khoán** | Checkin/checkout trong khung giờ của ngày; hoàn thành công việc là được về. Đủ công khi **có mặt hợp lệ VÀ được giám sát nghiệm thu** (ảnh + khối lượng). Không nghiệm thu = không tính công. | Công + sản lượng nghiệm thu |
| 3 | **Đa địa điểm** | Công nhân nông trường/công trường làm ở nhiều địa điểm theo từng ca; mỗi địa điểm có các công việc với đơn giá khác nhau. Lương phụ thuộc công việc làm trong ca đó. | Giờ/ca gắn công việc + đơn giá |

### 3.3 Các quyết định nghiệp vụ đã chốt với PO (14/07/2026)

Các điểm sau là **ràng buộc đầu vào** của thiết kế, không phải phương án để so sánh:

1. **Đơn vị bảng công hỗn hợp theo chế độ** (như bảng trên). Module lương đọc theo loại lương của từng người.
2. **Công khoán cần nghiệm thu**: có mặt hợp lệ + giám sát nghiệm thu mới tính đủ công.
3. **Đa địa điểm: lịch phân công trước + điều chỉnh thực tế** — tổ trưởng xếp lịch (người–ca–địa điểm–công việc–đơn giá) trước; lúc checkin hệ thống đối chiếu GPS; tổ trưởng được điều chỉnh thực tế trong ngày; bảng công ghi theo thực tế.
4. **Máy chấm công là nguồn song song** — app GPS + file máy chấm công cùng đổ về một bảng công, khớp theo mã nhân viên + ngày; mỗi bản ghi đánh dấu nguồn (app / máy / import / sửa tay); lệch nguồn thì kế toán đối chiếu với giám sát.
5. **Chốt công 2 bước**: giám sát/tổ trưởng xác nhận bảng công tổ mình → kế toán rà soát và chốt (khoá). Sau khoá chỉ mở lại có kiểm soát, có ghi vết. Nhân viên tự xem thống kê hằng ngày nên cuối kỳ không cần bước xem lại của nhân viên; nhân viên chỉ cần xem bảng lương (bảng lương sẽ liên kết module Dự án — đánh giá công việc — và Tài chính — thuế; ngoài phạm vi đợt này).
6. **Phủ 3 nhóm lao động**: (a) nhân viên chính thức có hợp đồng lao động; (b) lao động thời vụ công ty tuyển trực tiếp; (c) **công nhân của nhà thầu — chấm công/nghiệm thu chỉ để đối soát khối lượng với nhà thầu, KHÔNG vào bảng lương công ty**.
7. **Nghỉ lễ / nghỉ phép: chính sách gắn vào người, không gắn vào lịch hay loại hợp đồng** — khi tạo một loại nghỉ lễ/nghỉ phép, người thiết lập chọn **đối tượng áp dụng** (phòng ban, chức vụ, hoặc chỉ định từng người).
8. **Giờ làm thêm (OT) tách khỏi công**: thống kê cùng bảng công nhưng không cộng/trừ vào công. Chia 3 loại: **OT ngày thường / OT cuối tuần / OT ngày lễ**, tính bằng công thức riêng với **đơn giá theo công việc** (ví dụ việc A 25.000đ/giờ, việc B 30.000đ/giờ). Đi muộn/về sớm cũng thống kê riêng, không trừ công.

### 3.4 Danh mục chế độ làm việc khác cần dự phòng (PO có thể đã bỏ sót)

Đối chiếu danh mục lịch làm việc phổ biến trong các phần mềm quản trị nhân sự (Parim, Factorial, Agendrix) và đặc thù nông nghiệp:

| Chế độ | Có gặp ở khách hàng nông nghiệp xuất khẩu? | Khuyến nghị |
|---|---|---|
| **Ca kíp xoay (3 ca 4 kíp)** | `[Giả định]` Có — nhà máy xử lý/đóng gói chạy liên tục mùa cao điểm. | **Hỗ trợ ngay từ thiết kế** (mẫu lịch xoay theo chu kỳ). |
| **Ca đêm qua ngày (crossDay)** | `[Giả định]` Có — ca 22h–6h ở nhà máy/kho lạnh; luật quy định giờ đêm 22h–6h phụ cấp tối thiểu 30%. Cần PO xác nhận (Open Question 4). | **Hỗ trợ ngay** — checkout rơi sang ngày hôm sau phải gắn về ca của ngày bắt đầu. |
| **Nghỉ giữa ca / ăn ca** | Có — quyết định giờ công thực tính. | Khai báo trong mẫu ca (giờ nghỉ trừ khỏi giờ làm). |
| **Nghỉ bù – làm bù** | Có — làm ngày lễ đổi ngày nghỉ khác; làm bù thứ 7 sau kỳ nghỉ dài theo lịch nhà nước. | Hỗ trợ ở giai đoạn sau; ghi nhận như một loại ngày đặc biệt trên lịch. |
| **Lịch mùa vụ** | Có — nông trường tăng 30–50% nhân lực 2–3 tháng/năm, khung giờ thu hoạch khác ngày thường. | Mẫu lịch có hiệu lực theo khoảng thời gian (từ ngày – đến ngày). |
| **Giờ linh hoạt (flex + khung giờ lõi)** | Ít — khối văn phòng có thể cần sau. | Không làm đợt này; mô hình khung giờ khoán đã bao được một phần. |
| **Bán thời gian theo giờ** | Có thể — lao động thời vụ tính giờ. | Đã bao bởi chế độ đa địa điểm (ghi theo giờ × đơn giá). |
| **Làm từ xa / hybrid** | Không thực tế với hiện trường; văn phòng có thể cần. | Ngoài phạm vi; checkin app không ràng buộc GPS là đủ. |
| **Trực / on-call** | Hiếm. | Ngoài phạm vi. |

### 3.5 Ràng buộc pháp lý (Bộ luật Lao động 2019) hệ thống phải phản ánh

- Lương làm thêm tối thiểu **150%** ngày thường, **200%** ngày nghỉ hằng tuần, **300%** ngày lễ/ngày nghỉ có hưởng lương (Điều 98) — khớp quyết định chia OT 3 loại ở §3.3.
- Làm đêm (22h–6h) hưởng thêm tối thiểu **30%**; làm thêm ban đêm cộng thêm **20%**.
- Trần giờ làm thêm: **≤ 12 giờ/ngày, ≤ 40 giờ/tháng, ≤ 200 giờ/năm** (một số ngành đến 300 giờ/năm, phải thông báo sở lao động). Hệ thống cần cảnh báo khi chạm trần.
- Nghỉ lễ **11 ngày/năm** hưởng nguyên lương (Điều 112); phép năm **12 ngày** điều kiện bình thường, +1 ngày cho mỗi 5 năm thâm niên (Điều 113–114).
- Trả lương theo **sản phẩm** và **khoán** là hình thức hợp pháp (Điều 96) — nền tảng pháp lý cho chế độ công khoán.

### 3.6 Tiêu chí thành công

1. Một bảng công duy nhất cho mọi chế độ, mọi nhóm lao động — kế toán không còn gộp tay nhiều file Excel.
2. Nhân viên làm lẫn 2 chế độ trong một kỳ vẫn ra đúng một dòng bảng công.
3. Kế toán thấy được **nguồn gốc từng số liệu** (app / máy / import / sửa tay) và các điểm lệch cần đối chiếu.
4. Bảng công chốt xong là input chạy lương được ngay, không cần bảng phụ.

## 4. Nguồn tham khảo

**Nội bộ:**
- Đề xuất tính năng DongBac — `output/proposals/DongBac-ERP-Feature-Proposal.md` (khảo sát 26/01/2026: nỗi đau máy chấm công, lương khoán, tổng hợp Excel).
- Q&A chốt nghiệp vụ với PO ngày 14/07/2026 (8 quyết định tại §3.3).

**Bên ngoài:**
- SAP Time Management — nguyên lý đối chiếu giờ thực tế với lịch kế hoạch: [Time Evaluation Driver RPTIME00 (SAP Learning)](https://learning.sap.com/courses/time-management-in-sap-hcm-for-s-4hana-1/concept-of-the-time-evaluation-driver-rptime00), [Basics of Time Management (SAP Help)](https://help.sap.com/docs/SUPPORT_CONTENT/erphcm/3354687261.html), [Evaluating Time Data (SAP Learning)](https://learning.sap.com/courses/business-processes-in-sap-hcm-on-s-4hana/evaluating-time-data).
- Luật lao động VN: [Tiền lương làm thêm giờ (Thư viện Pháp luật)](https://thuvienphapluat.vn/lao-dong-tien-luong/tien-luong-lam-them-gio-cua-nguoi-lao-dong-duoc-tinh-the-nao-3024.html), [05 quy định về làm thêm giờ tại BLLĐ 2019](https://thuvienphapluat.vn/chinh-sach-phap-luat-moi/vn/ho-tro-phap-luat/tu-van-phap-luat/31025/05-quy-dinh-ve-lam-them-gio-tai-bo-luat-lao-dong-2019-nld-can-biet), [Quy định nghỉ phép năm (LuatVietnam)](https://luatvietnam.vn/lao-dong-tien-luong/quy-dinh-ve-nghi-phep-tu-562-26983-article.html), [Tính lương ngày lễ tết (Thư viện Pháp luật)](https://thuvienphapluat.vn/lao-dong-tien-luong/quy-dinh-tinh-luong-ngay-le-tet-theo-bo-luat-lao-dong-moi-nhat-the-nao-35965.html), [Nguyên tắc trả lương — Điều 96 (Luật An Nam)](https://luatannam.vn/lao-dong/nguyen-tac-tra-luong-cho-nguoi-lao-dong-theo-quy-dinh-moi).
- Danh mục kiểu lịch làm việc: [18 Types of Work Schedules (Parim)](https://www.parim.co/blog/types-of-work-schedules), [Work Shifts: 10 Types (Factorial)](https://factorialhr.com/blog/work-shifts/), [6 Most Popular Shift Patterns (Agendrix)](https://www.agendrix.com/blog/shift-patterns).
- Định dạng dữ liệu máy chấm công: [ZKTime.Net 3.0 User Manual (PDF)](https://zkteco.com.hk/download/ZKTime.net3.0%20Software%20User%20Manual%20V1.0.pdf), [Configure ZKTeco Attendance Management (Trimatrik)](https://www.trimatrikbd.com/configure-zkteco-attendance-management), [zk_excel — script export dữ liệu ZK ra Excel (GitHub)](https://github.com/mksarifo/zk_excel).

## 5. Các phương án (Options Analysis)

### Phương án A — "Ba chế độ, ba luồng riêng"

**Mô tả.** Mỗi chế độ là một phân hệ chấm công độc lập: chấm công hành chính (như phần mềm chấm công văn phòng), chấm công khoán (gắn nghiệm thu), chấm công hiện trường (roster + GPS). Mỗi phân hệ ra một bảng công riêng; cuối kỳ gộp 3 bảng thành file tổng cho kế toán.

**Cách vận hành.** Người dùng được gán vào đúng một phân hệ. Nghỉ lễ/nghỉ phép phải khai báo cách áp vào từng phân hệ. Luồng chốt công chạy riêng cho từng phân hệ rồi mới gộp.

**Ưu điểm:**
- Mỗi phân hệ đơn giản, dễ hiểu, dễ làm trước phân hệ dễ nhất.
- Sự cố ở một chế độ không ảnh hưởng chế độ khác.

**Nhược điểm:**
- Nghỉ lễ, nghỉ phép, chốt công, import máy chấm công phải xây và bảo trì **3 lần**.
- Người làm lẫn 2 chế độ trong một kỳ (nhân viên chính thức xuống nông trường 1 tuần) bị tách thành 2 bảng, kế toán lại phải cộng tay — tái diễn đúng nỗi đau tổng hợp Excel hiện tại.
- Thêm chế độ mới (ca kíp xoay, mùa vụ) = thêm một phân hệ thứ 4.

**Rủi ro:** quy tắc lễ/phép/chốt trôi lệch nhau giữa 3 phân hệ theo thời gian.

**Effort:** XL (3 luồng × đủ vòng đời). **Độ phù hợp: Thấp** — vi phạm tiêu chí thành công #1 và #2.

### Phương án B — "Bộ máy hợp nhất 4 tầng: Lịch là kế hoạch, chấm công là sự kiện, bảng công là kết quả suy ra" *(đề xuất)*

**Mô tả.** Một đường ống duy nhất cho mọi chế độ, tách làm 4 tầng. Chế độ chấm công chỉ là **thuộc tính của mẫu lịch**, không phải phân hệ riêng. Đây là nguyên lý các hệ quản trị nhân sự lớn đã kiểm chứng: SAP Time Management đối chiếu "thời gian thực tế" (time events) với "lịch làm việc kế hoạch" (work schedule) để tính ra kết quả công và các loại giờ hưởng lương.

**Bốn tầng:**

| Tầng | Vai trò | Thành phần chính |
|---|---|---|
| **1. Danh mục & chính sách** | Dữ liệu nền dùng chung | Địa điểm làm việc (kèm vùng GPS); danh mục công việc + đơn giá theo giờ; loại nghỉ lễ + loại nghỉ phép (mỗi loại chọn **đối tượng áp dụng**: phòng ban / chức vụ / chỉ định người); chính sách OT 3 loại; nhóm lao động (chính thức / thời vụ / nhà thầu). |
| **2. Lịch làm việc (kế hoạch)** | Trả lời "hôm nay người này đáng lẽ làm gì, ở đâu, việc gì" | Mẫu lịch theo chế độ: **cố định** (hành chính, có nghỉ trưa, cấu hình thứ 7), **khung giờ khoán** (giờ sớm nhất – muộn nhất trong ngày), **phân ca hiện trường** (ca – địa điểm – công việc – đơn giá cho từng người, tổ trưởng xếp trước, sửa được trong ngày), **ca xoay** (chu kỳ 3 ca 4 kíp), cờ **ca qua đêm**. Mẫu lịch có hiệu lực theo khoảng thời gian (phục vụ mùa vụ). |
| **3. Ghi nhận (sự kiện thô)** | Gom mọi lần chấm về một chỗ, không phán xét | Mỗi sự kiện = mã nhân viên + thời điểm + vào/ra + toạ độ (nếu có) + ảnh (nếu có) + **nguồn** (app / máy chấm công / import / sửa tay). File máy chấm công (Excel/CSV, phổ biến định dạng ZKTeco: mã NV + thời điểm thô) được nhập qua bước xem trước; sự kiện nhập vào nằm chung kho với sự kiện từ app. |
| **4. Bảng công (kết quả suy ra + chốt)** | Mỗi người × mỗi ngày một dòng kết quả, hệ thống tự tính lại khi dữ liệu nguồn đổi | Đối chiếu sự kiện × lịch × lễ × phép × nghiệm thu → ra: công (0/0.5/1), giờ theo từng ca-công việc, sản lượng nghiệm thu, giờ OT theo 3 loại, phút đi muộn/về sớm, cờ lệch nguồn cần đối chiếu. Cuối kỳ tổng hợp thành bảng công kỳ và chạy luồng chốt 2 bước. |

**Cách từng chế độ chạy trên cùng đường ống:**

- **Hành chính:** lịch cố định + cặp sự kiện vào/ra (app hoặc máy) → đủ cặp trong ngày làm việc = 1 công; thiếu vế thì đánh cờ cho giám sát xử lý. Đi muộn/về sớm tính bằng phút so với lịch, chỉ thống kê.
- **Khoán:** lịch khung giờ + cặp sự kiện trong khung + **bản ghi nghiệm thu của giám sát** (ảnh + khối lượng, có vị trí) → đủ cả hai điều kiện = đủ công; có mặt nhưng chưa nghiệm thu = dòng công ở trạng thái "chờ nghiệm thu", không tự thành công.
- **Đa địa điểm:** lịch phân ca (người–ca–địa điểm–công việc–đơn giá) + checkin đối chiếu vùng GPS của địa điểm → giờ làm của ca gắn đúng công việc và đơn giá; tổ trưởng đổi phân công trong ngày thì dòng kết quả tính lại theo thực tế.
- **Nghỉ lễ:** ngày lễ áp cho đúng đối tượng của loại lễ đó; người thuộc đối tượng không bị tính vắng; đi làm ngày lễ → giờ rơi vào loại **OT lễ**.
- **Nghỉ phép:** đơn phép đã duyệt tự ghi vào dòng ngày tương ứng (cả ngày/nửa ngày); loại phép quyết định có hưởng lương hay không theo đối tượng áp dụng.
- **Ba nhóm lao động:** cùng bảng công; riêng công nhân nhà thầu mang cờ "đối soát nhà thầu" — xuất báo cáo đối soát khối lượng theo nhà thầu, **không** đổ sang bảng lương.

**Vòng đời bảng công kỳ:** `Nháp (tự tính liên tục)` → `Giám sát đã xác nhận (theo từng tổ)` → `Đã chốt (kế toán khoá)`. Mọi sửa đổi sau khi giám sát xác nhận đều ghi vết (ai, lúc nào, giá trị cũ/mới). Mở lại sau chốt cần kế toán thao tác có lý do, có ghi vết.

**Giao diện bàn giao sang module lương** (mỗi người × mỗi kỳ):

| Nhóm cột | Nội dung |
|---|---|
| Công | Số công chuẩn của kỳ; công thực tế; công phép hưởng lương; công lễ hưởng lương; công chờ nghiệm thu (nếu còn = chưa chốt được) |
| Giờ theo công việc | Từng cặp (công việc, số giờ, đơn giá hiệu lực) — phục vụ lương hiện trường |
| Sản lượng khoán | Khối lượng nghiệm thu theo từng việc khoán |
| Giờ OT | 3 cột: OT ngày thường / OT cuối tuần / OT ngày lễ (kèm công việc để áp đơn giá) |
| Thống kê | Tổng phút đi muộn/về sớm (không trừ công — công thức xử lý nằm ở module lương) |
| Phân loại | Nhóm lao động; công nhân nhà thầu tách sang báo cáo đối soát, không vào bảng lương |

**Ưu điểm:**
- Lễ / phép / chốt công / import / đối soát nguồn xây **một lần** dùng cho mọi chế độ.
- Một người lẫn 2 chế độ trong kỳ vẫn ra một dòng bảng công (tiêu chí #2).
- Thêm chế độ mới = thêm một kiểu mẫu lịch, không đụng tầng ghi nhận và tầng bảng công.
- Dữ liệu thô không bao giờ bị ghi đè — sửa tay là một sự kiện mới có ghi vết, phục vụ đối soát và chống gian lận.

**Nhược điểm / Rủi ro:**
- Phải thiết kế kỹ tầng 4 (bộ quy tắc suy ra kết quả) ngay từ đầu; sai quy tắc là sai hàng loạt.
- Khối lượng đặc tả ban đầu lớn hơn A và C.

**Effort:** L (một đường ống, 4 tầng; ít hơn tổng của A). **Độ phù hợp: Cao** — thoả cả 4 tiêu chí thành công và cả 8 quyết định đã chốt.

### Phương án C — "Xoay quanh import: bảng công của kế toán"

**Mô tả.** Coi file export từ máy chấm công là nguồn chính. Hệ thống là công cụ để kế toán nhập file, hiệu chỉnh sau khi hỏi giám sát, và chốt. App điện thoại chỉ bổ trợ ở nơi không có máy; nghiệm thu và phân ca quản lý ngoài hệ thống hoặc tối giản.

**Ưu điểm:**
- Bám sát cách kế toán đang làm — dễ đưa vào dùng, chi phí xây thấp nhất, ra bảng công sớm nhất.

**Nhược điểm:**
- Không giải quyết gian lận chấm công (không GPS, không nghiệm thu tại chỗ) — nỗi đau chính trong khảo sát vẫn còn nguyên.
- Không có tầng kế hoạch → không tự phát hiện "vắng so với lịch", không tự phân loại OT cuối tuần/lễ theo lịch từng người.
- Đơn giá theo công việc của ca hiện trường phải nhập tay — sai sót cao khi 30–50% nhân lực tăng vụ.

**Effort:** M. **Độ phù hợp: Thấp–Trung bình** — chỉ phù hợp làm bước quá độ.

## 6. Bảng so sánh

| Tiêu chí | A — 3 luồng riêng | B — Hợp nhất 4 tầng | C — Xoay quanh import |
|---|---|---|---|
| Effort xây dựng | XL (mọi thứ × 3) | L | M |
| Chi phí bảo trì lâu dài | Cao (3 nơi sửa) | Thấp (1 đường ống) | Trung bình (hiệu chỉnh tay tăng theo quy mô) |
| Người làm lẫn 2 chế độ / kỳ | Không đạt (2 bảng, cộng tay) | Đạt (1 dòng) | Không đạt |
| Chống gian lận (GPS, nghiệm thu, ghi vết nguồn) | Đạt từng phần | Đạt | Không đạt |
| Truy nguồn từng số liệu (app/máy/sửa tay) | Mỗi phân hệ một kiểu | Thống nhất | Chỉ có import + sửa tay |
| Thêm chế độ mới (ca xoay, mùa vụ) | Xây phân hệ mới | Thêm kiểu mẫu lịch | Không hỗ trợ |
| Khớp 8 quyết định đã chốt (§3.3) | Khớp 5/8 | Khớp 8/8 | Khớp 3/8 |
| Rủi ro chính | Quy tắc trôi lệch giữa 3 phân hệ | Bộ quy tắc suy ra phải đúng từ đầu | Nỗi đau khảo sát còn nguyên |

## 7. Đề xuất & Lý do

**Đề xuất: Phương án B — Bộ máy hợp nhất 4 tầng.**

Lý do (từ bảng so sánh):

1. Là phương án duy nhất khớp **cả 8 quyết định nghiệp vụ đã chốt** — đặc biệt: merge nhiều nguồn có đánh dấu nguồn, chốt 2 bước, đơn vị công hỗn hợp, và OT tách riêng 3 loại.
2. Là phương án duy nhất cho **một người làm lẫn nhiều chế độ** ra đúng một dòng bảng công — loại bỏ tận gốc việc kế toán gộp tay nhiều bảng.
3. Nghỉ lễ, nghỉ phép, chốt công, import chỉ xây **một lần**; chi phí bảo trì thấp nhất về dài hạn dù đặc tả ban đầu nhiều hơn.
4. Nguyên lý "đối chiếu thực tế với kế hoạch" đã được kiểm chứng ở các hệ quản trị nhân sự lớn (SAP Time Management) — giảm rủi ro thiết kế sai mô hình.
5. Mở đường cho các chế độ chưa làm ngay (ca kíp xoay, nghỉ bù, lịch mùa vụ): chỉ thêm kiểu mẫu lịch ở tầng 2.

**Khi nào B không phù hợp:** nếu cần bảng công chạy được trong vài tuần cho một khách nhỏ chỉ có máy chấm công, thì C là bước quá độ chấp nhận được — nhưng phải coi là tính năng "nhập bảng công" nằm **trong** tầng 3 của B, không phải hệ riêng.

## 8. Next Steps

1. PO duyệt phương án B và trả lời Open Questions (§10) — ưu tiên câu 1 (công thức OT) và câu 4 (ca qua đêm) vì ảnh hưởng cấu trúc dữ liệu.
2. Ghi lại các quyết định Q&A + kết quả R&D này thành mục library `library/hrm/attendance/` (chạy `/library-builder`) làm nền cho người viết spec.
3. Viết bộ SRS mới theo 4 tầng (dùng `/write-srs-spec`), thứ tự đề xuất: tầng 1 danh mục → tầng 2 mẫu lịch → tầng 3 ghi nhận + import → tầng 4 bảng công + chốt. Nghỉ lễ/nghỉ phép đặc tả lại theo cơ chế "đối tượng áp dụng".
4. Xin DongBac một file export thật từ máy chấm công đang dùng để chốt bước nhập file (map cột, xem trước, xử lý trùng).

## 9. Rủi ro

| Rủi ro | Khả năng xảy ra | Mức tác động | Cách giảm thiểu |
|---|---|---|---|
| Lệch giữa nguồn app và máy chấm công cùng một người một ngày | Cao | Trung bình | Quy tắc merge mặc định (lấy giờ vào sớm nhất, giờ ra muộn nhất trong cùng ca); lệch quá ngưỡng thì đánh cờ cho kế toán đối chiếu giám sát thay vì tự quyết. |
| Giám sát nghiệm thu trễ làm công khoán treo ở "chờ nghiệm thu", chặn chốt kỳ | Cao | Cao | Nhắc việc tự động cho giám sát; báo cáo tồn "chờ nghiệm thu" trước ngày chốt; quy định thời hạn nghiệm thu trong ngày làm việc kế tiếp. |
| Đơn giá công việc thay đổi giữa kỳ | Trung bình | Cao | Đơn giá có hiệu lực theo khoảng thời gian; dòng bảng công lưu đơn giá tại thời điểm làm, không lấy đơn giá hiện hành. |
| Ca qua đêm gắn sai ngày công (checkout 2h sáng tính sang ngày sau) | Trung bình | Cao | Cờ ca qua đêm trên mẫu ca; sự kiện ra ban đêm tự tìm ca mở của ngày hôm trước. |
| Khiếu nại số công sau khi kế toán đã khoá kỳ | Trung bình | Trung bình | Luồng mở lại có kiểm soát: kế toán mở, lý do bắt buộc, ghi vết đầy đủ, tự tính lại rồi khoá lại. |
| File máy chấm công sai định dạng / trùng lần chấm | Cao | Thấp | Bước xem trước bắt buộc khi nhập; loại trùng theo (mã NV, thời điểm); báo lỗi theo từng dòng, không chặn cả file. |
| Trần OT theo luật bị vượt mà không ai biết (40 giờ/tháng, 200–300 giờ/năm) | Trung bình | Cao | Bộ đếm OT luỹ kế theo người; cảnh báo giám sát + nhân sự khi chạm 80% trần. |

## 10. Open Questions

1. **Công thức OT:** hệ số 150% / 200% / 300% nhân với đơn giá của công việc trong ca OT, hay với lương cơ bản của người đó? Giờ OT có cần được duyệt trước (đơn OT) rồi mới vào thống kê, hay ghi nhận thực tế rồi giám sát xác nhận sau?
2. **Khung giờ khoán:** ai định nghĩa khung giờ (nhân sự cấu hình theo tổ, hay tổ trưởng)? Có yêu cầu số giờ có mặt tối thiểu không, hay chỉ cần cặp vào/ra hợp lệ + nghiệm thu?
3. **Nghỉ phép nửa ngày / theo giờ** có áp dụng cho chế độ đa địa điểm không (nghỉ 1 ca trong ngày nhiều ca thì ghi thế nào)?
4. **Ca đêm qua ngày** hiện có thật ở nhà máy/kho lạnh DongBac không? Nếu có, phụ cấp đêm 30% tính ở module lương hay cần cột giờ đêm riêng trên bảng công?
5. **Máy chấm công thực tế của DongBac:** hãng gì, file export có những cột nào? (Cần 1 file mẫu thật trước khi đặc tả bước nhập.)
6. **Đối soát nhà thầu:** báo cáo khối lượng đối soát của công nhân nhà thầu thuộc module Nhà thầu (CTR) hay Tài chính (FM)? Chu kỳ đối soát theo kỳ công hay theo hợp đồng thầu?
7. **Nghỉ bù – làm bù** (đi làm lễ đổi ngày nghỉ, làm bù thứ 7): làm ngay đợt này hay giai đoạn sau? Ảnh hưởng cách phân loại OT cuối tuần.
8. **Ngày công chuẩn của kỳ** (mẫu số tính lương tháng): cố định 26, hay theo lịch thực tế của từng người từng tháng?
