# R&D — Mô hình kết hợp HRM × PM: từ giao việc đến Bảng công + Bảng lương cơ bản

## 1. Thông tin nghiên cứu

| | |
|---|---|
| **Ngày nghiên cứu** | 15/07/2026 |
| **Người nghiên cứu** | BA/PO — hieudt |
| **Bài toán** | Vẽ ranh giới và điểm nối giữa module Dự án (PM) và Nhân sự (HRM) để từ giao việc hiện trường ra được **bảng công** và **bảng lương cơ bản** (chưa gồm thuế + phụ cấp). Trả lời câu hỏi PO: **danh mục đơn giá công việc đặt ở PM, HRM hay FM?** |
| **Kế thừa** | [R&D đợt 1 — Thiết kế lại hệ thống Chấm công (14/07/2026)](./attendance-timekeeping-redesign-2026-07-14.md) — kiến trúc 4 tầng, 8 quyết định nghiệp vụ. |

## 2. Tóm tắt (Executive Summary)

- PM trở thành **nơi giao việc chính ở công trường/dự án** với 2 công cụ: **timetable phân ca kiểu Connecteam** (ai – làm gì – ở đâu – lúc nào) và **bảng task kiểu Jira** (tiến độ). HRM chỉ còn quản lịch văn phòng/khoán, chấm công và bảng công.
- **Timetable PM thay thế tầng "lịch phân ca hiện trường"** trong kiến trúc 4 tầng đợt 1 — một người chỉ có một nơi xếp lịch.
- **Nghiệm thu tính công là nghiệm thu cá nhân, hằng ngày, ngay trong timetable** — tách khỏi nghiệm thu task dự án (phục vụ tiến độ).
- Về vị trí danh mục đơn giá: so sánh 3 phương án (PM / HRM / FM) → đề xuất **mô hình lai**: *loại công việc + khung đơn giá chuẩn* là dữ liệu nền đặt ở **PM cấp công ty** (dự án kế thừa, override có kiểm soát); *bậc thợ* đọc từ **hồ sơ HRM** lúc gán ca; **FM chỉ nhận** chi phí đã tính để theo dõi dòng tiền dự án.
- Đơn giá khác theo tuổi/giới tính hỗ trợ bằng **ruleset đơn giá** (quyết định PO 15/07): mỗi ruleset gồm mức đơn giá + một **tập nhân sự áp dụng**, có **độ ưu tiên cao hơn đơn giá của công việc** — không đi qua thuộc tính hồ sơ nhân sự (§5.1.5). Cảnh báo pháp lý về Điều 90 được ghi nhận ở Risk Log; PO quyết định hệ thống vẫn hỗ trợ.
- **Trình tự triển khai (quyết định PO 15/07):** làm trước *lịch làm việc + chấm công tích hợp HRM×PM* để ra **bảng công + bảng lương cơ bản**; setup **nghỉ lễ, nghỉ phép và OT refactor sau** khi phần tích hợp hoàn thành.

## 3. Bối cảnh & Bài toán

### 3.1 Định hướng mới của PO (15/07/2026) — ràng buộc đầu vào

1. **PM là nguồn duy nhất cho lịch hiện trường.** Timetable (người–ca–địa điểm–công việc) nằm ở PM. HRM đọc timetable để đối chiếu chấm công; HRM chỉ còn sở hữu lịch hành chính và khung giờ khoán. Không có hai nơi xếp lịch cho cùng một người.
2. **PM có 2 vai trò**: (a) phân bổ nguồn lực nhân sự/tổ đội — mô hình timetable như Connecteam; (b) theo dõi tiến độ dự án — mô hình task như Jira, task giao cho nhân viên/tổ đội **dựa vào timetable đã chỉ định**. Cả hai nguồn này liên kết sang FM để theo dõi dòng tiền từng dự án.
3. **Nghiệm thu để tính công hằng ngày mang tính cá nhân và thực hiện trong timetable** — không phải nghiệm thu task.
4. **Lương khoán cấu hình theo từng task**: trả theo *sản lượng × đơn giá khoán* hoặc *công × đơn giá ngày* — task nào khai báo cách đó.
5. **Đơn giá phụ thuộc cả loại việc lẫn người làm**: bậc thợ; PO nêu thêm thực tế đơn giá khác theo độ tuổi (<18 / 18–55 / >55) và nam/nữ. PO yêu cầu nghiên cứu vị trí đặt danh mục đơn giá (PM / HRM / FM).
6. **Đơn giá theo tuổi/giới hỗ trợ bằng ruleset, bỏ qua quan ngại pháp lý** — không đi qua hồ sơ nhân sự: định nghĩa **bộ ruleset đơn giá**, mỗi ruleset áp vào **một tập nhân sự** và mức đơn giá của ruleset có **độ ưu tiên cao hơn đơn giá của công việc**.
7. **Trình tự triển khai:** mục tiêu trước mắt là ra được **bảng lương cơ bản** → làm trước lịch làm việc + chấm công tích hợp HRM×PM; **nghỉ lễ, nghỉ phép và OT refactor sau** khi phần tích hợp hoàn thành.
8. Giữ nguyên 8 quyết định đợt 1 (đơn vị công hỗn hợp, merge nguồn chấm công, chốt 2 bước, 3 nhóm lao động, lễ/phép theo đối tượng áp dụng, OT 3 loại tách khỏi công…) — riêng lễ/phép/OT lùi sang giai đoạn sau theo quyết định 7.

### 3.2 Bài toán cần giải trong báo cáo này

1. Ranh giới 4 module: PM / HRM / FM / Hợp đồng — ai sở hữu dữ liệu gì.
2. Vị trí danh mục đơn giá (câu hỏi PO) — so sánh 3 phương án.
3. Bốn dòng chảy dữ liệu PM ↔ HRM ↔ FM.
4. Công thức bảng lương cơ bản cho từng nhóm lao động (bỏ thuế + phụ cấp).

### 3.3 Tiêu chí thành công

1. Giám sát hiện trường chỉ thao tác **một nơi** (timetable PM) cho cả xếp ca, đổi ca và nghiệm thu ngày.
2. Mỗi số tiền trên bảng lương cơ bản truy ngược được về: ca nào, việc gì, đơn giá nào, ai nghiệm thu.
3. Chi phí nhân công từng dự án tự chảy về FM, không nhập lại.
4. Điểm chạm pháp lý của quy tắc trả lương được nhận diện rõ và là quyết định có chủ đích của khách hàng, không phải hệ quả ngầm của thiết kế.

## 4. Nguồn tham khảo

**Nội bộ:**
- [R&D đợt 1 — Thiết kế lại hệ thống Chấm công (14/07/2026)](./attendance-timekeeping-redesign-2026-07-14.md).
- Q&A chốt nghiệp vụ với PO ngày 15/07/2026 (§3.1).
- Đề xuất tính năng DongBac — `output/proposals/DongBac-ERP-Feature-Proposal.md`.

**Bên ngoài — mô hình Connecteam (hình mẫu timetable):**
- [Starting Guide to the Job Scheduler (Connecteam Help)](https://help.connecteam.com/en/articles/4100339-starting-guide-to-the-job-scheduler)
- [Understanding Resources: Jobs, Clients, Projects, Sites (Connecteam Help)](https://help.connecteam.com/en/articles/6111368-job-schedule-understanding-jobs-and-how-to-use-them)
- [Qualifying Users to Shifts (Connecteam Help)](https://help.connecteam.com/en/articles/8693629-job-schedule-qualifying-users-to-shifts)
- [Pay Rates — đơn giá theo job đặt trong hồ sơ từng nhân viên (Connecteam Help)](https://help.connecteam.com/en/articles/6091866-pay-rates)
- [How to View Labor Costs in Your Schedule (Connecteam Help)](https://help.connecteam.com/en/articles/10165649-how-to-view-labor-costs-in-your-schedule)
- [Schedule a User Who Works Multiple Jobs/Shifts a Day (Connecteam Help)](https://help.connecteam.com/en/articles/9336318-how-to-schedule-a-user-who-works-multiple-jobs-shifts-a-day)

**Bên ngoài — phân bổ chi phí nhân công theo dự án:**
- [Job Cost Accounting in Construction (Acumatica)](https://www.acumatica.com/blog/job-cost-accounting-guide/)
- [How to Calculate Labor Costs in Construction (Deltek)](https://www.deltek.com/en/construction/accounting/calculate-labor-cost)
- [Labor Cost Management (Penta ERP)](https://penta.com/erp-solutions/job-cost-management/labor-cost-management/)

**Bên ngoài — pháp lý:**
- [Điều 90 BLLĐ 2019 — trả lương bình đẳng, không phân biệt giới tính (Hệ thống Pháp luật)](https://hethongphapluat.com/bo-luat-lao-dong-2019/chuong-11)
- [Quy định về lao động chưa thành niên — Điều 143–147 (Kiểm Sát Online)](https://kiemsat.vn/quy-dinh-cua-phap-luat-ve-lao-dong-chua-thanh-nien-73736.html)
- [Quy định riêng với lao động nữ và bình đẳng giới (PBGDPL Hải Phòng)](https://pbgdpl.haiphong.gov.vn/Cong-tac-PBGDPL/Nhung-quy-dinh-rieng-doi-voi-lao-dong-nu--va-bao-dam-binh-dang-gioi-theo-Bo-luat-Lao-dong-nam-2019-75917.html)

## 5. Mô hình đề xuất & phân tích phương án

### 5.0 Bức tranh ranh giới 4 module

Kiến trúc 4 tầng của đợt 1 giữ nguyên về nguyên lý; thay đổi duy nhất: **tầng lịch hiện trường và một phần tầng danh mục dời sang PM**.

| Module | Sở hữu | Không sở hữu |
|---|---|---|
| **PM — Dự án** | Dự án + hạng mục; **timetable phân ca hiện trường** (người–ca–địa điểm–công việc); **nghiệm thu cá nhân hằng ngày** trong timetable; task board kiểu Jira (tiến độ); danh mục loại công việc + khung đơn giá (xem §5.1); chi phí nhân công kế hoạch vs thực tế của dự án. | Hồ sơ người lao động; sự kiện chấm công; bảng công; bảng lương. |
| **HRM — Nhân sự** | Hồ sơ (bậc thợ, nhóm lao động); lịch hành chính + khung giờ khoán; **kho sự kiện chấm công** (app GPS / máy / import / sửa tay); nghỉ lễ + nghỉ phép theo đối tượng áp dụng *(refactor giai đoạn sau — quyết định 7 §3.1)*; **bảng công** (suy ra + chốt 2 bước); **bảng lương cơ bản**. | Xếp ca hiện trường; giao việc; đơn giá công việc. |
| **FM — Tài chính** | Dòng tiền dự án; ghi nhận chi phí nhân công theo dự án (từ bảng lương phân bổ về); ngân sách vs thực chi. | Không định nghĩa đơn giá công việc, không tính lương. |
| **Hợp đồng (CT)** | Lương tháng/lương thoả thuận của nhân viên chính thức — mẫu số của công thức lương hành chính. | — |

Nguyên tắc xuyên suốt (kế thừa tinh thần "một dòng dữ liệu" của đợt 1): dữ liệu sinh ra ở đúng module nghiệp vụ của nó rồi **tự chảy** sang module tiêu thụ — timetable PM chảy sang HRM làm lịch kế hoạch; bảng công HRM chảy sang lương; lương phân bổ theo dự án chảy sang FM. Không nhập lại ở bất kỳ điểm nào.

### 5.1 Chủ đề 1 — Danh mục đơn giá đặt ở đâu? (câu hỏi PO)

#### Bản chất dữ liệu cần quản

Đơn giá giờ/ngày/khoán của một ca làm việc phụ thuộc **hai chiều**:
- Chiều **công việc**: loại việc gì (cắt tỉa / bốc xếp / vận hành máy…), thuộc dự án nào, điều kiện nặng nhọc không.
- Chiều **con người**: bậc thợ (thợ chính/phụ), và các thuộc tính pháp lý của người làm (chưa thành niên, cao tuổi — xem cảnh báo §5.1.5).

Vậy "đơn giá" không phải một con số mà là **một ma trận: loại việc × hạng người → đơn giá**, có hiệu lực theo thời gian.

#### Phương án 1 — Đặt hoàn toàn ở PM

Mỗi dự án tự khai loại việc + đơn giá; timetable dùng trực tiếp.

- **Ưu:** gần nơi dùng nhất; dự án đặc thù tự chủ; không phụ thuộc module khác.
- **Nhược:** mỗi dự án khai lại từ đầu → sai lệch giữa dự án cho cùng loại việc; không so sánh được chi phí nhân công giữa các dự án; chiều "hạng người" vẫn phải đọc từ hồ sơ HRM — PM một mình không đủ dữ kiện.
- **Effort:** S. **Phù hợp: Trung bình.**

#### Phương án 2 — Đặt hoàn toàn ở HRM

Đơn giá coi như thuộc tính trả công của người lao động, quản trong hồ sơ/chính sách lương HRM.

- **Ưu:** đúng chỗ dữ liệu người (bậc thợ, ngày sinh sẵn có); một mối cho mọi thứ liên quan tiền công; đây chính là cách Connecteam làm — đơn giá theo job lưu trong hồ sơ lao động từng người ([Pay Rates](https://help.connecteam.com/en/articles/6091866-pay-rates)).
- **Nhược:** loại công việc lại là khái niệm của dự án — HRM không biết dự án nào có hạng mục gì; muốn override theo dự án phải với tay sang PM; nhân sự văn phòng trở thành người gác đơn giá hiện trường — sai người ra quyết định. Mô hình per-người của Connecteam cũng bộc lộ nhược điểm ở quy mô mùa vụ: 30–50% nhân lực tăng thêm nghĩa là khai đơn giá tay cho từng người mới.
- **Effort:** M. **Phù hợp: Trung bình.**

#### Phương án 3 — Đặt hoàn toàn ở FM

Đơn giá = định mức chi phí nhân công, quản như dữ liệu tài chính.

- **Ưu:** khớp góc nhìn "đơn giá là giá vốn"; các hệ ERP xây dựng đều nhấn mạnh chi phí nhân công theo dự án phải về được sổ tài chính ([Acumatica](https://www.acumatica.com/blog/job-cost-accounting-guide/)).
- **Nhược:** FM không giao việc, không biết ca nào việc gì — mọi thay đổi đơn giá thực địa phải đi vòng qua kế toán; ngược triết lý mobile-first hiện trường; các hệ tham chiếu cũng chỉ để FM **nhận** chi phí, không **định nghĩa** đơn giá vận hành.
- **Effort:** M. **Phù hợp: Thấp.**

#### Phương án 4 — Mô hình lai *(đề xuất)*

Phân đôi ma trận theo đúng người sở hữu tự nhiên của từng chiều:

| Thành phần | Đặt ở | Lý do |
|---|---|---|
| **Danh mục loại công việc** + **khung đơn giá chuẩn cấp công ty** (loại việc × bậc thợ → đơn giá, hiệu lực theo thời gian) | **PM — cấp công ty** (không phải từng dự án) | PM là nơi giao việc; một danh mục chuẩn dùng chung để mọi dự án kế thừa và FM so sánh được giữa dự án. |
| **Override đơn giá theo dự án** (kèm người duyệt + ghi vết) | **PM — cấp dự án** | Dự án đặc thù (xa, khó tuyển) được phép trả khác chuẩn, nhưng có kiểm soát. |
| **Ruleset đơn giá theo tập nhân sự** (mức đơn giá + tập nhân sự áp dụng + hiệu lực; **ưu tiên cao hơn đơn giá công việc**) | **HRM — Nhân sự tạo và quản trị** *(chốt PO 15/07)*; PM chỉ đọc khi tra giá | Ruleset gắn với chính sách trả công con người → thuộc Nhân sự; phục vụ các nhóm trả khác biệt (tuổi, giới, nhóm đặc thù) mà PO yêu cầu — chi tiết §5.1.5. |
| **Hạng người để tra ma trận**: bậc thợ, nhóm lao động | **HRM — hồ sơ** | Dữ liệu người chỉ khai một lần một chỗ; PM đọc lúc gán ca, không chép sang. |
| **Đơn giá chốt của từng ca** (giá trị tại thời điểm làm) | **Ghi cứng vào dòng bảng công (HRM)** | Đơn giá đổi sau đó không làm sai lịch sử — kế thừa quyết định "lưu đơn giá tại thời điểm làm" của đợt 1. |
| **Chi phí nhân công theo dự án** | **FM — chỉ nhận** | FM theo dõi dòng tiền, không định nghĩa đơn giá. |

Cách vận hành — thứ tự tra đơn giá khi tổ trưởng gán một người vào ca (việc X, dự án Y):

1. **Ruleset đơn giá**: người đó thuộc tập nhân sự của một ruleset đang hiệu lực (khớp loại việc X) → lấy đơn giá của ruleset, dừng.
2. **Override dự án**: dự án Y có override cho loại việc X → lấy đơn giá override.
3. **Khung chuẩn công ty**: loại việc X × bậc thợ của người đó (từ hồ sơ HRM).

Đơn giá tra ra hiển thị ngay trên timetable (tương tự [xem chi phí nhân công ngay trên lịch của Connecteam](https://help.connecteam.com/en/articles/10165649-how-to-view-labor-costs-in-your-schedule)). Giám sát thấy chi phí kế hoạch của ngày trước khi ngày đó diễn ra. Hai ruleset cùng khớp một người → **trường độ ưu tiên bắt buộc trên mỗi rule, số cao thắng; hệ thống cảnh báo khi tạo rule có tập nhân sự giao nhau nhưng vẫn cho tạo** *(chốt PO 15/07)*.

- **Ưu:** mỗi chiều dữ liệu có đúng một chủ; dự án linh hoạt nhưng công ty vẫn có chuẩn; chi phí so sánh được giữa dự án; không khai lại đơn giá cho từng người mới mùa vụ (chỉ cần gán bậc thợ trong hồ sơ).
- **Nhược:** cần nghiệp vụ liên module (PM đọc hồ sơ HRM) ngay từ ngày đầu — đúng tinh thần "một dòng dữ liệu" nhưng đòi thiết kế hợp đồng dữ liệu rõ.
- **Effort:** M. **Phù hợp: Cao.**

#### 5.1.5 Ruleset đơn giá theo tập nhân sự — cơ chế hỗ trợ đơn giá khác theo tuổi/giới

PO nêu thực tế: cùng loại việc, đơn giá khác cho <18 / 18–55 / >55 và nam/nữ. **Quyết định PO (15/07): hệ thống hỗ trợ các trường hợp này, bỏ qua quan ngại pháp lý**, và **không** cài tiêu chí tuổi/giới vào hồ sơ → ma trận. Cơ chế thay thế:

- **Ruleset đơn giá**: một bản ghi cấu hình gồm — tên rule, mức đơn giá (theo loại việc hoặc mọi loại việc), khoảng hiệu lực, và **tập nhân sự áp dụng**.
- **Tập nhân sự** do **Nhân sự (HRM)** định nghĩa khi tạo rule *(chốt PO 15/07)* — chỉ định danh sách người hoặc theo nhóm/tổ đội (cách chọn cụ thể: Open Question 1); hệ thống **không tự suy ra** từ ngày sinh/giới tính trong hồ sơ; việc xếp ai vào tập nào là quyết định của khách hàng.
- **Độ ưu tiên:** đơn giá của ruleset **thắng** đơn giá của công việc (khung chuẩn lẫn override dự án) — thứ tự tra tại §5.1.4.
- Cùng cơ chế này phục vụ luôn các nhóm trả khác biệt khác (thợ tay nghề đặc biệt, nhóm thử việc, lao động thoả thuận riêng) — tổng quát hơn giải pháp per-người của Connecteam.

**Ghi chú tham chiếu pháp lý** (để PO chủ động khi tư vấn khách, không phải điều kiện thiết kế): Điều 90 BLLĐ 2019 quy định trả lương bình đẳng, không phân biệt giới tính với công việc có giá trị như nhau; lao động <18 tuổi bị giới hạn danh mục việc + giờ làm (Điều 143–147); lao động cao tuổi có chính sách giờ làm riêng (Điều 148–149). Thiết kế ruleset đặt quyền quyết định và trách nhiệm cấu hình về phía khách hàng; rủi ro liên quan ghi tại Risk Log (§9). Điều kiện gán việc theo tuổi (ví dụ <18 không gán vào việc nặng nhọc) vẫn nên có ở loại công việc như một lớp bảo vệ riêng, độc lập với đơn giá.

### 5.2 Chủ đề 2 — Bốn dòng chảy dữ liệu PM ↔ HRM ↔ FM

| # | Dòng chảy | Nội dung | Chiều |
|---|---|---|---|
| 1 | **Timetable → chấm công** | Ca đã xếp (người, giờ ca, địa điểm + vùng GPS, loại việc, đơn giá chốt) trở thành *lịch kế hoạch* để HRM đối chiếu sự kiện chấm công: checkin đúng vùng, đúng ca; vắng so với ca đã xếp tự lộ ra. Tổ trưởng đổi ca trong ngày → dòng công tính lại theo thực tế (quyết định đợt 1). | PM → HRM |
| 2 | **Nghiệm thu ngày → công** | Cuối ca/ngày, giám sát mở timetable, nghiệm thu **từng người** (đạt/không đạt + khối lượng cá nhân + ảnh, có vị trí). Kết quả đổ vào dòng công ngày: việc khoán chưa nghiệm thu = công "chờ nghiệm thu", không tự thành công (quyết định đợt 1). Task kiểu 'bảng việc dự án' cập nhật tiến độ **riêng**, không quyết định công. | PM → HRM |
| 3 | **Bảng công → bảng lương cơ bản** | Bảng công chốt (2 bước: giám sát xác nhận → kế toán khoá) là input duy nhất tính lương cơ bản theo công thức §5.3. | HRM nội bộ |
| 4 | **Lương phân bổ → dòng tiền dự án** | Mỗi dòng tiền công mang sẵn (dự án, hạng mục, loại việc) từ ca gốc → tổng hợp chi phí nhân công thực tế per dự án, so với kế hoạch (tổng chi phí các ca đã xếp). Công nhân nhà thầu: cùng đường ống nhưng rẽ sang **báo cáo đối soát nhà thầu**, không vào bảng lương. | HRM → FM |

Người làm việc văn phòng thuần (không thuộc dự án nào) đi đường ngắn: lịch hành chính HRM → chấm công → bảng công → lương — không chạm PM.

### 5.3 Bảng lương cơ bản (bỏ thuế + phụ cấp; lễ/phép/OT lùi giai đoạn sau)

Phạm vi cố ý thu hẹp theo quyết định PO 15/07: ra được **số tiền công gộp cơ bản** mỗi người mỗi kỳ từ *lịch làm việc + chấm công tích hợp HRM×PM*. Thuế TNCN, BHXH, phụ cấp, thưởng — giai đoạn sau; **nghỉ lễ, nghỉ phép và OT cũng refactor sau** khi phần tích hợp hoàn thành (các cột lễ/phép/OT trên bảng công tạm để trống trong giai đoạn này).

| Nhóm | Công thức tiền công cơ bản (giai đoạn 1) | Nguồn dữ liệu |
|---|---|---|
| **Hành chính (lương tháng)** | Lương tháng ÷ công chuẩn kỳ × công thực tế | Lương tháng: hợp đồng (CT — Open Question 4). Công: bảng công. **Công chuẩn = số ngày làm việc theo lịch thực tế của từng người trong tháng** *(chốt PO 15/07 — không cố định 26)*. |
| **Hiện trường (theo giờ)** | Σ mỗi ca [giờ làm × đơn giá chốt của ca] | Giờ + đơn giá: dòng bảng công (từ timetable PM, thứ tự tra đơn giá §5.1.4). |
| **Khoán — task trả theo sản lượng** | Σ [khối lượng nghiệm thu cá nhân × đơn giá khoán của task] | Nghiệm thu ngày trong timetable; đơn giá khoán: config task (PM). |
| **Khoán — task trả theo ngày công** | Số công đạt (có mặt + nghiệm thu đạt) × đơn giá ngày của loại việc | Bảng công + ma trận đơn giá. |
| **Thời vụ trực tiếp** | Dùng một trong hai công thức hiện trường/khoán theo việc được gán — không cần công thức riêng. | — |
| **Công nhân nhà thầu** | **Không tính lương.** Xuất bảng đối soát: người – ngày – việc – giờ/khối lượng nghiệm thu, nhóm theo nhà thầu. | Bảng công (cờ đối soát). |

Các khoản gắn vào giai đoạn sau (đã có chỗ chờ sẵn trong công thức): công phép/lễ hưởng lương cộng vào vế công của lương hành chính; tiền OT (3 loại × hệ số — cơ sở đơn giá nhân hệ số là Open Question đợt 1) cộng thành dòng riêng. Thiết kế bảng công đợt 1 đã tách sẵn các cột này nên khi refactor lễ/phép/OT không phải đụng lại công thức giai đoạn 1.

Vòng đời: `Bảng công đã khoá` → `Bảng lương cơ bản (nháp, hệ thống tự tính)` → `Kế toán duyệt`. Mỗi dòng tiền truy ngược được: ca → việc → đơn giá (kèm nguồn: ruleset / override dự án / khung chuẩn) → người nghiệm thu (tiêu chí thành công #2). Bảng lương sau này nối tiếp sang đánh giá công việc (PM) và thuế (FM) — ngoài phạm vi, đã ghi nhận từ Q&A 14/07.

## 6. Bảng so sánh (vị trí danh mục đơn giá)

| Tiêu chí | 1 — PM thuần | 2 — HRM thuần | 3 — FM thuần | 4 — Lai (đề xuất) |
|---|---|---|---|---|
| Gần người ra quyết định thực địa | Cao | Thấp | Rất thấp | Cao (override tại PM) |
| Chuẩn hoá + so sánh giữa dự án | Thấp (mỗi dự án một kiểu) | Trung bình | Cao | Cao (khung chuẩn công ty) |
| Khớp dữ liệu người (bậc thợ, tuổi) | Phải đọc HRM (không tránh được) | Sẵn | Không có | Đọc HRM đúng một chiều |
| Tải khai báo khi tăng 30–50% nhân lực mùa vụ | Trung bình | Cao (per người × per job) | Trung bình | Thấp (chỉ gán bậc thợ) |
| FM theo dõi dòng tiền dự án | Phải tổng hợp thêm | Phải tổng hợp thêm | Sẵn | Sẵn (dòng 4 §5.2) |
| Effort | S | M | M | M |
| **Phù hợp tổng thể** | Trung bình | Trung bình | Thấp | **Cao** |

## 7. Đề xuất & Lý do

**Đề xuất: Phương án 4 — mô hình lai**, trong tổng thể ranh giới module §5.0:

1. Mỗi chiều của ma trận đơn giá nằm ở đúng chủ dữ liệu: loại việc + khung giá ở PM (nơi giao việc), hạng người ở HRM (nơi có hồ sơ), chi phí ở FM (nơi xem dòng tiền) — không chiều nào bị chép tay sang nơi khác.
2. Giữ được tiêu chí "giám sát một nơi thao tác": xếp ca, xem chi phí kế hoạch, đổi ca, nghiệm thu ngày — tất cả trong timetable PM.
3. Đơn giá chốt ghi cứng vào dòng bảng công → lịch sử lương không bao giờ bị đổi ngược, khớp quyết định đợt 1.
4. Tránh đúng cái bẫy của hình mẫu Connecteam ở quy mô mùa vụ (đơn giá khai per người); vẫn giữ ưu điểm của nó (thấy chi phí ngay trên lịch, điều kiện gán người vào ca).
5. Ruleset đơn giá theo tập nhân sự đáp ứng yêu cầu trả khác biệt theo tuổi/giới của PO bằng một cơ chế tổng quát (dùng được cho mọi nhóm đặc thù, kể cả thoả thuận riêng với một người = tập nhân sự 1 người), giữ hồ sơ nhân sự sạch khỏi logic giá.

**Khi nào cần xem lại:** nếu số ruleset phình lớn (mỗi tổ một rule, chồng chéo nhau) thì chi phí quản trị vượt lợi ích — khi đó cân nhắc đưa một phần tiêu chí phổ biến (ví dụ bậc thợ mở rộng) vào khung chuẩn thay vì rule rời.

## 8. Next Steps

Trình tự theo quyết định phasing của PO (mục tiêu: bảng lương cơ bản trước, lễ/phép/OT sau):

1. Trả lời Open Questions (§10) — ưu tiên câu 1–2 (ruleset đơn giá) và câu 4 (công chuẩn kỳ) vì chặn công thức lương.
2. Chạy `/library-builder` gộp quyết định 2 đợt R&D thành library `library/hrm/attendance/` + `library/pm/`.
3. **Giai đoạn 1 — viết bộ SRS tích hợp:** danh mục loại việc + ma trận đơn giá + ruleset (PM) → timetable + nghiệm thu ngày (PM) → chấm công + bảng công (HRM, cập nhật theo đợt 1) → bảng lương cơ bản (HRM) → nhận chi phí dự án (FM).
4. **Giai đoạn 2 — sau khi tích hợp HRM×PM hoàn thành:** refactor setup nghỉ lễ, nghỉ phép và OT (đối tượng áp dụng, OT 3 loại × hệ số) rồi gắn vào các cột chờ sẵn trên bảng công + công thức lương (§5.3).

## 9. Rủi ro

| Rủi ro | Khả năng xảy ra | Mức tác động | Cách giảm thiểu |
|---|---|---|---|
| Ruleset đơn giá theo giới/tuổi cho cùng việc có thể trở thành chứng cứ vi phạm Điều 90 BLLĐ khi thanh tra lao động (PO đã quyết định hỗ trợ) | Trung bình | Cao | Thiết kế đặt quyền cấu hình + trách nhiệm về phía khách hàng (tập nhân sự do khách tự định nghĩa, hệ thống không suy từ giới tính/ngày sinh); ghi vết đầy đủ ai tạo rule; giữ điều kiện gán việc <18 tuổi trên loại việc như lớp bảo vệ độc lập. |
| Nhiều ruleset chồng lên nhau (một người khớp 2+ rule) → đơn giá không đoán trước được | Trung bình | Trung bình | *(Chốt PO 15/07)* Trường độ ưu tiên bắt buộc, số cao thắng; cảnh báo khi tạo rule có tập nhân sự giao nhau nhưng vẫn cho tạo. |
| Timetable bị sửa sau khi ca đã chấm công/nghiệm thu → công và tiền nhảy ngược | Cao | Cao | Khoá ca đã có sự kiện chấm công: đổi phải qua "điều chỉnh có ghi vết", dòng công tính lại và đánh dấu đã điều chỉnh. |
| Nghiệm thu cá nhân hằng ngày quá tải cho giám sát (tổ 30–50 người × từng người × từng ngày) | Cao | Trung bình | *(Chốt PO 15/07)* Nghiệm thu theo lô trên timetable: xác nhận cả tổ đạt trong 1 thao tác, chỉ mở riêng người cần sửa khối lượng/đánh không đạt — kết quả vẫn per cá nhân. |
| Một người làm 2 dự án trong 1 ngày → chi phí phân bổ sai dự án | Trung bình | Trung bình | Đơn vị phân bổ là **ca** (không phải ngày): mỗi ca thuộc đúng một dự án; bảng công ngày gồm nhiều dòng ca. |
| Override đơn giá per dự án bị lạm dụng, mất chuẩn công ty | Trung bình | Trung bình | Override bắt buộc người duyệt + lý do + ghi vết; FM có báo cáo chênh lệch so khung chuẩn. |
| PM sập/không truy cập được ở hiện trường → không xếp được ca, không nghiệm thu | Thấp | Cao | Kế thừa yêu cầu chịu mạng yếu của đợt 1: thao tác timetable + nghiệm thu hoạt động ngoại tuyến, đồng bộ khi có sóng. |

## 10. Open Questions

Đã chốt 15/07 (chuyển khỏi danh sách): ruleset do Nhân sự (HRM) tạo, PM chỉ đọc · rule chồng nhau lấy theo số độ ưu tiên (cao thắng) + cảnh báo giao nhau · công chuẩn kỳ theo lịch thực tế từng người từng tháng · nghiệm thu ngày xác nhận cả tổ 1 lần + chỉnh riêng người lệch (kết quả per cá nhân).

Còn lại:

1. **Tập nhân sự của ruleset** định nghĩa bằng chỉ định từng người, theo tổ đội, hay cả hai? Rule áp cho **mọi loại việc** hay bắt buộc khai theo từng loại việc?
2. **Task kiểu Jira**: task có bắt buộc gắn với ca timetable không, hay hai lớp lỏng (task chỉ gắn dự án/hạng mục)? Ảnh hưởng độ chi tiết báo cáo tiến độ vs chi phí.
3. **Override đơn giá theo dự án:** ai được sửa, ai duyệt (chỉ huy dự án? kế toán trưởng?)? Có trần chênh lệch so khung chuẩn không?
4. **Lương tháng hành chính** lấy từ module Hợp đồng (CT) — xác nhận; người chưa có hợp đồng số hoá thì nhập ở đâu?
