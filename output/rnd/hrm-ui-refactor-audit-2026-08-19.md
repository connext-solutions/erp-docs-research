# Khảo sát UI/UX module HRM — bức tranh bố cục hiện tại + đề xuất refactor

## 1. Thông tin

| | |
|---|---|
| **Ngày** | 19/08/2026 |
| **Người khảo sát** | BA/PO — hieudt (đi trực tiếp trên site chạy thật, tài khoản System Administrator) |
| **Bài toán** | Refactor UI/UX toàn dự án, HRM trước: Cài đặt đang ôm nghiệp vụ (Phòng ban / Chức vụ / cấu hình chấm công), liên kết giữa các màn gãy (bấm record ở view tháng bị chuyển view thay vì mở sửa). Cần bức tranh bố cục mọi màn + đề xuất IA/UX mới trước khi vẽ lại wireframe từng submodule. |
| **Phạm vi** | Toàn bộ màn trong app HRM (`erp.connect-solutions.it.com`): 9 màn nghiệp vụ + 11 màn Cài đặt. Sơ đồ: [AS-IS](./diagrams/hrm-ui/hrm-sitemap.as-is.flowchart.mmd) · [TO-BE đề xuất](./diagrams/hrm-ui/hrm-sitemap.to-be.flowchart.mmd) |
| **Bước kế** | GATE A — interview chốt IA sidebar mới → vẽ wireframe submodule **Chấm công** đầu tiên (PO đã chốt 19/08). |

## 2. Bố cục hiện tại — từng màn

Chú thích cột **Chi tiết**: cách màn mở nội dung con — `navigate` (sang trang riêng) · `modal` (hộp giữa màn) · `slideover` (panel trượt phải) · `popover` (bóng nổi tại chỗ).

### 2.1 Màn nghiệp vụ (sidebar)

| Màn | Route | Bề mặt chính | Chi tiết | Hành động chính | Ghi chú UX |
|---|---|---|---|---|---|
| Trang chủ | `/o/{org}` | Placeholder "Chào mừng" | — | — | Màn chết, không nội dung |
| Báo cáo | `/hrm/report` | Dashboard widget (2 tầng: cá nhân + toàn công ty) | — | Tùy chỉnh | Trộn widget cá nhân (Chấm công của tôi, Đơn của tôi) với thống kê quản trị; đã có Cấu hình Dashboard theo vai trò bên Cài đặt |
| Hồ sơ nhân sự | `/hrm/personnel` | Bảng, 3 tab dữ liệu (Tổng quan / Lương / Pháp lý-thuế-BH), 4 filter + search | navigate `/:id` — 5 tab, sửa inline theo section, card đăng nhập | Thêm hồ sơ → wizard 4 bước trang riêng | Bảng cuộn ngang dài; tab dữ liệu ≈ đổi cột của cùng danh sách |
| Hợp đồng lao động | `/hrm/contracts` | Bảng, tab trạng thái có đếm (Tất cả 54 / Hiệu lực 38 / Sắp hết hạn 10 / Hết hạn 7 / Đã thanh lý 9), bulk checkbox | navigate `/:id` — section + lịch sử hoạt động, Thanh lý / Xóa | Tạo hợp đồng; **Các mẫu hợp đồng** → nhảy sang Cài đặt | Nút mẫu HĐ bứng người dùng sang ngữ cảnh Cài đặt (`/settings/contract-types`) |
| Lịch làm việc | `/hrm/work-schedules` | Timeline nhân sự × ngày, view Tháng/Tuần/Ngày, legend màu, filter | popover tại ô (ca + nguồn) → modal Chỉnh sửa / Xóa | Tạo phân công (modal) | Modal Tạo phân công cần "lịch mẫu" cấu hình tận Cài đặt ▸ Cài đặt lịch làm việc |
| Dữ liệu chấm công | `/hrm/attendance` | Ma trận nhân sự × ngày, 3 tab chế độ công (Hành chính / Công nhật / Tự do), view Tháng/Tuần/Ngày, legend | **bấm ô → switch sang view Ngày toàn bộ nhân sự** (không mở sửa, không focus người vừa bấm) | Thêm bản ghi chấm công · Xuất file | Modal sửa bản ghi (có Lý do bắt buộc) tồn tại nhưng chôn 3 cấp: tháng → ngày → chi tiết 1 NV → bút chì |
| — Chi tiết chấm công 1 NV | `/hrm/attendance/:id?date=` | Bảng ngày trong tháng + KPI sidebar (công, đi muộn, tăng ca, phép) | modal sửa bản ghi từng ngày | Xuất | Màn tốt nhưng chỉ tới được qua view Ngày |
| Phép tồn | `/hrm/leave-types` | Bảng nhân sự × phép còn lại (năm + có lương), year nav | navigate `/hrm/attendance/leave-balance/:id` — KPI + 2 tab loại phép + sub-tab | sửa tổng phép (bút chì) | Tên sidebar "Phép tồn" ↔ route `leave-types` ↔ breadcrumb "Các loại phép nghỉ" — 3 tên khác nhau |
| Đối tác | `/hrm/partners` | 3 tab: Nhà thầu (row expand) / Nhân sự outsource / Chức vụ NS outsource | expand + kebab | nút Thêm đổi theo tab | Tab Chức vụ outsource thiếu header cột; tab 3 thực chất là catalog cấu hình |
| Đơn từ | `/hrm/requests` | Tab **Gửi đơn** = catalog loại đơn theo nhóm; tab **Quản lý phê duyệt** = bảng (Tất cả 148 / Cần duyệt 1 / CC / Đã gửi 106) + 5 filter | slideover phải: chi tiết đơn + timeline quy trình duyệt ✔ | Tạo đơn (modal form động theo loại) | Landing là catalog; "đơn của tôi" phải tìm trong Quản lý phê duyệt ▸ Đã gửi — ngược trực giác nhân viên |

### 2.2 Màn trong Cài đặt (hub `/hrm/settings`, 3 nhóm)

| Nhóm | Màn (label Cài đặt) | Tiêu đề thật / Route | Bản chất | Nghiệp vụ hay cấu hình? |
|---|---|---|---|---|
| HRM | Cơ cấu tổ chức | "Phòng ban" `/settings/department` — tab theo khối (Lãnh đạo = roster CEO/COO; Văn phòng/Công trường = danh sách phòng ban), detail = thành viên + Thêm nhân sự | Quản lý phòng ban đầy đủ | **Nghiệp vụ** — PO đã chốt đưa ra sidebar |
| HRM | Chức vụ | "Cài đặt chức vụ" `/settings/role` — tab theo khối, danh sách + số người | Danh mục chức vụ | **Nghiệp vụ** — PO đã chốt đưa ra sidebar |
| HRM | Tài khoản | "Danh sách tài khoản" `/hrm/accounts` (route nằm NGOÀI settings) — tab trạng thái có đếm, filter, Thêm tài khoản | Quản trị tài khoản đăng nhập | Cấu hình hệ thống (giữ Cài đặt) |
| HRM | Cài đặt hợp đồng | "Quản lý loại hợp đồng" `/settings/contract-types` — danh sách loại HĐ + file mẫu | Danh mục loại/mẫu HĐ | Nghiệp vụ C&B — đề xuất kéo về màn Hợp đồng (tab) |
| HRM | Phụ cấp | "Quản lý phụ cấp" `/settings/allowance` — danh sách + toggle | Danh mục phụ cấp | Chờ chốt GATE A |
| HRM | Quyền hạn | "Quản lý vai trò" `/settings/system-roles` — 5 vai trò + số quyền | Phân quyền | Cấu hình hệ thống (giữ) |
| HRM | Cấu hình Dashboard | `/settings/dashboard-config` — bật/tắt + kéo thả widget theo vai trò | Cấu hình dashboard | Cấu hình hệ thống (giữ) |
| Chấm công | Cài đặt lịch làm việc | "Quản lý lịch làm việc" — danh sách ca mẫu (khung giờ, loại, toggle) | Ca làm việc mẫu | **Nghiệp vụ chấm công** — PO đã chốt gom về cụm Chấm công |
| Chấm công | Lịch nghỉ lễ | "Quản lý ngày nghỉ lễ" `/settings/timekeeping/holidays` — year nav + loại ngày nghỉ | Lịch nghỉ lễ năm | **Nghiệp vụ chấm công** — gom về cụm Chấm công |
| Chấm công | Loại phép nghỉ | "Các loại phép nghỉ" — danh sách + đơn vị tối thiểu/tối đa + toggle | Danh mục loại phép | **Nghiệp vụ chấm công** — gom về cụm Chấm công (cạnh Phép tồn) |
| Đơn từ | Cài đặt đơn từ | "Quản lý đơn từ" `/settings/approval` — template builder theo khối + danh mục, toggle/sửa/xóa | Mẫu đơn + quy trình | Nghiệp vụ đơn từ — đề xuất kéo về màn Đơn từ (tab Mẫu đơn) |

App switcher (góc trái): HRM · MES · PM · FM · Workflow.

## 3. Điểm gãy UX phát hiện (xếp theo mức đau)

1. **[Chấm công] Bấm ô view tháng bị đổi view thay vì mở sửa.** View tháng bấm ô ngày → chuyển `?view=day&date=...` liệt kê TOÀN BỘ nhân sự ngày đó, không focus người vừa bấm. Modal sửa bản ghi (chuẩn, có Lý do chỉnh sửa bắt buộc) đã tồn tại nhưng phải đi 3 cấp mới tới. Số bước từ "thấy ô sai" đến "sửa xong": 4 bấm + 2 lần đổi ngữ cảnh → kỳ vọng: 1 bấm mở modal.
2. **[IA] Cài đặt ôm 8/11 màn nghiệp vụ.** Phòng ban, Chức vụ, loại hợp đồng, phụ cấp, ca làm việc, nghỉ lễ, loại phép, mẫu đơn — đều là dữ liệu nghiệp vụ HR vận hành hằng tuần, không phải cấu hình hệ thống. Hệ quả: HR đi 2 nhánh menu cho 1 việc (xếp lịch ở sidebar, sửa ca mẫu ở Cài đặt).
3. **[IA] Nhảy ngữ cảnh chéo.** "Các mẫu hợp đồng" (màn Hợp đồng) và "Tạo phân công" (màn Lịch làm việc) đều phụ thuộc danh mục nằm bên Cài đặt; người dùng bị bứng sang hub Cài đặt rồi tự tìm đường về.
4. **[Đơn từ] Landing sai đối tượng.** Tab mặc định "Gửi đơn" là catalog loại đơn; nhân viên muốn xem đơn mình đã gửi phải vào "Quản lý phê duyệt" ▸ "Đã gửi" — tên tab dành cho người duyệt.
5. **[Nhất quán] Tên màn ↔ route ↔ breadcrumb lệch nhau.** "Phép tồn" / `leave-types` / "Các loại phép nghỉ"; "Báo cáo" / "Tổng quan nhân sự"; "Cơ cấu tổ chức" / "Phòng ban"; "Tài khoản" route ngoài `/settings`.
6. **[Nhất quán] Pattern chi tiết mỗi màn một kiểu.** Đơn từ = slideover (tốt); nhân sự / hợp đồng / chấm công / phép tồn = navigate; lịch làm việc = popover + modal. Chưa có quy ước khi nào dùng gì.
7. **[Dashboard] Trang chủ trống + Báo cáo trộn 2 tầng thông tin.** Widget cá nhân đứng cạnh thống kê toàn công ty trong 1 cột phẳng; đã có cơ chế cấu hình theo vai trò nhưng bố cục chưa tách tầng "của tôi" / "của công ty".
8. **[Vận hành] Phiên đăng nhập hết hạn nhanh + popup cài PWA che UI lặp lại** trong 1 phiên làm việc (~10 phút gặp 2 lần logout + 5 lần popup).
9. **[Chi tiết nhỏ]** Bảng "Chức vụ nhân sự outsource" thiếu header cột; bảng Hồ sơ nhân sự cuộn ngang dài không ghim cột tên.

## 4. IA TO-BE — PO đã chốt (GATE A 19/08/2026, cập nhật v2 cùng ngày tại interview W0)

Sơ đồ: [hrm-sitemap.to-be.flowchart.mmd](./diagrams/hrm-ui/hrm-sitemap.to-be.flowchart.mmd)

| # | Nhóm sidebar | Mục con | Nguồn gốc |
|---|---|---|---|
| 1 | **Tổng quan** | Dashboard (bỏ Trang chủ trống; tách tầng widget cá nhân / quản trị) | Báo cáo |
| 2 | **Tổ chức** | Phòng ban · Chức vụ | từ Cài đặt |
| 3 | **Nhân sự** | Hồ sơ nhân sự · Hợp đồng lao động (▾ Danh sách hợp đồng · Mẫu hợp đồng) · **Chấm công** (1 màn ma trận, không mục con) · **Lịch làm việc** (▾ Danh sách lịch làm việc · Phân công lịch làm việc · Lịch nghỉ lễ · Loại phép nghỉ · Phép tồn) · **Tiền lương** (▾ Phụ cấp) · Tài khoản | giữ + kéo các màn từ Cài đặt về |
| 4 | **Đơn từ** | Tạo đơn · Phê duyệt · Mẫu đơn từ (dropdown 3 mục) | tách tab + kéo Cài đặt đơn từ về |
| 5 | **Đối tác** | Nhà thầu · Nhân sự outsource (Chức vụ outsource = cấu hình trong tab) | giữ |
| 6 | **Cài đặt** | Quyền hạn · Cấu hình Dashboard | phần cấu hình hệ thống thuần còn lại |

Quyết định interview GATE A (19/08): Q1 nhóm riêng "Tổ chức" · Q3 Phụ cấp về submodule mới "Tiền lương" thuộc Nhân sự · Q5 Tài khoản về nhóm Nhân sự · Q4 Đơn từ dropdown 3 mục · điều chỉnh khi duyệt: Hợp đồng lao động thành dropdown. **Cập nhật v2 (tại interview W0):** giải tán nhóm cấp-1 "Chấm công" và hub "Cấu hình chấm công" — Chấm công thành 1 mục trong Nhân sự; nhóm con "Lịch làm việc" (thuộc Nhân sự) chứa Danh sách lịch làm việc · Phân công lịch làm việc · Lịch nghỉ lễ · Loại phép nghỉ · Phép tồn.

### 4.1 Bảng bố cục GATE W0 — batch wireframe đợt 1 (PO duyệt 19/08)

Phạm vi: desktop-only (mobile = đợt riêng). Một page Figma per màn, nhóm `[HRM]`.

| # | Màn | Bề mặt chính | Bố cục vùng | Chi tiết (pattern) | Hành động chính |
|---|---|---|---|---|---|
| 1 | Chấm công | Ma trận NV × ngày | Tab chế độ công → search → filter + legend + switch Tháng/Tuần/Ngày | Bấm ô → **modal sửa bản ghi** đúng NV+ngày; bấm tên NV → **navigate** chi tiết NV | Thêm bản ghi · Xuất file |
| 2 | — Chi tiết chấm công 1 NV | Bảng ngày trong tháng | Trái bảng ngày; phải KPI + profile card | Bút chì từng ngày → **modal sửa** (Lý do bắt buộc) | Xuất |
| 3 | Phân công lịch làm việc | Timeline NV × ngày | Search → filter + legend + switch view | Ô → **popover** → **modal sửa**; Tạo phân công → **modal** (+ link Danh sách lịch làm việc khi thiếu lịch) | Tạo phân công |
| 4 | Danh sách lịch làm việc | Bảng lịch/ca mẫu (toggle) | Search → bảng | Tạo/Sửa → **navigate trang form riêng** 2 cột (thông tin ca · quy tắc chấm công) — giữ hiện trạng | Thêm lịch làm việc |
| 5 | Lịch nghỉ lễ | Bảng theo năm | Search → year nav + filter loại | Thêm/Sửa → **modal** — giữ hiện trạng | Thêm ngày nghỉ |
| 6 | Loại phép nghỉ | Bảng danh mục (toggle) | Search → filter | Tạo/Sửa → **slideover phải** (pattern mới) | Tạo loại phép nghỉ |
| 7 | Phép tồn | Bảng NV × phép còn lại | Search → year nav + filter phòng ban | Row → **navigate** chi tiết phép tồn 1 NV; không link chéo Loại phép | — |

## 5. Đề xuất UX liên kết màn (quy ước chung + case cụ thể)

Quy ước detail-pattern đề xuất (áp toàn HRM, dùng làm luật khi vẽ wireframe):

| Ngữ cảnh | Pattern |
|---|---|
| Sửa nhanh 1 record trong bảng/ma trận | **Modal** tại chỗ, không rời màn |
| Xem chi tiết có quy trình/timeline, thao tác phụ | **Slideover** phải (như Đơn từ hiện tại) |
| Hồ sơ nhiều tab, nhiều section, cần URL chia sẻ được | **Navigate** trang riêng |
| Xem nhanh nội dung 1 ô lịch/timeline | **Popover** + hành động sửa/xóa (như Lịch làm việc) |

Case cụ thể:

| Màn / hành động | Hiện tại | Đề xuất |
|---|---|---|
| Dữ liệu chấm công · bấm ô ngày (view tháng) | Switch sang view Ngày toàn bộ NV | Mở **modal sửa bản ghi** đúng NV + ngày đó (modal đã có); giữ nút riêng "Xem theo ngày" cho ai cần |
| Dữ liệu chấm công · bấm tên NV | — | Navigate chi tiết chấm công NV đó (màn đã có, đang bị chôn) |
| Hợp đồng · Các mẫu hợp đồng | Nhảy sang Cài đặt | Tab "Mẫu hợp đồng" ngay trong màn Hợp đồng |
| Lịch làm việc · Tạo phân công thiếu lịch mẫu | Tự đi Cài đặt tìm | Link "Quản lý ca mẫu" ngay trong modal + mục ca mẫu nằm cùng nhóm Chấm công |
| Đơn từ · landing | Catalog Gửi đơn | "Đơn của tôi" + nút Tạo đơn nổi; catalog chỉ là bước chọn loại khi bấm Tạo |
| Chi tiết nhân sự · tab Hợp đồng | Chỉ hiện HĐ hiện tại | Liệt kê lịch sử HĐ, mỗi dòng link sang chi tiết hợp đồng |
| Phép tồn ↔ Loại phép nghỉ | 2 nhánh menu khác nhau | Đứng cạnh nhau trong nhóm Chấm công; thống nhất 1 tên gọi |

## 6. Nhận xét chung về bố cục (đầu vào cho wireframe)

- **Khung màn danh sách hiện khá nhất quán**: breadcrumb + nút hành động chính (phải trên) → tab → search → hàng filter chip → bảng → pagination. Giữ khung này làm chuẩn khi vẽ lại; chỉ chuẩn hóa những chỗ lệch (màn thiếu search, thiếu header, filter đặt trên/dưới search không đồng nhất).
- **Điểm mạnh nên nhân rộng**: slideover + timeline duyệt của Đơn từ; modal sửa có "Lý do chỉnh sửa" bắt buộc; tab trạng thái có số đếm; legend màu ở màn lịch.
- **Mobile-first cần kiểm tra riêng**: các ma trận (lịch làm việc, chấm công) hiện là bảng rộng cuộn ngang — với người dùng hiện trường cần thiết kế view mobile riêng khi vẽ wireframe (ngoài phạm vi đợt khảo sát desktop này, ghi nhận để GATE W0).

## 7. Wireframe + prototype đợt 1 — ĐÃ BÀN GIAO (19/08/2026)

File **[WIREFRAME] Connext ERP** (`xufT6z6gAO8sK8gvt5MAxX`), 20 artboard desktop, 40 reaction đã verify bằng read-back. Tổ chức theo luật mới *1 page per nhóm nghiệp vụ* (đã codify vào `authoring/wireframe-figma.md` §4):

| Page | Section (mỗi section = 1 màn) | Prototype (Present mode) |
|---|---|---|
| `[HRM] Chấm công` (`3140:1737`) | Chấm công · Chi tiết chấm công nhân sự | [Mở prototype](https://www.figma.com/proto/xufT6z6gAO8sK8gvt5MAxX/-WIREFRAME--Connext-ERP?page-id=3140-1737&node-id=3142-1738&scaling=min-zoom&content-scaling=fixed) |
| `[HRM] Lịch làm việc` (`3158:1737`) | Danh sách lịch làm việc · Phân công lịch làm việc · Lịch nghỉ lễ · Loại phép nghỉ · Phép tồn (5 flow, 1 per màn) | [Mở prototype](https://www.figma.com/proto/xufT6z6gAO8sK8gvt5MAxX/-WIREFRAME--Connext-ERP?page-id=3158-1737&node-id=3148-2756&scaling=min-zoom&content-scaling=fixed) |

DS component mới: `Sidebar/HRM` (`3139:2079`, page 352:2) — nav theo IA v2, 6 biến thể Active, resize-safe.

Checklist chỉnh tay 1 lần trong Figma UI (plugin không set được) — chọn từng artboard đích overlay, panel Prototype: Position `Center` · Background dim **None** (artboard đã tự vẽ scrim) · bật Close when clicking outside: `Edit Attendance Modal (Default)` `3147:2554` · `Create Assignment Modal (Default)` `3149:3075` · `Edit Assignment Modal (Default)` `3149:3824` · `Add Holiday Modal (Default)` `3152:1937` · `Leave Type Slideover (Create)` `3153:1954`.

Việc treo (chốt dần ở các đợt sau):
1. 4 artboard `(Error)` là tài liệu tĩnh, không bấm tới được trong Present (đúng quy ước nút disabled + viền đỏ tại chỗ) — muốn bấm thử được thì duyệt thêm cạnh.
2. Literal tự đặt cần PO xác nhận: 5 chuỗi lỗi validation, badge `Đủ công`/`Đi muộn`/`Cuối tuần`, cột view Ngày, chip `Trống lịch`, field `Số ngày tối đa`, nhóm sidebar `Khác`.
3. Đổi hậu tố section `[REDESIGN 2026-08-19]` → `[SRS.ERP.{SM}.{NNN}]` khi cấp số SRS cho bộ màn mới (cần bảng phân rã SRS theo `authoring/srs-layout.md`).
4. 6 section wireframe WS cũ (2 page `[HRM] Mẫu lịch & ca làm việc` · `[HRM] Lịch làm việc nhân sự`) cùng nhóm "Lịch làm việc" — PO quyết có migrate vào page mới không.
5. Batch mobile (390×760) cho 2 màn ma trận — chưa vẽ (W0 chốt desktop trước).

## 8. Bước tiếp theo

1. PO bấm thử 2 link Present mode + làm checklist chỉnh tay overlay.
2. Chốt các việc treo §7 (đặc biệt: cấp số SRS cho bộ màn redesign → viết/sửa SRS theo layout mới).
3. Các submodule khác (Hồ sơ nhân sự, Hợp đồng, Đơn từ, Tổ chức, Dashboard…): PO viết plan riêng từng đợt, tái dùng quy trình đợt này (khảo sát → interview → W0 → vẽ → W2 → nối).
