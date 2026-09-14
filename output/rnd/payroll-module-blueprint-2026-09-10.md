# Module Tính lương — Product Narrative và Functional Module Blueprint

> **Tài liệu lịch sử:** Entry point và Decision Register hiện hành của Payroll nằm tại
> [Module Research Blueprint — Tính lương](../modules/payroll/README.md). Tài liệu này giữ vai
> trò appendix thiết kế chi tiết; khi có khác biệt, blueprint trung tâm là source of truth.

| | |
|---|---|
| **Ngày** | 10/09/2026 |
| **Người lập** | BA/PO — hieudt |
| **Mục đích** | Mô tả module Tính lương của Connext ERP dưới góc nhìn sản phẩm, để PO, BA, Designer, Developer và stakeholder nghiệp vụ cùng hình dung module trước khi viết BRD, SRS hoặc tạo Epic. Không phải thiết kế cơ sở dữ liệu, giao tiếp hệ thống hay kiến trúc phần mềm. |
| **Nguồn** | Bộ tài liệu `erp-docs` (persona, ATT, WS, OT, LV, HLD, ST, PT, DP, PF, CT, PM, APV, WFA, NTF, RBAC); [Hiện trạng tài liệu](payroll-current-state-2026-09-09.md); [Tổng hợp MISA](../research/Misa-Payroll-System-Synthesis-2026-09-09.md); [Phân tích khoảng trống](payroll-gap-analysis-2026-09-09.md); [Tham số pháp lý](../research/vn-payroll-legal-parameters-2026-09-09.md); [Kế hoạch chia lát](../plans/payroll-module-2026-09-09.md). |
| **Quy ước nhãn** | `[Đã có căn cứ]` dẫn được từ tài liệu hiện có (ghi file, ID hoặc dòng) · `[Suy luận nghiệp vụ]` hợp lý nhưng chưa được stakeholder xác nhận · `[Đề xuất]` phương án do người lập đề xuất · `[Cần làm rõ]` thiếu thông tin hoặc cần PO quyết. |
| **Quy ước số** | Mọi tỷ lệ đóng, mức giảm trừ, biểu thuế, lương tối thiểu, ngưỡng và hạn mức được gọi là **chính sách có hiệu lực theo thời gian**. Giá trị hiện hành và văn bản nằm ở tài liệu tham số pháp lý. Số trong ví dụ là **số minh hoạ**, không phải quy định. |
| **Quyết định PO đã có** | 20 quyết định ngày 09/09/2026 (tổng hợp MISA §9 và hiện trạng §7). Trong tài liệu này chúng được coi là `[Đã có căn cứ]` và ghi "quyết định PO". |

## Mục lục và cách đọc

| Mục | Nội dung | Ai nên đọc trước |
|---|---|---|
| A | Module Tính lương trong một trang | Mọi người |
| B | Actor và ranh giới trách nhiệm | PO, HR, Kế toán, Designer |
| C | Quy trình end-to-end: thiết lập, vận hành một kỳ, sau kỳ | Mọi người; Dev đọc C2 và C3 |
| D | Bản đồ thành phần nghiệp vụ | BA, Designer, Dev |
| E | Dòng chảy dữ liệu nghiệp vụ | BA, Dev |
| F | Ví dụ xuyên suốt | Mọi người |
| G | Tình huống nghiệp vụ cần thiết kế | PO, BA, Dev |
| H | Checklist cấu hình để go-live | HR, Kế toán, triển khai |
| I | Gap analysis cho kế hoạch hiện tại | PO, BA |
| J | Đề xuất phạm vi sản phẩm | PO |
| K | Câu hỏi PO cần quyết định | PO |

Mười sáu câu hỏi mà một người chưa biết module phải trả lời được sau khi đọc, và mục trả lời:

| # | Câu hỏi | Mục |
|---|---|---|
| 1 | Module giải quyết vấn đề gì? | A |
| 2 | Module phục vụ những actor nào? | A, B |
| 3 | Mỗi actor dùng module để hoàn thành việc gì? | B |
| 4 | Trước kỳ lương đầu tiên, doanh nghiệp phải cấu hình gì? | C1, H |
| 5 | Trong mỗi kỳ, HR và Kế toán lần lượt làm gì? | C2, sơ đồ 2 và 7 |
| 6 | Hệ thống lấy dữ liệu đầu vào từ đâu? | E, sơ đồ 1 và 4 |
| 7 | Dữ liệu nào do HR sở hữu, dữ liệu nào do Kế toán sở hữu? | B, E |
| 8 | Khi nào dữ liệu được kiểm tra, chốt và khoá? | C2, sơ đồ 3 |
| 9 | Hệ thống thực hiện những bước xử lý nào? | C2, sơ đồ 4 |
| 10 | Người dùng kiểm tra và xử lý sai lệch thế nào? | C2, C3, sơ đồ 6 |
| 11 | Ai được sửa, ai kiểm tra, ai duyệt, ai chỉ xem? | B, sơ đồ 3 |
| 12 | Sau khi duyệt, hệ thống tạo ra đầu ra gì? | C2, D, sơ đồ 4 |
| 13 | Một con số trên phiếu lương truy ngược về dữ liệu và chính sách nào? | E, F, sơ đồ 4 |
| 14 | Truy lĩnh, truy thu, điều chỉnh, khiếu nại xử lý thế nào? | C3, G, sơ đồ 6 |
| 15 | Các thành phần phụ thuộc nhau ra sao? | D, sơ đồ 5 |
| 16 | Những quyết định nào PO vẫn cần đưa ra? | K |

---

## A. Module Tính lương trong một trang

**Vấn đề module giải quyết.** Cuối tháng, kế toán lương phải gom công từ nhiều nơi, gõ lại công thức Excel, tự nhớ mức bảo hiểm và thuế mới đổi, rồi trả lời từng khiếu nại bằng cách lật lại file tháng trước. Persona Kế toán lương ghi nhận việc này tốn nhiều ngày mỗi tháng và 30 phút cho mỗi khiếu nại `[Đã có căn cứ: PERSONA.ERP-Accountant L68–L74]`. HR Manager phải gộp Excel chấm công từ nhiều nông trại và tự sửa công thức khi mức bảo hiểm đổi `[Đã có căn cứ: PERSONA.ERP-HR-Manager L76–L77]`. Nhân viên nhận phiếu lương giấy ép plastic, không có chỗ tra cứu khi khiếu nại `[Đã có căn cứ: PERSONA.ERP-Staff L71]`. Công nhân nông trường bị tranh cãi lương khoán vì không có chứng từ `[Đã có căn cứ: BRD.ERP.PM L33]`.

Module Tính lương lấy dữ liệu **đã chốt** ở các module khác (bảng công đã khoá, nghiệm thu ca đã đóng băng đơn giá, hợp đồng và phụ cấp hiệu lực, chính sách bảo hiểm và thuế hiệu lực tại kỳ), tính ra số tiền phải trả cho từng người, cho mỗi số tiền một lời giải thích, đưa qua một lần duyệt, rồi không đổi nữa. Sai lệch phát hiện sau đó đi thành dòng điều chỉnh ở kỳ sau, có ngày gốc.

**Actor chính.** Kế toán lương lập và tính; HR Manager duyệt bảng lương; Kế toán trưởng duyệt chi ở module Tài chính; HR Officer và HR Manager giữ dữ liệu người và công; nhân viên xem, xác nhận hoặc thắc mắc phiếu lương; tổ trưởng xác nhận thay người không có tài khoản `[Đã có căn cứ: quyết định PO 14, A4]`.

**Điểm bắt đầu.** Kỳ công tháng được kế toán khoá ở module Chấm công. Khi khoá, hệ thống chuyển cho lương mỗi người một dòng số liệu tách cột: công chuẩn, công đi làm, công phép theo loại, công lễ, nghỉ không lương, vắng, giờ làm thêm thô theo ba loại ngày, giờ và sản lượng đã nghiệm thu `[Đã có căn cứ: SRS.ERP.ATT.001 §1.4.5, RULE-ATT-09]`. Kỳ lương trùng kỳ công `[Đã có căn cứ: quyết định PO 5]`.

**Điểm kết thúc.** Bảng lương đã duyệt được xuất cho module Tài chính để chi trả; phiếu lương chính thức đến tay nhân viên; bảng kê bảo hiểm và thuế tháng đến tay kế toán để kê khai ngoài hệ thống `[Đã có căn cứ: quyết định PO 18]`.

**Giá trị cho từng bên**

| Bên | Nhận được gì |
|---|---|
| HR | Không phải gộp Excel công, không phải sửa công thức khi mức pháp lý đổi; thấy bảng lương trước khi ký; biến động nhân sự trong kỳ được tính đúng theo ngày hiệu lực. |
| Kế toán lương | Chạy được trọn một kỳ trong hệ thống, mỗi ô có nguồn và tham số; sai lệch đi đường có vết; xuất Excel đối chiếu được với phần mềm kế toán và ngân hàng. |
| Người duyệt | Biết bảng đang chờ ai, thay đổi so với kỳ trước là gì, thắc mắc còn mở bao nhiêu; ký một lần, số không đổi sau khi ký. |
| Nhân viên | Xem phiếu lương trên điện thoại, bấm vào từng số để thấy công thức, xác nhận hoặc thắc mắc trước khi lương chốt, tra cứu lại các kỳ trước. |
| Tổ trưởng và công nhân nông trường | Tiền theo ca dẫn ngược được về ca, việc, đơn giá và người nghiệm thu; hết tranh cãi lương khoán bằng lời. |

**Module không chịu trách nhiệm**

- Chi trả, lệnh chuyển ngân hàng, nhiều đợt chi, hạch toán: module Tài chính `[Đã có căn cứ: quyết định PO 18]`.
- Kê khai và quyết toán thuế, kê khai bảo hiểm: kế toán làm ngoài hệ thống bằng bảng kê xuất ra `[Đã có căn cứ: gap analysis §3 mục 19]`.
- Hồ sơ, hợp đồng, phòng ban, vị trí: các module HRM tương ứng.
- Chấm công, lịch làm việc, phép, làm thêm giờ, nghỉ lễ: các module HRM tương ứng; lương chỉ đọc kết quả đã chốt.
- Phân công và nghiệm thu ca: module Dự án; lương chỉ đọc dòng công ca.
- Đơn từ và luồng duyệt đơn: module Phê duyệt.
- Lao động thuê ngoài qua nhà thầu: không có dòng trên bảng lương, đi đường đối soát nhà thầu `[Đã có căn cứ: RULE-PM-08, RULE-ATT.001-27]`.

### Sơ đồ 1 — Vị trí của module Tính lương trong ERP

Mục đích: cho người đọc thấy ai đưa gì vào module, module trả gì cho ai.

```mermaid
flowchart LR
  subgraph NGUOI["Người dùng"]
    HRO["HR Officer / HR Manager"]
    KTL["Kế toán lương"]
    NDUYET["HR Manager duyệt · Kế toán trưởng duyệt chi"]
    NV["Nhân viên · Tổ trưởng"]
  end
  subgraph NGUON["Module cung cấp dữ liệu"]
    HS["Hồ sơ nhân viên"]
    HD["Hợp đồng lao động"]
    PC["Phụ cấp"]
    LLV["Lịch làm việc"]
    CC["Chấm công (kỳ công đã khoá)"]
    NP["Nghỉ phép · Nghỉ lễ"]
    OT["Làm thêm giờ (chính sách hệ số)"]
    DA["Dự án: nghiệm thu ca, đơn giá đóng băng"]
  end
  subgraph LUONG["Module Tính lương"]
    CH["Cấu hình: khoản lương, mẫu bảng lương, chính sách BH và thuế"]
    KY["Kỳ lương: lập, tính, kiểm tra, duyệt"]
    DR["Đầu ra: bảng lương, phiếu lương, bảng kê, Excel"]
  end
  subgraph NHAN["Bên nhận"]
    FM["Tài chính: chi trả, hạch toán (chưa có tài liệu)"]
    KK["Kê khai thuế, BHXH (ngoài hệ thống)"]
    TB["Thông báo"]
  end
  HRO --> HS
  HRO --> HD
  HRO --> CC
  KTL --> CH
  KTL --> KY
  NDUYET --> KY
  HS --> KY
  HD --> KY
  PC --> CH
  LLV --> CC
  NP --> CC
  OT --> KY
  CC --> KY
  DA --> KY
  CH --> KY
  KY --> DR
  DR --> FM
  DR --> KK
  DR --> NV
  KY --> TB
  NV --> KY
```

Người đọc cần thấy:

- Module Tính lương không tạo dữ liệu người hay công; nó chỉ đọc dữ liệu đã chốt ở nơi khác `[Đã có căn cứ: RULE-ATT-09, RULE-TMB.004-13]`.
- Hai đường vào tiền công: bảng công đã khoá cho nhân sự Hành chính, dòng công ca cho nhân sự Công nhật và Tự do `[Đã có căn cứ: RULE-PM-04, quyết định PO 3]`.
- Nhân viên có đường vào ngược: xác nhận hoặc thắc mắc phiếu lương trước khi duyệt `[Đã có căn cứ: quyết định PO A4]`.
- Module Tài chính và phần kê khai nằm ngoài; Tài chính hiện chưa có tài liệu `[Cần làm rõ]`.

**Nếu giải thích module Tính lương cho người mới trong 2 phút, có thể hiểu như sau:** mỗi tháng, sau khi kế toán khoá bảng công, hệ thống có sẵn cho từng người số công, số giờ làm thêm và số ca đã nghiệm thu. Kế toán lương bấm lập bảng lương theo mẫu đã cấu hình; hệ thống nhân các con số đó với lương hợp đồng, đơn giá đã đóng băng, phụ cấp, hệ số làm thêm, rồi trừ bảo hiểm và thuế theo mức đang hiệu lực. Mỗi ô đều bấm ra được nguồn. Nhân viên xem phiếu lương nháp trên điện thoại, xác nhận hoặc thắc mắc trong vài ngày. Hết thắc mắc, kế toán gửi HR Manager duyệt. Duyệt xong thì bảng không đổi nữa; Tài chính nhận file để chi, nhân viên nhận phiếu chính thức, kế toán nhận bảng kê để kê khai. Nếu sau đó phát hiện sai, hệ thống không sửa bảng cũ mà ghi dòng điều chỉnh ở kỳ sau, có ngày gốc.

---

## B. Actor và ranh giới trách nhiệm

### B1. Bảng actor

| Actor | Mục tiêu | Công việc trong quy trình lương | Dữ liệu chịu trách nhiệm | Quyền quyết định | Điều không được làm |
|---|---|---|---|---|---|
| HR Officer | Hồ sơ đúng, đủ, kịp `[Đã có căn cứ: PERSONA L24, L40–L43]` | Nhập hồ sơ, người phụ thuộc, phụ cấp cá nhân; in hợp đồng; hỗ trợ chốt công và khiếu nại công cấp 1 | Hồ sơ nhân viên, người phụ thuộc, phụ cấp cá nhân | Không quyết định chính sách | Đổi chính sách phụ cấp `[Đã có căn cứ: L24]`; xem lương người khác ngoài phạm vi |
| HR Manager | Chốt công và bảng lương trong 3 ngày đầu tháng, tuân thủ luật `[Đã có căn cứ: PERSONA L55–L56]` | Chốt chấm công và phép; điều chuyển, bổ nhiệm; rà và **duyệt bảng lương** `[Đã có căn cứ: L43, quyết định PO 14]` | Hồ sơ, hợp đồng, phòng ban, chính sách phụ cấp, lịch làm việc | Duyệt hoặc trả về bảng lương | Chạy tính lương; sửa số trên bảng lương |
| Kế toán lương (Accountant) | Chốt lương đúng ngày, khớp ba chiều với kế toán và ngân hàng `[Đã có căn cứ: PERSONA L53–L55]` | Cấu hình khoản lương, mẫu, chính sách BH và thuế; khoá kỳ công `[Đã có căn cứ: ATT.001 §1.3]`; lập, tính, kiểm tra, gửi phiếu, gửi duyệt; nhập khoản cộng trừ; xuất bảng lương và bảng kê; xử lý thắc mắc lương | Cấu hình lương; bảng lương; khoản cộng trừ theo kỳ; dòng điều chỉnh | Tính lại khi còn Nháp; gửi duyệt; tạo điều chỉnh | Sửa hồ sơ, hợp đồng `[Đã có căn cứ: L24, L97]`; ghi đè ô công thức `[Đã có căn cứ: quyết định PO A3]`; duyệt bảng lương của chính mình |
| Kế toán trưởng (Finance Manager) | Ký khi biết số phải nộp và tiền còn `[Đã có căn cứ: PERSONA L3, L19]` | Duyệt chi ở module Tài chính; rà nghĩa vụ thuế cùng kế toán lương | Không sở hữu dữ liệu lương | Duyệt chi; từ chối đề nghị chi | Sửa bảng lương; cấu hình công thức từng dòng `[Đã có căn cứ: L94]` |
| BOD | Ba con số: chi phí lương, biến động, làm thêm `[Đã có căn cứ: PERSONA L3]` | Xem báo cáo quỹ lương; duyệt thay đổi cấu trúc lương 2–5 lần mỗi năm `[Đã có căn cứ: L45]` | Không | Duyệt chính sách lớn | Thao tác trên bảng lương |
| Department Manager | Công tổ đúng, duyệt đơn kịp `[Đã có căn cứ: PERSONA L36, L43]` | Duyệt đơn nghỉ, làm thêm, sửa công; xác nhận công tổ mùng 1–2; đề xuất khen thưởng | Công tổ (qua duyệt đơn) | Duyệt đơn của cấp dưới | Xem lương cấp dưới `[Đã có căn cứ: L28 không truy cập FM]` `[Cần làm rõ: có mở không]` |
| Tổ trưởng | Chốt công cho cả tổ trước khi trời tối `[Đã có căn cứ: PERSONA L3]` | Nghiệm thu ca; xác nhận phiếu lương thay người không có tài khoản `[Đã có căn cứ: quyết định PO A4]` | Kết quả nghiệm thu ca | Xác nhận thay | Sửa giờ chấm công `[Đã có căn cứ: L25]`; xem lương `[Đã có căn cứ: L27]` |
| Nhân viên | Nhận lương đúng và đủ, biết vì sao `[Đã có căn cứ: PERSONA L58–L59]` | Xem phiếu lương nháp và chính thức; xác nhận hoặc thắc mắc; tra cứu kỳ trước | Không | Xác nhận hoặc thắc mắc dòng của mình | Xem người khác |
| System Admin | Nền tảng chạy ổn, có nhật ký `[Đã có căn cứ: PERSONA L3]` | Cấp quyền; hỗ trợ cập nhật mức pháp lý toàn hệ thống `[Đã có căn cứ: L43]` | Vai trò và quyền | Không quyết định nghiệp vụ | Sửa dữ liệu lương `[Đã có căn cứ: L25]` |

### B2. Ai làm gì trong quy trình lương

| Việc | Ai | Căn cứ |
|---|---|---|
| Quản lý hồ sơ và hợp đồng | HR Officer nhập, HR Manager quản trị | `[Đã có căn cứ: HR Officer L24, HR Manager L24; Accountant L97 loại trừ]` |
| Xác nhận biến động vào, chuyển, nghỉ | HR Manager thực hiện; Department Manager đề xuất | `[Đã có căn cứ: HR Manager L44–L46, Dept Manager L47]` |
| Tăng lương như một sự kiện có ngày hiệu lực | Chưa ai nhận | `[Cần làm rõ]` — đề xuất HR Manager, qua phụ lục hợp đồng có cấu trúc |
| Chốt chấm công, phép | Tổ trưởng và Department Manager xác nhận công tổ → HR Manager chốt → Kế toán khoá kỳ | `[Đã có căn cứ: Construction TL L125, Dept Manager L46, HR Manager L43, ATT.001 §1.4.5]` |
| Chốt làm thêm giờ | Đơn OT được duyệt tạo bản ghi; không có bước chốt riêng | `[Đã có căn cứ: RULE-OT-01, RULE-WF.005-09]` |
| Chính sách lương, khoản lương, mẫu bảng lương | Kế toán lương cấu hình; HR Manager và BOD duyệt thay đổi lớn | `[Đã có căn cứ: Accountant L24, L43; BOD L45]` `[Suy luận nghiệp vụ: phân công giữa HR Manager và kế toán cho phụ cấp]` |
| Cập nhật mức pháp lý | Ba persona cùng nhận | `[Cần làm rõ: HR Manager L48, Accountant L43, System Admin L43]` |
| Nhập thưởng, phạt, khoản trừ | Chưa ai nhận | `[Cần làm rõ]` — đề xuất Kế toán lương nhập, có lý do; nguồn đề xuất từ Department Manager |
| Mở kỳ lương và chạy tính | Kế toán lương | `[Đã có căn cứ: Accountant L24, L42]` |
| Kiểm tra và đối chiếu | Kế toán lương; HR Manager rà trước khi duyệt | `[Đã có căn cứ: Accountant L42, HR Manager L43]` |
| Sửa kết quả | Không ai sửa ô công thức; Kế toán lương nhập khoản cộng trừ có lý do khi bảng còn Nháp | `[Đã có căn cứ: quyết định PO A3]` |
| Phê duyệt bảng lương | HR Manager | `[Đã có căn cứ: quyết định PO 14]` |
| Khoá kỳ lương | Trạng thái Đã duyệt là khoá; không có thao tác khoá riêng | `[Đã có căn cứ: quyết định PO 15]` |
| Xuất ngân hàng, hạch toán | Kế toán lương xuất bảng lương; module Tài chính chi và hạch toán | `[Đã có căn cứ: quyết định PO 18]` `[Cần làm rõ: FM chưa có tài liệu]` |
| Phát hành phiếu lương | Kế toán lương gửi; hệ thống phát phiếu chính thức khi Đã duyệt | `[Suy luận nghiệp vụ]` — không persona nào nhận, gán cho người lập bảng |
| Tiếp nhận khiếu nại lương | Kế toán lương; khiếu nại công đi qua HR Officer và đơn sửa công | `[Đã có căn cứ: Accountant L44, HR Officer L45, ATT.003 §1.4.4]` |
| Xem lương người khác | Kế toán lương, HR Manager, Kế toán trưởng (tổng), BOD (tổng) | `[Đã có căn cứ: RBAC.002 hrm.profile.payroll.read; Staff L29 self-scope]` |

### B3. Điểm dễ đùn đẩy giữa HR và Kế toán

- **Thưởng và phạt.** Department Manager đề xuất, HR Manager duyệt hay Kế toán lương nhập? Hiện không ai nhận. Nếu không quy định, khoản này sẽ xuất hiện dưới dạng Excel gửi tay cho kế toán `[Cần làm rõ]`.
- **Tăng lương giữa kỳ.** HR sửa lương trên hồ sơ ghi đè, không có ngày hiệu lực `[Đã có căn cứ: PF.004 FR-PF.004-06, DOC_REVIEW L357]`. Kế toán không biết lương mới áp từ ngày nào. Cần một nơi ghi lịch sử lương có hiệu lực `[Đề xuất: phụ lục hợp đồng có cấu trúc]`.
- **Tài khoản ngân hàng.** Hồ sơ có trường nhưng không persona nào nhận nhập và duyệt đổi `[Cần làm rõ]`. Đổi tài khoản sai làm lệnh chi bị trả về.
- **Cập nhật mức pháp lý.** Ba người cùng nghĩ mình làm; đề xuất Kế toán lương là chủ, HR Manager được thông báo, System Admin chỉ áp giá trị mặc định toàn hệ thống `[Đề xuất]`.
- **Khiếu nại.** Khiếu nại về công đi đường đơn sửa công (HR); khiếu nại về tiền đi đường thắc mắc phiếu lương (Kế toán). Nhân viên không tự phân biệt; hệ thống cần chuyển đúng đường `[Suy luận nghiệp vụ]`.
- **Phát hành phiếu lương.** Không persona nào nhận; đề xuất phiếu nháp do kế toán gửi, phiếu chính thức do hệ thống phát khi duyệt `[Đề xuất]`.

---
## C. Quy trình end-to-end

Quy trình có ba giai đoạn: thiết lập một lần và theo thời gian trước khi chạy lương; vận hành lặp lại mỗi kỳ; xử lý sau kỳ.

### C1. Thiết lập trước khi chạy lương

Bước này giải quyết vấn đề "kế toán tự nhớ công thức và mức pháp lý trong đầu hoặc trong Excel". Mọi quy tắc phải nằm trong hệ thống, có ngày hiệu lực, trước khi lập kỳ lương đầu tiên.

| Cấu hình | Là gì | Giải quyết vấn đề gì | Ai cấu hình | Khi nào | Phạm vi áp dụng | Hiệu lực theo thời gian | Hậu quả nếu thiếu hoặc sai |
|---|---|---|---|---|---|---|---|
| Kỳ lương và lịch trả lương | Kỳ lương trùng kỳ công tháng đã khoá `[Đã có căn cứ: quyết định PO 5]`; ngày trả lương là mốc của Tài chính | Không có hai mốc chốt khác nhau giữa công và lương | Kế toán lương | Một lần | Toàn công ty | Không đổi theo kỳ | Không lập được kỳ lương khi kỳ công chưa khoá |
| Nhóm nhân viên (payroll group) | `[Đề xuất]` Không có nhóm riêng; **mẫu bảng lương** bắt người theo chế độ tính công (Hành chính, Công nhật, Tự do) và phạm vi đơn vị | Hai nhóm nhân sự khác cách tính mà không cần hai module | Kế toán lương | Một lần, sửa khi có mẫu mới | Theo nhóm | Theo kỳ | Người rơi vào hai mẫu hoặc không mẫu nào → không tính được `[Cần làm rõ: người lai]` |
| Cơ cấu thu nhập và khoản lương (thành phần lương) | Danh mục biến: nguồn dữ liệu, tính chất thu nhập hay khấu trừ, cờ thuế ba trạng thái và định mức miễn, công thức, hiển thị trên phiếu lương `[Đã có căn cứ: quyết định PO 10, 11]` | Mọi số trên bảng lương đều có tên và nguồn | Kế toán lương | Một lần; thêm khoản khi có chính sách mới | Toàn công ty | Theo kỳ | Thiếu khoản → không có cột; sai cờ thuế → thuế sai |
| Công thức và quy tắc tính | Công thức của khoản và công thức ghi đè trong mẫu, hiệu lực từ kỳ | Không sửa công thức làm đổi kỳ đã duyệt | Kế toán lương | Theo thời gian | Theo mẫu | Theo kỳ | Sửa không có hiệu lực → kỳ cũ tính lại ra số khác |
| Lương theo hợp đồng | Lương thoả thuận, lương cơ bản, lương đóng bảo hiểm, tỉ lệ hưởng lương, ngày hiệu lực `[Cần làm rõ: hiện chỉ có ảnh chụp lúc ký, CT.005 §5.1]` | Trả lời "lương hiệu lực tại ngày X" | HR Officer nhập, HR Manager duyệt | Theo từng nhân viên, khi ký hoặc điều chỉnh | Từng người | Theo ngày hiệu lực | Đổi lương giữa kỳ tính sai; lương đóng BH lấy nhầm trường |
| Phụ cấp | Danh mục phụ cấp với đơn vị ngày, tháng, năm; cờ thuế, định mức miễn, cờ tính vào lương đóng BH, cơ sở quy đổi ngày `[Đã có căn cứ: ST.001; quyết định PO 17]`; gán theo chức vụ và theo người | Phụ cấp theo ngày nhân đúng công; phụ cấp chức vụ đổi theo điều chuyển | Kế toán lương (chính sách), HR Officer (gán người) | Một lần; gán khi có biến động | Theo chức vụ và từng người | Theo ngày hiệu lực `[Cần làm rõ: PT.005 §2.5]` | Phụ cấp ăn ca trả cả ngày nghỉ; phụ cấp chức vụ cũ còn trả sau điều chuyển |
| Thưởng và khấu trừ | Loại khoản cộng và khoản trừ thủ công theo kỳ, có lý do và người nhập `[Đã có căn cứ: quyết định PO 1, A3]` | Không ghi đè ô công thức nhưng vẫn có chỗ cho thưởng, phạt, truy thu | Kế toán lương | Theo từng kỳ | Từng người | Theo kỳ | Không có → sửa tay ngoài hệ thống, mất vết |
| Chấm công, nghỉ phép, làm thêm giờ | Thuộc module khác; lương chỉ đọc dòng chốt kỳ và chính sách hệ số OT `[Đã có căn cứ: RULE-ATT-09, OT.001–005]` | Không tính lại công trong lương | HR Manager, Kế toán khoá kỳ | Mỗi kỳ | Toàn công ty | Kỳ công | Kỳ công chưa khoá → không lập được bảng lương |
| Thuế TNCN | Biểu thuế, giảm trừ bản thân và người phụ thuộc, ngưỡng khấu trừ, định mức miễn: chính sách có hiệu lực theo thời gian `[Đã có căn cứ: quyết định PO 20]`; phương pháp theo người `[Cần làm rõ: chờ PF, CT]` | Mức đổi giữa năm không phải sửa công thức | Kế toán lương | Theo thời gian, 1–2 lần mỗi năm | Toàn công ty; theo người cho phương pháp | Theo ngày hiệu lực | Sai thuế, bị phạt `[Đã có căn cứ: Accountant L74]` |
| BHXH và các khoản đóng góp | Tỷ lệ hai phía, mức tham chiếu, trần, lương tối thiểu vùng, điều kiện tham gia, kinh phí và đoàn phí công đoàn: chính sách có hiệu lực `[Đã có căn cứ: quyết định PO 20]` | Truy thu bảo hiểm khi mức đổi | Kế toán lương | Theo thời gian | Toàn công ty; vùng theo nơi làm việc | Theo ngày hiệu lực | Sót người khi mức đổi `[Đã có căn cứ: Accountant L73]` |
| Người phụ thuộc | Danh sách có tháng bắt đầu và kết thúc giảm trừ `[Cần làm rõ: PF.001 chưa có cấu trúc]` | Giảm trừ đúng tháng | HR Officer | Theo từng nhân viên | Từng người | Theo tháng | Giảm trừ sai |
| Lương khoán và sản lượng | Đơn giá theo loại việc và nghiệm thu ca thuộc module Dự án; lương chỉ đọc dòng công ca `[Đã có căn cứ: JOB.001, TMB.004, quyết định PO 3]` | Tiền theo ca dẫn ngược được | Quản lý dự án (đơn giá), Tổ trưởng (nghiệm thu) | Mỗi kỳ | Nhân sự Công nhật, Tự do | Đơn giá đóng băng theo ca | Ca chưa nghiệm thu lúc khoá không được tính, đi qua bổ sung kỳ sau |
| Phân bổ chi phí theo phòng ban, dự án | Dòng công ca đã mang dự án và hạng mục `[Đã có căn cứ: PRJ.001 §Downstream]`; phân bổ là việc của Tài chính | Báo cáo chi phí theo dự án | `[Cần làm rõ: FM chưa có tài liệu]` | — | — | — | Không ảnh hưởng tính lương |
| Quy trình kiểm tra và phê duyệt | Vòng đời sáu trạng thái; HR Manager duyệt; hạn phản hồi phiếu lương `[Đã có căn cứ: quyết định PO 13, 14, 15]` | Ai duyệt cái gì là rõ | Kế toán lương (hạn), quản trị (quyền) | Một lần | Toàn công ty | Không | Duyệt ngoài hệ thống, không có vết |
| Mẫu bảng lương và phiếu lương | Cột, nhóm cột, công thức ghi đè, cột hiện trên phiếu lương | Bảng lương và phiếu cùng một nguồn | Kế toán lương | Một lần; sửa có hiệu lực từ kỳ | Theo nhóm | Theo kỳ | Phiếu lương thiếu dòng giải thích |
| File chuyển ngân hàng | Mẫu Excel theo ngân hàng, hình thức nhận lương của từng người | Chi trả không nhập lại | Kế toán lương xuất; Tài chính chi `[Đã có căn cứ: quyết định PO 18]` | Một lần | Từng người (tài khoản) | Không | `[Cần làm rõ: ai nhập tài khoản ngân hàng]` |
| Dữ liệu hạch toán | Thuộc Tài chính | — | `[Cần làm rõ]` | — | — | — | — |
| Phân quyền và bảo mật dữ liệu lương | Quyền xem và sửa lương theo RBAC.002; tầng 0 xem lương của mình `[Đã có căn cứ: RBAC.001 §1.2, RBAC.002]` | Ai thấy lương ai | Quản trị module, System Admin | Một lần | Theo vai trò | Không | Lộ lương; Department Manager không xem được cấp dưới `[Cần làm rõ]` |

Phân loại cấu hình:

| Loại | Hạng mục |
|---|---|
| Một lần | Kỳ lương, mẫu bảng lương, danh mục khoản lương, mẫu Excel, phân quyền |
| Có hiệu lực theo thời gian | Công thức và mẫu (theo kỳ), tham số thuế, tham số bảo hiểm, lương tối thiểu vùng, định mức miễn, hệ số làm thêm (OT.001–005) |
| Theo nhóm nhân viên | Mẫu bảng lương theo chế độ tính công và đơn vị; phụ cấp theo chức vụ |
| Theo từng nhân viên | Lương hợp đồng có hiệu lực, phụ cấp cá nhân, người phụ thuộc, phương pháp thuế, tham gia bảo hiểm, tài khoản ngân hàng, hình thức nhận lương |
| Theo từng kỳ | Khoản cộng trừ thủ công, tạm ứng (cột), hạn phản hồi phiếu lương |

### C2. Vận hành một kỳ lương

Bảng dưới mô tả một kỳ đi từ mở đến lưu trữ. Bước 15 và 17 thuộc module Tài chính; module Lương chỉ xuất và nhận trạng thái `[Đã có căn cứ: quyết định PO 18]`.

| # | Bước | Actor chính | Người dùng làm gì | Hệ thống hỗ trợ gì | Đầu vào | Điều kiện hoàn thành | Kết quả | Lỗi, ngoại lệ |
|---|---|---|---|---|---|---|---|---|
| 1 | Mở kỳ lương | Kế toán lương | Chọn kỳ công đã khoá và mẫu bảng lương | Chặn nếu kỳ công chưa khoá hoặc đã có bảng cùng kỳ và mẫu; ghi lại phiên bản mẫu và tham số hiệu lực | Kỳ công đã khoá, mẫu hiệu lực | Bảng ở trạng thái Nháp | Bảng lương Nháp, chưa có dòng | Kỳ công đang mở → báo chờ khoá |
| 2 | Xác định danh sách nhân viên | Hệ thống | Xem danh sách, thêm ngoại lệ có lý do | Lấy người thuộc phạm vi mẫu có dòng chốt kỳ hoặc dòng công ca; cảnh báo người có hợp đồng hiệu lực nhưng không có dữ liệu công | Dòng chốt kỳ, hợp đồng, chế độ tính công | Mỗi người thuộc đúng một bảng của kỳ `[Đề xuất: ràng buộc cứng]` | Danh sách dòng | Người thuộc hai mẫu → chặn `[Cần làm rõ]` |
| 3 | Thu thập dữ liệu đầu vào | Hệ thống | Không | Đọc dòng chốt kỳ, dòng công ca, hợp đồng và phụ cấp hiệu lực, người phụ thuộc, chính sách hiệu lực tại kỳ; nhận phần bổ sung kỳ trước thành dòng điều chỉnh | Các nguồn ở mục E | Đủ nguồn cho mọi dòng | Bảng nguồn của kỳ | Thiếu hợp đồng, thiếu lương đóng BH → cảnh báo chặn |
| 4 | Kiểm tra thiếu và bất thường | Kế toán lương | Xem bảng kiểm tra | Liệt kê: thiếu hợp đồng hiệu lực, thiếu mã số thuế, lương đóng BH trống, công bằng 0, ca chưa nghiệm thu bị loại, chênh lớn so kỳ trước `[Suy luận nghiệp vụ: ngưỡng là cấu hình]` | Bảng nguồn | Không còn lỗi chặn | Danh sách lỗi và cảnh báo | Lỗi chặn còn → không tính được |
| 5 | Trả dữ liệu lỗi về đúng chủ | Kế toán lương → HR | Gửi yêu cầu sửa kèm dòng lỗi | Ghi ai được yêu cầu, hạn; khi HR sửa xong, bảng nhận cờ "nguồn đã đổi" | Danh sách lỗi | HR đã sửa hồ sơ, hợp đồng hoặc mở lại kỳ công | Nguồn được sửa | Kỳ công phải mở lại → ATT mở lại rồi khoá lại `[Đã có căn cứ: BR-ATT-07]` |
| 6 | Chốt và khoá dữ liệu nguồn | Kế toán (ATT), HR (hồ sơ) | Khoá kỳ công; xác nhận hồ sơ | ATT chuyển dòng chốt kỳ; lương ghi phiên bản nguồn đã dùng | Nguồn đã sửa | Kỳ công đã khoá; bảng lương ở Nháp với nguồn mới | Nguồn ổn định | Sửa nguồn sau bước này khi bảng ≥ Chờ duyệt → chỉ qua bổ sung kỳ sau `[Đề xuất]` |
| 7 | Tính lương thử | Kế toán lương | Bấm tính | Tính mọi ô theo mẫu, sinh phiên bản kết quả; không cho ghi đè ô công thức | Nguồn, chính sách hiệu lực | Không lỗi chặn | Bảng Đã tính, phiên bản v1 | Ô lỗi, thực nhận âm → về Nháp |
| 8 | Giải thích kết quả từng người | Kế toán lương, HR Manager | Bấm vào ô | Hiện công thức, giá trị từng vế, nguồn (dòng chốt kỳ, ca, hợp đồng, phụ cấp), phiên bản chính sách | Bảng Đã tính | Mọi ô có nguồn | Lời giải thích | Ô không có nguồn → lỗi mẫu |
| 9 | Đối chiếu với nguồn và kỳ trước | Kế toán lương | Xem bảng so sánh | So tổng theo cột với kỳ trước, so với nguồn hiện tại (chỉ đọc), liệt kê người mới, người nghỉ, người đổi lương | Bảng Đã tính, kỳ trước | Kế toán xác nhận đã rà | Danh sách chênh lệch | Chênh lớn → cảnh báo, không chặn |
| 10 | Điều chỉnh có kiểm soát | Kế toán lương | Nhập khoản cộng trừ thủ công có lý do; yêu cầu HR sửa nguồn | Chỉ nhận khoản thủ công khi bảng ở Nháp hoặc Đã tính; ghi người và lý do; sửa xong bảng về Nháp | Lý do, số tiền | Khoản được ghi | Dòng khoản thủ công | Ghi đè ô công thức → không cho phép |
| 11 | Tính lại, tạo phiên bản mới | Kế toán lương | Bấm tính lại | Sinh v+1; giữ phiên bản cũ chỉ đọc; đánh dấu phiếu đã gửi ở phiên bản cũ là lỗi thời | Bảng có thay đổi | Không lỗi chặn | Bảng Đã tính v+1 | `[Cần làm rõ: gửi lại phiếu cho tất cả hay chỉ người có thay đổi]` |
| 12 | Gửi phiếu lương nháp, nhận xác nhận | Kế toán lương, nhân viên, tổ trưởng | Gửi phiếu kèm hạn; nhân viên xác nhận hoặc thắc mắc | Phiếu gắn phiên bản; thắc mắc tạo mục xử lý gắn dòng; hết hạn coi là đồng ý; tổ trưởng xác nhận thay `[Đã có căn cứ: quyết định PO A4]` | Bảng Đã tính | Hết thắc mắc mở hoặc hết hạn | Trạng thái xác nhận từng dòng | Thắc mắc đúng → bước 10 |
| 13 | Trình duyệt | Kế toán lương | Gửi duyệt | Chặn nếu còn thắc mắc mở; khoá khoản thủ công và mẫu cho kỳ | Bảng Đã tính đủ điều kiện | Bảng Chờ duyệt | Thông báo HR Manager | — |
| 14 | Xử lý bị từ chối | HR Manager, Kế toán lương | HR Manager trả về kèm lý do | Bảng về Đã tính; lưu lý do; mở lại khoản thủ công | Lý do | Kế toán sửa và tính lại | Về bước 10–13 | — |
| 15 | Phê duyệt và khoá | HR Manager | Duyệt | Bảng Đã duyệt, bất biến; phiếu lương chính thức thay nháp; bảng kê BHXH và thuế sinh ra `[Đã có căn cứ: quyết định PO 15]` | Bảng Chờ duyệt phiên bản mới nhất | Đã duyệt | Bảng lương chính thức | Không mở lại; sai lệch đi kỳ sau |
| 16 | Xuất dữ liệu cho Tài chính và ngân hàng | Kế toán lương | Xuất Excel bảng lương, file theo mẫu ngân hàng, danh sách tiền mặt | Xuất từ bảng Đã duyệt; ghi lần xuất | Bảng Đã duyệt | File đã xuất | Đề nghị chi cho Tài chính | Tài khoản trống → dòng rơi vào danh sách tiền mặt `[Cần làm rõ]` |
| 17 | Phát hành phiếu lương chính thức | Hệ thống | Không | Phiếu chính thức trên ứng dụng, tra cứu kỳ trước | Bảng Đã duyệt | Mọi người có phiếu | Phiếu lương | Người không tài khoản → qua tổ trưởng hoặc bản in `[Cần làm rõ]` |
| 18 | Ghi nhận trạng thái thanh toán và lưu lịch sử | Tài chính, Hệ thống | Tài chính báo đã chi | Bảng chuyển Đã chi trả khi đợt cuối; nhật ký lưu mọi chuyển trạng thái, phiên bản, khoản thủ công, thắc mắc | Trạng thái từ Tài chính | Đã chi trả | Hồ sơ kỳ lương hoàn chỉnh | Chi thiếu là việc của Tài chính, không thành dòng lương `[Đề xuất]` |

#### Sơ đồ 2 — Ai làm gì trong một kỳ lương (tổng quan)

Mục đích: tách rõ việc của HR, việc của Kế toán lương, việc hệ thống tự làm, việc của người duyệt và của nhân viên; thấy bốn vòng lặp.

```mermaid
flowchart TB
  subgraph HR["HR Officer · HR Manager"]
    H1["Chuẩn bị hồ sơ, hợp đồng, phụ cấp hiệu lực"]
    H2["Chốt chấm công, phép; xác nhận công tổ"]
    H3["Sửa dữ liệu bị trả về"]
  end
  subgraph KT["Kế toán lương"]
    K1["Khoá kỳ công"]
    K2["Mở kỳ lương theo mẫu"]
    K3["Kiểm tra, trả lỗi, nhập khoản cộng trừ"]
    K4["Tính, đối chiếu, gửi phiếu nháp"]
    K5["Gửi duyệt"]
    K6["Xuất Excel, file ngân hàng, bảng kê"]
  end
  subgraph HT["Hệ thống"]
    S1["Chuyển dòng chốt kỳ và dòng công ca"]
    S2["Tính theo mẫu, sinh phiên bản"]
    S3["Phiếu chính thức, bảng kê, nhật ký"]
  end
  subgraph DUYET["HR Manager duyệt · Kế toán trưởng duyệt chi"]
    D1{"Duyệt hay trả về?"}
    D2["Duyệt chi ở Tài chính"]
  end
  subgraph NV["Nhân viên · Tổ trưởng · Bên nhận"]
    N1{"Xác nhận hay thắc mắc?"}
    N2["Nhận phiếu chính thức"]
    N3["Tài chính chi trả"]
  end
  H1 --> H2 --> K1 --> S1 --> K2 --> K3 --> S2 --> K4 --> N1
  K3 -.->|"dữ liệu lỗi"| H3 -.-> K3
  N1 -->|"thắc mắc đúng"| K3
  N1 -->|"xác nhận hoặc hết hạn"| K5 --> D1
  D1 -->|"trả về"| K3
  D1 -->|"duyệt"| S3 --> K6 --> D2 --> N3
  S3 --> N2
  N3 -.->|"sai lệch sau duyệt"| S1
```

Người đọc cần thấy:

- HR đứng trước kỳ lương: hồ sơ, hợp đồng, công. Kế toán lương đứng giữa: khoá kỳ công, lập, kiểm tra, tính, gửi phiếu, gửi duyệt, xuất. HR Manager chỉ xuất hiện ở điểm duyệt.
- Bốn vòng lặp: dữ liệu lỗi quay về HR; thắc mắc đúng quay về kế toán; trả về quay về kế toán; sai lệch sau duyệt không quay về bảng cũ mà vào kỳ sau (nét đứt về S1).
- Hệ thống làm ba việc tự động: chuyển nguồn, tính và sinh phiên bản, phát phiếu chính thức và bảng kê.
- Tài chính nằm ngoài module: nhận file và báo trạng thái chi.

#### Sơ đồ 3 — Vòng đời kỳ lương

Mục đích: quy định trạng thái thật của bảng lương, ai chuyển, khi nào khoá, khi nào cần phiên bản mới, khi nào phải đi kỳ điều chỉnh.

Đánh giá danh sách 14 trạng thái được gợi ý `[Đề xuất]`: chỉ sáu trạng thái là trạng thái thật của bảng lương, cộng một trạng thái kết thúc sớm. Các trạng thái còn lại là cờ, bước hoặc trạng thái của nguồn và của Tài chính.

| Trạng thái gợi ý | Bản chất | Thể hiện trong mô hình |
|---|---|---|
| Nháp | Trạng thái thật | **Nháp** |
| Đang thu thập dữ liệu; Sẵn sàng tính | Trạng thái của nguồn (kỳ công mở hay khoá; ca còn chờ nghiệm thu) | Cờ "nguồn sẵn sàng" trên Nháp; điều kiện để tính |
| Đang kiểm tra dữ liệu | Bước làm việc | Bảng kiểm tra chạy được từ Nháp |
| Đã tính | Trạng thái thật | **Đã tính**, kèm số phiên bản |
| Đang đối chiếu | Bước | Cờ "đã gửi phiếu, còn N thắc mắc mở" trên Đã tính |
| Chờ phê duyệt | Trạng thái thật | **Chờ duyệt** |
| Bị từ chối, yêu cầu chỉnh sửa | Kết quả của hành động Trả về | Về Đã tính kèm lý do lưu trong nhật ký |
| Đã phê duyệt; Đã khoá | Cùng một điều: bất biến, không mở lại `[Đã có căn cứ: quyết định PO 15]` | **Đã duyệt** |
| Đang thanh toán; Đã thanh toán | Trạng thái của Tài chính | **Đã chi trả** khi Tài chính báo đợt cuối; tiến độ chi hiện chỉ đọc |
| Cần điều chỉnh | Không phải trạng thái của bảng cũ | Cờ "có dòng điều chỉnh ở kỳ sau" trên bảng Đã duyệt |
| Đã đóng | Điều kiện báo cáo: đã chi đủ, không còn thắc mắc hay điều chỉnh treo | Không thêm trạng thái |
| — | Tạo nhầm mẫu hoặc phạm vi | **Đã huỷ**, chỉ từ Nháp `[Đề xuất]` |

```mermaid
stateDiagram-v2
    [*] --> Nhap : Kế toán lập từ kỳ công đã khoá và mẫu hiệu lực
    Nhap --> DaTinh : Tính, sinh phiên bản v1
    DaTinh --> DaTinh : Tính lại (v+1) khi có khoản thủ công, bổ sung kỳ trước hoặc bị trả về
    DaTinh --> ChoDuyet : Gửi duyệt khi hết thắc mắc mở hoặc hết hạn phản hồi
    ChoDuyet --> DaTinh : HR Manager trả về kèm lý do
    ChoDuyet --> DaDuyet : HR Manager duyệt
    DaDuyet --> DaChiTra : Tài chính báo đã chi đợt cuối
    Nhap --> DaHuy : Huỷ nháp kèm lý do
    DaChiTra --> [*]
    DaHuy --> [*]
    state "Nháp" as Nhap
    state "Đã tính" as DaTinh
    state "Chờ duyệt" as ChoDuyet
    state "Đã duyệt (bất biến)" as DaDuyet
    state "Đã chi trả" as DaChiTra
    state "Đã huỷ" as DaHuy
    note right of Nhap
      Cờ nguồn sẵn sàng.
      Nhận khoản cộng trừ thủ công.
      Tính lại toàn bộ từ nguồn.
    end note
    note right of DaTinh
      Cờ đã gửi phiếu, số thắc mắc mở, hạn phản hồi.
      Phiếu nháp gắn số phiên bản.
    end note
    note right of DaDuyet
      Không mở lại. Tương đương Đã khoá của MISA.
      Sai lệch đi thành dòng điều chỉnh kỳ sau, có ngày gốc.
      Cờ có điều chỉnh phát sinh; tiến độ chi từ Tài chính.
    end note
```

Bảng chuyển trạng thái:

| Từ → Đến | Actor | Điều kiện | Quay lại được không | Dữ liệu bị khoá | Phiên bản kết quả mới | Kỳ điều chỉnh |
|---|---|---|---|---|---|---|
| Tạo → Nháp | Kế toán lương | Kỳ công đã khoá; mẫu hiệu lực tại kỳ; chưa có bảng cùng kỳ và mẫu | — | Chưa | Chưa | Không |
| Nháp → Đã tính | Kế toán lương | Không còn lỗi chặn | Có, bằng cách tính lại | Ảnh chụp nguồn và chính sách tại thời điểm tính | Có, v1 | Không |
| Đã tính → Đã tính | Kế toán lương | Có khoản thủ công mới, bổ sung kỳ trước, hoặc bị trả về | Có | Phiên bản cũ giữ nguyên chỉ đọc | Có, v+1; phiếu nháp cũ đánh dấu lỗi thời | Không |
| Đã tính → Chờ duyệt | Kế toán lương | Đã gửi phiếu; không còn thắc mắc mở; hết hạn phản hồi hoặc mọi dòng đã xác nhận | Có, khi bị trả về | Khoản thủ công, mẫu áp cho kỳ | Không | Không |
| Chờ duyệt → Đã tính | HR Manager | Lý do bắt buộc | — | Mở lại khoản thủ công | Khi tính lại | Không |
| Chờ duyệt → Đã duyệt | HR Manager | Phiên bản gửi duyệt là phiên bản mới nhất | **Không** | Toàn bộ bảng; kỳ công tương ứng không được mở lại `[Đề xuất]` | Không | Từ đây mọi sai lệch đi kỳ kế tiếp |
| Đã duyệt → Đã chi trả | Tài chính báo, hệ thống nhận | Đợt chi cuối hoàn tất | Không | — | Không | Phần chi thiếu là việc của Tài chính `[Đề xuất]` |
| Nháp → Đã huỷ | Kế toán lương | Chưa gửi phiếu | Không | — | — | Không |

Điểm PO cần quyết `[Cần làm rõ]`: ATT hiện cho kế toán mở lại kỳ công đã khoá, sửa rồi khoá lại và chuyển lại số liệu sang lương `[Đã có căn cứ: BRD.ERP.ATT BR-ATT-07, ATT.001 §1.4.5 bước 5–6]`. Nếu không chặn, bảng lương Đã duyệt sẽ lệch nguồn. Đề xuất: khi bảng lương ở Chờ duyệt trở đi, kỳ công không mở lại được; sai lệch chỉ đi qua phần bổ sung từ kỳ trước. Khi bảng ở Nháp hoặc Đã tính, kỳ công mở lại được; bảng nhận cờ "nguồn đã đổi, cần tính lại".

#### Sơ đồ 7 — Nhịp vận hành lương hằng tháng

Mục đích: đặt các bước lên trục thời gian tương đối để thấy ai phải xong gì trước khi người kế tiếp bắt đầu. Các mốc ngày trong persona là thói quen vận hành hiện tại `[Đã có căn cứ: HR Manager L43, Accountant L42, L45]`, không phải quy định; ngày trả lương và hạn kê khai là chính sách có hiệu lực.

```mermaid
timeline
    title Nhịp một kỳ lương tháng (mốc tương đối)
    section Trước chốt công
        Trong tháng : Nhân viên chấm công, gửi đơn; Department Manager duyệt đơn; tổ trưởng nghiệm thu ca : HR Officer cập nhật hồ sơ, người phụ thuộc, hợp đồng có hiệu lực
    section Chốt công
        Đầu tháng sau (1–3) : Tổ trưởng và Department Manager xác nhận công tổ; HR Manager chốt chấm công và phép : Kế toán khoá kỳ công; hệ thống chuyển dòng chốt kỳ và dòng công ca
    section Chạy lương
        Sau khoá kỳ (3–5) : Kế toán mở kỳ lương, kiểm tra, trả lỗi về HR, nhập khoản cộng trừ, tính thử : Gửi phiếu nháp kèm hạn phản hồi
    section Đối chiếu và duyệt
        Trong hạn phản hồi : Nhân viên xác nhận hoặc thắc mắc; kế toán xử lý, tính lại : Hết thắc mắc, gửi duyệt; HR Manager duyệt hoặc trả về (5–7)
    section Thanh toán và phát hành
        Sau duyệt : Kế toán xuất Excel, file ngân hàng, bảng kê; Kế toán trưởng duyệt chi; Tài chính chi trả : Phiếu lương chính thức đến nhân viên
    section Kê khai và khiếu nại
        Sau chi trả (5–10) : Kế toán kê khai BHXH, thuế từ bảng kê : Khiếu nại muộn đi thành dòng điều chỉnh kỳ sau
```

Ở mỗi mốc:

| Mốc | Actor chịu trách nhiệm | Đầu vào phải sẵn sàng | Kết quả bàn giao | Rủi ro gây trễ |
|---|---|---|---|---|
| Trước chốt công | Nhân viên, Department Manager, tổ trưởng, HR Officer | Lịch làm việc, đơn từ đã duyệt, ca đã nghiệm thu, hồ sơ và hợp đồng hiệu lực | Dữ liệu ngày sạch | Đơn OT chưa duyệt hàng loạt `[Đã có căn cứ: Dept Manager L72]`; ca chưa nghiệm thu |
| Chốt công | HR Manager, Kế toán | Công tổ đã xác nhận, cờ cần rà đã xử lý | Kỳ công đã khoá, dòng chốt kỳ | Gộp Excel nhiều nông trại `[Đã có căn cứ: HR Manager L76]` |
| Chạy lương | Kế toán lương | Dòng chốt kỳ, dòng công ca, hợp đồng, chính sách hiệu lực | Bảng Đã tính, phiếu nháp | Thiếu lương hiệu lực, thiếu lương đóng BH; HR sửa chậm |
| Đối chiếu và duyệt | Nhân viên, Kế toán, HR Manager | Phiếu nháp, hạn phản hồi | Bảng Đã duyệt | Thắc mắc nhiều; HR Manager vắng |
| Thanh toán và phát hành | Kế toán lương, Kế toán trưởng, Tài chính | Bảng Đã duyệt, tài khoản ngân hàng | File chi, phiếu chính thức | Tài khoản sai; Tài chính chưa có tài liệu `[Cần làm rõ]` |
| Kê khai và khiếu nại | Kế toán lương | Bảng kê BHXH, thuế | Hồ sơ kê khai ngoài hệ thống | Mức pháp lý đổi giữa kỳ; khiếu nại muộn |

### C3. Sau kỳ lương

Sau khi bảng lương Đã duyệt, mọi việc xoay quanh một nguyên tắc: bảng cũ không đổi; thay đổi được ghi thành thứ mới có liên kết về bảng cũ `[Đã có căn cứ: quyết định PO 5, 15]`.

| Việc sau kỳ | Người dùng cần gì | Hệ thống hỗ trợ gì | Nhãn |
|---|---|---|---|
| Tra cứu lại kỳ lương | Kế toán và HR mở lại bảng, phiên bản, khoản thủ công, ai duyệt lúc nào; nhân viên mở phiếu các kỳ trước | Bảng và phiếu chỉ đọc, kèm nhật ký | `[Đã có căn cứ: Staff L71 pain point]` |
| Khiếu nại lương sau khi nhận phiếu chính thức | Nhân viên thắc mắc; kế toán trả lời hoặc lập điều chỉnh | Thắc mắc sau duyệt vẫn được nhận, gắn dòng gốc, kết quả là "không đổi" hoặc "dòng điều chỉnh kỳ sau" | `[Đề xuất]` |
| Điều chỉnh trước khi Tài chính chi | Trả đúng ngay trong đợt chi này | Không sửa bảng cũ; lập bảng lương bổ sung cùng kỳ, đi đủ vòng đời, xuất đề nghị chi riêng | `[Đề xuất, cần PO quyết]` |
| Điều chỉnh sau khi đã chi | Bù hoặc thu lại | Dòng điều chỉnh dương hoặc âm ở kỳ kế tiếp, mang ngày gốc; hoặc bảng bổ sung nếu cần trả ngay | `[Đã có căn cứ: quyết định PO 5]` cho dòng kỳ sau; bảng bổ sung là `[Đề xuất]` |
| Truy lĩnh | Nhận phần thiếu của kỳ trước | Dòng điều chỉnh dương, hiện thành mục riêng trên phiếu kỳ sau, có tháng gốc và cờ thuế | `[Suy luận nghiệp vụ]` |
| Truy thu | Thu phần đã trả thừa | Dòng điều chỉnh âm; giới hạn mỗi kỳ theo chính sách có hiệu lực về khấu trừ lương; trải nhiều kỳ nếu vượt; nhân viên xác nhận trên phiếu trước khi trừ | `[Suy luận nghiệp vụ theo Bộ luật Lao động về khấu trừ; mức là chính sách hiệu lực]` |
| Thanh toán bổ sung | Trả ngay cho người bị thiếu | Bảng lương bổ sung cùng kỳ | `[Đề xuất]` |
| Bù trừ vào kỳ sau | Mặc định cho mọi sai lệch không gấp | Dòng điều chỉnh kỳ kế tiếp; phiếu kỳ sau có mục "Điều chỉnh kỳ trước" | `[Đã có căn cứ: quyết định PO 5]` |
| Bảng kê thuế và BHXH | Kê khai ngoài hệ thống, kê bổ sung khi có điều chỉnh mang tháng gốc | Bảng kê tháng sinh khi Đã duyệt; dòng điều chỉnh có tháng gốc để kê lại | `[Đã có căn cứ: quyết định PO 1, 18]` |
| Đối chiếu kế toán | Khớp ba chiều với phần mềm kế toán và ngân hàng | Excel theo mẫu đối chiếu MISA; Tài chính hạch toán | `[Đã có căn cứ: Accountant L55]` `[Cần làm rõ: FM]` |
| Báo cáo chi phí nhân sự | BOD và HR Manager xem quỹ lương theo đơn vị, dự án | Tổng theo cột và theo đơn vị trên bảng Đã duyệt; báo cáo nâng cao ở phase sau | `[Suy luận nghiệp vụ]` |
| Kiểm toán và lịch sử thay đổi | Ai làm gì, lúc nào, phiên bản nào | Nhật ký: chuyển trạng thái, phiên bản, khoản thủ công, thắc mắc, xuất file, điều chỉnh | `[Suy luận nghiệp vụ]` |
| Nghỉ việc và lương cuối | Trả lương đến ngày làm việc cuối, quy đổi phép còn, các khoản chưa thanh toán | PF.006 chặn chấm công sau ngày cuối `[Đã có căn cứ]`; quyết toán chưa ai nhận `[Cần làm rõ]` — đề xuất: người nghỉ trong kỳ vẫn nằm trong bảng của kỳ với công đến ngày cuối, phép quy đổi là khoản thủ công; "bảng lương nghỉ việc" riêng trả ngay là lựa chọn của PO | `[Đề xuất]` |

Phân biệt cách xử lý:

| Trường hợp | Sửa trực tiếp | Tính lại khi Nháp hoặc Đã tính | Dòng điều chỉnh kỳ sau | Bảng lương bổ sung cùng kỳ | Duyệt lại | Phát hành lại phiếu | Điều chỉnh dữ liệu đã chuyển Tài chính |
|---|---|---|---|---|---|---|---|
| Sai nguồn khi bảng chưa gửi duyệt | Không (ô công thức) | Có | — | — | — | Phiếu nháp gửi lại | — |
| Thắc mắc đúng khi bảng Đã tính | Không | Có, v+1 | — | — | — | Phiếu nháp gửi lại | — |
| Bị trả về | Không | Có | — | — | Có, sau khi tính lại | Phiếu nháp gửi lại | — |
| Sai lệch sau duyệt, không gấp | Không | Không | Có | — | Bảng kỳ sau duyệt bình thường | Phiếu kỳ sau có mục điều chỉnh | Không |
| Sai lệch sau duyệt, cần trả ngay | Không | Không | — | Có `[Đề xuất]` | Có, cho bảng bổ sung | Phiếu bổ sung | Đề nghị chi thêm, không rút đề nghị cũ `[Cần làm rõ với Tài chính]` |
| Đã chi thừa | Không | Không | Dòng âm | — | Bảng kỳ sau | Phiếu kỳ sau hiện dòng âm | Không |
| Ảnh hưởng thuế hoặc BHXH của tháng cũ | Không | Không | Dòng mang tháng gốc | Có thể | Có | Có | Bảng kê bổ sung |

#### Sơ đồ 6 — Xử lý sai lệch sau khi kỳ lương đã được phê duyệt

Mục đích: cho kế toán và HR Manager biết đường đi hợp lệ duy nhất khi phát hiện sai, và điểm nào cần Tài chính.

```mermaid
flowchart TD
  A["Phát hiện sai lệch sau Đã duyệt"] --> B{"Tài chính đã nhận đề nghị chi chưa?"}
  B -->|"Chưa xuất"| C1["Không mở lại bảng"]
  B -->|"Đã xuất, chưa chi"| C2["Không mở lại bảng"]
  B -->|"Đã chi"| C3["Không mở lại bảng"]
  C1 --> D{"Hướng bù"}
  C2 --> D
  C3 --> D
  D -->|"Bù ở kỳ sau"| E1["Dòng điều chỉnh kỳ kế tiếp, mang ngày gốc"]
  D -->|"Cần trả ngay"| E2["Bảng lương bổ sung cùng kỳ (đề xuất)"]
  D -->|"Thu lại"| E3["Dòng điều chỉnh âm kỳ kế tiếp, có trần theo chính sách, nhân viên xác nhận"]
  E1 --> F{"Phạm vi"}
  E2 --> F
  E3 --> F
  F -->|"Một người"| G1["Điều chỉnh từng dòng, lý do và người nhập"]
  F -->|"Nhiều người cùng nguyên nhân"| G2["Điều chỉnh hàng loạt theo nguyên nhân: nguồn, cấu hình, mẫu"]
  G1 --> H{"Ảnh hưởng thuế, BHXH, hạch toán?"}
  G2 --> H
  H -->|"Có"| I1["Dòng mang tháng gốc và cờ thuế để kê bổ sung"]
  H -->|"Không"| I2["Chỉ ảnh hưởng thực nhận"]
  I1 --> J["Đi vòng đời riêng: tính, phiếu, HR Manager duyệt, xuất cho Tài chính"]
  I2 --> J
  J --> K["Nhật ký: ngày gốc, nguồn phát hiện, chênh lệch, bảng gốc, đề nghị chi liên quan"]
```

Với từng nhánh:

| Nhánh | Mở lại kỳ | Duyệt lại | Phiên bản mới của bảng gốc | Kỳ điều chỉnh | Phát hành lại phiếu | Thông báo ai | Nhật ký lưu gì |
|---|---|---|---|---|---|---|---|
| Chưa xuất cho Tài chính, bù kỳ sau | Không | Không | Không | Dòng kỳ kế tiếp | Không; phiếu kỳ sau có mục điều chỉnh | Kế toán, nhân viên liên quan | Ngày gốc, nguồn phát hiện, chênh lệch, phiên bản bảng gốc |
| Chưa xuất, cần trả ngay | Không | Có, cho bảng bổ sung | Không | Bảng bổ sung cùng kỳ `[Đề xuất]` | Phiếu bổ sung | HR Manager, Tài chính | Liên kết bảng gốc và bổ sung |
| Đã xuất, Tài chính chưa chi | Không | Có, bảng bổ sung | Không | Bảng bổ sung hoặc kỳ sau | Phiếu bổ sung | Tài chính nhận hai đề nghị chi cùng kỳ `[Cần làm rõ]` | Mã đề nghị chi |
| Đã chi thiếu | Không | Có, bảng bổ sung | Không | Bảng bổ sung hoặc kỳ sau | Phiếu bổ sung | Nhân viên, Tài chính | Chứng từ chi gốc |
| Đã chi thừa | Không | Bảng kỳ sau | Không | Dòng âm, trải kỳ nếu vượt trần | Phiếu kỳ sau | Nhân viên xác nhận trước khi trừ | Lịch trải kỳ, số còn thu |
| Nhiều người cùng nguyên nhân cấu hình | Không | Có | Không | Nhiều dòng sinh hàng loạt | Theo nhánh | HR Manager, để sửa cấu hình có hiệu lực từ kỳ sau | Nguyên nhân gốc là phiên bản cấu hình nào |
| Ảnh hưởng thuế, BHXH | Không | Có | Không | Dòng mang tháng gốc | Theo nhánh | Kế toán để kê bổ sung | Tháng gốc, cờ thuế, mã điều chỉnh |

Người đọc cần thấy:

- Ba nhánh đầu đều dẫn tới cùng một kết luận: không mở lại bảng đã duyệt. Khác nhau chỉ ở việc Tài chính đã biết đến số cũ hay chưa.
- "Bảng lương bổ sung cùng kỳ" là cách trả ngay mà không phá bất biến; tổng của kỳ bằng bảng gốc cộng các bảng bổ sung `[Đề xuất]`.
- Truy thu có hai ràng buộc: trần khấu trừ mỗi kỳ theo chính sách và nhân viên xác nhận trước khi trừ.
- Mọi điều chỉnh mang tháng gốc để kế toán kê khai bổ sung đúng tháng.

---
## D. Bản đồ thành phần nghiệp vụ

Các thành phần dưới đây được gom theo hành trình của người dùng, đặt tên gần ngôn ngữ người dùng, và không mặc định cách chia của kế hoạch 10 lát là tối ưu. Đề xuất gom, tách và đổi tên ghi ở cuối mục.

#### Sơ đồ 5 — Bản đồ thành phần và phụ thuộc

Mục đích: thấy thành phần nào là nền, thành phần nào người dùng chạm mỗi kỳ, và nhóm nào phụ thuộc nhóm nào.

```mermaid
flowchart TB
  subgraph NEN["1. Thiết lập nền tảng"]
    N1["Chính sách lương: khoản lương, mẫu bảng lương"]
    N2["Chính sách bảo hiểm và thuế có hiệu lực"]
    N3["Hồ sơ lương của nhân viên: lương, phụ cấp, người phụ thuộc, tài khoản"]
    N4["Phân quyền dữ liệu lương"]
  end
  subgraph VAO["2. Dữ liệu đầu vào"]
    V1["Dòng chốt kỳ công (từ Chấm công)"]
    V2["Dòng công ca (từ Dự án)"]
    V3["Khoản cộng trừ theo kỳ, tạm ứng"]
    V4["Bổ sung kỳ trước (từ Chấm công)"]
  end
  subgraph XL["3. Xử lý kỳ lương"]
    X1["Kỳ lương và danh sách nhân viên"]
    X2["Tính lương và phiên bản kết quả"]
    X3["Giải thích từng ô"]
  end
  subgraph KT["4. Kiểm tra và đối chiếu"]
    K1["Kiểm tra thiếu và bất thường"]
    K2["So sánh với nguồn và kỳ trước"]
  end
  subgraph DUYET["5. Kiểm soát và phê duyệt"]
    D1["Phiếu lương nháp, xác nhận, thắc mắc"]
    D2["Vòng đời và duyệt"]
    D3["Nhật ký và lịch sử phiên bản"]
  end
  subgraph RA["6. Đầu ra"]
    R1["Bảng lương, Excel, file ngân hàng"]
    R2["Phiếu lương chính thức"]
    R3["Bảng kê bảo hiểm và thuế"]
  end
  subgraph SAU["7. Sau kỳ lương"]
    S1["Điều chỉnh, truy lĩnh, truy thu, bảng bổ sung"]
    S2["Khiếu nại lương"]
    S3["Báo cáo chi phí (phase sau)"]
  end
  NEN --> XL
  VAO --> XL
  XL --> KT --> DUYET --> RA --> SAU
  SAU -.->|"dòng điều chỉnh kỳ sau"| VAO
```

Nhận xét sau sơ đồ:

- **Người dùng chạm trực tiếp mỗi kỳ:** kỳ lương và danh sách, kiểm tra, khoản cộng trừ, giải thích ô, phiếu lương và thắc mắc, duyệt, xuất. Đây là các màn Designer cần vẽ trước.
- **Thành phần nền:** chính sách lương, chính sách bảo hiểm và thuế, hồ sơ lương, phân quyền. Cấu hình một lần hoặc theo thời gian; ít người dùng.
- **Cùng một hành trình:** "Kiểm tra thiếu" và "So sánh với nguồn" là hai góc nhìn của cùng bước rà; "Phiếu lương nháp" và "Vòng đời" gắn với nhau vì gửi duyệt phụ thuộc thắc mắc.
- **Đang chia quá nhỏ trong kế hoạch lát:** thành phần lương, mẫu bảng lương và phụ cấp là ba lát và tài liệu khác nhau nhưng người dùng thấy chúng là một việc "khai chính sách lương".
- **Để phase sau:** báo cáo chi phí, điều chỉnh hàng loạt theo nguyên nhân cấu hình, gắn duyệt vào nền tảng tự động hoá.

### D1. Chính sách lương: khoản lương và mẫu bảng lương

- **Là gì:** danh mục khoản lương (biến) và mẫu bảng lương ghép khoản thành cột cho từng nhóm nhân sự, có hiệu lực theo kỳ `[Đã có căn cứ: quyết định PO 10]`.
- **Giúp hoàn thành việc gì:** kế toán khai một lần cách tính của công ty; mỗi kỳ chỉ bấm tính.
- **Pain point:** công thức nằm trong Excel và trong đầu kế toán `[Đã có căn cứ: Accountant L61, HR Manager L77]`.
- **Actor chính:** Kế toán lương; HR Manager và BOD duyệt thay đổi lớn.
- **Dùng ở bước:** C1; mỗi kỳ ở bước 1 và 7.
- **Cấu hình:** mỗi khoản có nguồn, tính chất, cờ thuế ba trạng thái, định mức miễn, công thức, cách hiện trên phiếu; mẫu có phạm vi theo chế độ tính công và đơn vị, cột, công thức ghi đè.
- **Đầu vào:** danh mục hệ thống có sẵn; chính sách công ty.
- **Kiểm soát:** mã khoản không dấu, không trùng; công thức chỉ tham chiếu khoản có nguồn; đổi công thức có hiệu lực từ kỳ, không hồi tố `[Suy luận nghiệp vụ]`.
- **Đầu ra:** mẫu áp cho kỳ.
- **Phụ thuộc:** phụ cấp (ST.001), chính sách OT (OT.001–005), chính sách bảo hiểm và thuế.
- **Ngoại lệ:** một người rơi vào hai mẫu `[Cần làm rõ]`.
- **Nếu chưa có:** kế toán giữ công thức trong Excel, mỗi tháng gõ lại.
- **Căn cứ, giả định, câu hỏi:** mô hình hai tầng theo MISA `[Đã có căn cứ: tổng hợp MISA §3.1]`; payroll group là mẫu, không có nhóm riêng `[Đề xuất]`.

### D2. Chính sách bảo hiểm và thuế có hiệu lực

- **Là gì:** tham số bảo hiểm (tỷ lệ hai phía, mức tham chiếu, trần, lương tối thiểu vùng, điều kiện tham gia, công đoàn) và thuế (biểu thuế, giảm trừ, ngưỡng khấu trừ, định mức miễn), mỗi giá trị có ngày hiệu lực `[Đã có căn cứ: quyết định PO 20]`.
- **Giúp hoàn thành việc gì:** khi Nhà nước đổi mức, kế toán thêm một dòng hiệu lực mới, không sửa công thức.
- **Pain point:** mức đổi giữa năm, sửa Excel dễ sót người `[Đã có căn cứ: Accountant L73, HR Manager L77]`.
- **Actor:** Kế toán lương; System Admin áp giá trị mặc định toàn hệ thống `[Cần làm rõ: ai là chủ]`.
- **Dùng ở bước:** C1; bước 7 chọn tham số hiệu lực tại kỳ.
- **Cấu hình:** bảng tham số theo ngày hiệu lực; giá trị mặc định khi khởi tạo theo tài liệu tham số pháp lý.
- **Đầu vào:** văn bản pháp luật (ngoài hệ thống).
- **Kiểm soát:** không xoá tham số đã dùng cho kỳ đã duyệt; hiệu lực không chồng nhau.
- **Đầu ra:** tham số áp cho kỳ, ghi vào ảnh chụp bảng lương.
- **Phụ thuộc:** không.
- **Ngoại lệ:** mức đổi giữa kỳ (tháng có hai mức) `[Cần làm rõ: lấy mức đầu kỳ, cuối kỳ hay chia ngày]`.
- **Nếu chưa có:** kế toán tính bảo hiểm và thuế ngoài hệ thống rồi nhập khoản thủ công.
- **Căn cứ:** `[Đã có căn cứ: tham số pháp lý 09/09/2026]`.

### D3. Hồ sơ lương của nhân viên

- **Là gì:** phần của hồ sơ và hợp đồng mà lương đọc: lương thoả thuận, lương cơ bản, lương đóng bảo hiểm, tỉ lệ hưởng lương, phụ cấp cá nhân, người phụ thuộc, phương pháp thuế, tham gia bảo hiểm, vùng, tài khoản ngân hàng, hình thức nhận lương; mỗi giá trị có ngày hiệu lực.
- **Giúp hoàn thành việc gì:** trả lời "lương và phụ cấp của người này tại ngày X là bao nhiêu".
- **Pain point:** đổi lương giữa kỳ không có mốc; kế toán hỏi HR bằng tay.
- **Actor:** HR Officer nhập, HR Manager duyệt; Kế toán lương chỉ đọc `[Đã có căn cứ: Accountant L24]`.
- **Dùng ở bước:** bước 3.
- **Cấu hình:** theo từng người.
- **Đầu vào:** hợp đồng và phụ lục, quyết định điều chuyển, giấy tờ người phụ thuộc.
- **Kiểm soát:** hiệu lực không chồng; đổi lương phải có mốc; phụ cấp theo chức vụ đổi theo Work History `[Đã có căn cứ: PT.005 RULE-PT.005-03]`.
- **Đầu ra:** giá trị hiệu lực tại kỳ.
- **Phụ thuộc:** PF, CT, PT, ST.
- **Ngoại lệ:** người chưa có hợp đồng số hoá; người có phụ lục lương dạng file `[Đã có căn cứ: CT.008 phụ lục là file]`.
- **Nếu chưa có:** kế toán giữ bảng lương cơ bản riêng trong Excel; sai lệch giữa HR và kế toán.
- **Căn cứ, câu hỏi:** hiện không có lịch sử lương theo hiệu lực `[Đã có căn cứ: CT.005 §5.1, DOC_REVIEW L357, PF.004 FR-PF.004-06]`; đặt lịch sử ở hợp đồng hay hồ sơ `[Cần làm rõ]`.

### D4. Phân quyền dữ liệu lương

- **Là gì:** ai xem, ai sửa cấu hình, ai lập, ai duyệt, ai chỉ xem tổng; nhân viên xem của mình không cần quyền `[Đã có căn cứ: RBAC.001 §1.2, RBAC.002]`.
- **Giúp:** lương không lộ; Department Manager biết mình thấy gì.
- **Pain point:** HR Officer không rõ quyền `[Đã có căn cứ: HR Officer L68]`.
- **Actor:** quản trị module; System Admin.
- **Bước:** C1.
- **Cấu hình:** vai trò theo danh mục quyền `hrm.profile.payroll.*` và quyền của module Lương `[Suy luận nghiệp vụ: cần thêm nhóm quyền payroll]`.
- **Ngoại lệ:** Department Manager có xem lương cấp dưới không `[Cần làm rõ]`; hai hệ slug quyền đang mâu thuẫn `[Đã có căn cứ: PF.004 và RBAC.002]`.
- **Nếu chưa có:** file Excel lương gửi qua Zalo.

### D5. Dòng chốt kỳ công

- **Là gì:** số liệu mỗi người một dòng do Chấm công chuyển khi kế toán khoá kỳ `[Đã có căn cứ: ATT.001 §1.4.5]`.
- **Giúp:** lương không tính lại công.
- **Pain point:** gộp Excel từ nhiều nông trại `[Đã có căn cứ: HR Manager L76]`.
- **Actor:** Kế toán khoá; HR Manager đối chiếu.
- **Bước:** 3, 6.
- **Cấu hình:** không; cần thêm cột thử việc và số phút đi muộn theo quyết định PO 16 `[Đã có căn cứ]`.
- **Kiểm soát:** chỉ đọc; sai lệch đi qua bổ sung kỳ trước.
- **Phụ thuộc:** ATT, WS, LV, HLD, OT.
- **Ngoại lệ:** kỳ công mở lại sau khi bảng lương ≥ Chờ duyệt `[Cần làm rõ]`.

### D6. Dòng công ca

- **Là gì:** giờ hoặc sản lượng đã nghiệm thu của từng ca kèm đơn giá đóng băng, không có tiền `[Đã có căn cứ: quyết định PO 3; LOGIC.TMB.001 RULE-TMB.L001-05]`.
- **Giúp:** lương nông trường dẫn ngược về ca.
- **Pain point:** tranh cãi lương khoán `[Đã có căn cứ: BRD.ERP.PM L33]`.
- **Actor:** Tổ trưởng nghiệm thu; lương đọc.
- **Bước:** 3.
- **Kiểm soát:** chỉ ca thuộc kỳ đã khoá; ca chưa nghiệm thu bị loại `[Đã có căn cứ: ATT.001 §1.4.5 bước 2]`.
- **Phụ thuộc:** TMB.004, LOGIC.TMB.001; thực thể chưa có Data Dictionary `[Đã có căn cứ: gap analysis §3 mục 11]`.
- **Ngoại lệ:** PM đang tính thành tiền `[Cần làm rõ: bỏ hay giữ tham khảo]`; khoán tập thể `[Cần làm rõ]`.
- **Nếu chưa có:** kế toán nhân tay từ bảng nghiệm thu giấy.

### D7. Khoản cộng trừ theo kỳ và tạm ứng

- **Là gì:** thưởng, phạt, truy thu, hoàn trả nhập theo kỳ có lý do và người nhập; cột tạm ứng trừ vào tổng `[Đã có căn cứ: quyết định PO 1, 2, A3]`.
- **Giúp:** có chỗ cho khoản phát sinh mà không sửa ô công thức.
- **Pain point:** thưởng phạt đi bằng Excel tay; không ai nhận `[Đã có căn cứ: khảo sát persona]`.
- **Actor:** Kế toán lương nhập `[Suy luận nghiệp vụ]`; Department Manager đề xuất.
- **Bước:** 10.
- **Cấu hình:** loại khoản với cờ thuế.
- **Kiểm soát:** chỉ khi bảng Nháp hoặc Đã tính; lý do bắt buộc; nhập khẩu theo mẫu; cảnh báo vượt trần khấu trừ.
- **Ngoại lệ:** khoản phát sinh sau duyệt → dòng điều chỉnh kỳ sau.
- **Nếu chưa có:** sửa tay bảng lương như MISA, mất vết.

### D8. Bổ sung kỳ trước

- **Là gì:** chênh lệch công phát sinh sau khi kỳ công đã khoá, do Chấm công ghi nhận với ngày gốc `[Đã có căn cứ: ATT.001 §1.4.6]`.
- **Giúp:** không mở lại kỳ.
- **Actor:** hệ thống; kế toán xem.
- **Bước:** 3, tự thành dòng điều chỉnh.
- **Kiểm soát:** mỗi phần bổ sung chỉ vào một bảng lương.
- **Phụ thuộc:** ATT.
- **Ngoại lệ:** bổ sung cho người đã nghỉ việc `[Cần làm rõ]`.

### D9. Kỳ lương và danh sách nhân viên

- **Là gì:** một bảng lương cho một kỳ công và một mẫu; danh sách người thuộc phạm vi.
- **Giúp:** kế toán biết ai được tính, ai thiếu.
- **Actor:** Kế toán lương.
- **Bước:** 1, 2.
- **Kiểm soát:** một người một bảng mỗi kỳ `[Đề xuất]`; cảnh báo người có hợp đồng nhưng không có công.
- **Ngoại lệ:** vào và nghỉ giữa kỳ; điều chuyển giữa kỳ.

### D10. Tính lương và phiên bản kết quả

- **Là gì:** tính mọi ô một lần từ nguồn và chính sách hiệu lực, lưu ảnh chụp; mỗi lần tính là một phiên bản `[Đã có căn cứ: quyết định PO A1, A3; tổng hợp MISA §3.1]`.
- **Giúp:** số ổn định để gửi phiếu và duyệt.
- **Pain point:** bảng MISA lệch nguồn mà không ai biết `[Đã có căn cứ: Misa-Payroll-Run §2.4]`.
- **Actor:** Kế toán lương bấm; hệ thống tính.
- **Bước:** 7, 11.
- **Kiểm soát:** ô công thức chỉ đọc; phiên bản cũ giữ; phiếu nháp gắn phiên bản.
- **Ngoại lệ:** ô lỗi, thực nhận âm → không sang Đã tính.
- **Nếu chưa có:** Excel.

### D11. Giải thích từng ô

- **Là gì:** bấm ô thấy công thức, giá trị từng vế, nguồn và phiên bản chính sách.
- **Giúp:** trả lời khiếu nại trong một phút thay vì 30 phút `[Đã có căn cứ: Accountant L70]`; công nhân chất vấn được số tiền theo ca.
- **Actor:** Kế toán, HR Manager, nhân viên (trên phiếu).
- **Bước:** 8, 12.
- **Kiểm soát:** mọi ô phải có nguồn; ô không nguồn là lỗi mẫu.
- **Phụ thuộc:** D10.
- **Nếu chưa có:** kế toán lật Excel tháng cũ.

### D12. Kiểm tra thiếu và bất thường

- **Là gì:** danh sách lỗi chặn và cảnh báo trước khi tính và trước khi gửi duyệt.
- **Giúp:** trả lỗi về đúng chủ trước khi số đi xa.
- **Pain point:** chấm công không khớp làm kỳ lương trễ `[Đã có căn cứ: Accountant L72]`.
- **Actor:** Kế toán lương.
- **Bước:** 4, 5.
- **Cấu hình:** ngưỡng cảnh báo chênh lệch là cấu hình `[Suy luận nghiệp vụ]`.
- **Kiểm soát:** lỗi chặn: thiếu hợp đồng hiệu lực, thiếu lương đóng BH, thực nhận âm; cảnh báo: công bằng 0, chênh lớn, ca bị loại.
- **Ngoại lệ:** người nghỉ trong kỳ có công bằng 0 hợp lệ.

### D13. So sánh với nguồn và kỳ trước

- **Là gì:** bảng chỉ đọc so bảng lương với nguồn hiện tại và với kỳ trước.
- **Giúp:** phát hiện nguồn đổi sau khi tính; thấy người mới, người nghỉ, người đổi lương.
- **Actor:** Kế toán lương, HR Manager trước khi duyệt.
- **Bước:** 9.
- **Kiểm soát:** chỉ đọc; không có nút "cập nhật tại chỗ" như MISA `[Đã có căn cứ: quyết định PO A3]`.

### D14. Phiếu lương nháp, xác nhận và thắc mắc

- **Là gì:** phiếu gửi ở Đã tính kèm hạn; nhân viên xác nhận hoặc thắc mắc theo dòng; thắc mắc thành mục xử lý; hết hạn coi là đồng ý; tổ trưởng xác nhận thay `[Đã có căn cứ: quyết định PO A4]`.
- **Giúp:** khiếu nại đến trước khi duyệt, không phải sau khi chi.
- **Pain point:** phiếu giấy, không bằng chứng `[Đã có căn cứ: Staff L71]`.
- **Actor:** Kế toán gửi; nhân viên, tổ trưởng phản hồi.
- **Bước:** 12.
- **Cấu hình:** hạn phản hồi mặc định; kênh (ứng dụng, email) `[Cần làm rõ: email chưa có SRS, NTF.001]`.
- **Kiểm soát:** gửi duyệt chặn khi còn thắc mắc mở.
- **Phụ thuộc:** màn hồ sơ cá nhân tầng 0 chưa có SRS `[Đã có căn cứ: RBAC.002 vùng ảnh hưởng]`; Thông báo.
- **Ngoại lệ:** người không tài khoản; thắc mắc sau hạn.
- **Nếu chưa có:** khiếu nại qua Zalo, 5–15 lượt mỗi tháng.

### D15. Vòng đời và duyệt

- **Là gì:** sáu trạng thái, HR Manager duyệt hoặc trả về, Đã duyệt bất biến `[Đã có căn cứ: quyết định PO 14, 15]`.
- **Giúp:** ai cũng biết bảng đang chờ ai; số đã ký không đổi.
- **Actor:** Kế toán gửi; HR Manager duyệt.
- **Bước:** 13–15.
- **Cấu hình:** người duyệt theo vai trò; MVP dùng trạng thái nội bộ, phase sau gắn nền tảng tự động hoá `[Đề xuất]`.
- **Kiểm soát:** phiên bản gửi duyệt là mới nhất; không mở lại.
- **Phụ thuộc:** APV hoặc WFA nếu gắn `[Cần làm rõ]`.
- **Ngoại lệ:** HR Manager vắng → người duyệt thay `[Cần làm rõ]`.

### D16. Nhật ký và lịch sử phiên bản

- **Là gì:** mọi chuyển trạng thái, phiên bản, khoản thủ công, thắc mắc, xuất file, điều chỉnh có người và thời điểm.
- **Giúp:** kiểm toán và thanh tra; giải trình.
- **Actor:** hệ thống ghi; kế toán, kiểm toán đọc.
- **Bước:** mọi bước.
- **Kiểm soát:** không xoá.
- **Nếu chưa có:** không chứng minh được ai đổi gì.

### D17. Bảng lương, Excel, file ngân hàng

- **Là gì:** xuất bảng lương tổng và chi tiết theo mẫu đối chiếu MISA, file theo mẫu ngân hàng, danh sách tiền mặt, từ bảng Đã duyệt `[Đã có căn cứ: quyết định PO 1, 18]`.
- **Giúp:** kế toán đối chiếu ba chiều; Tài chính chi không nhập lại.
- **Actor:** Kế toán lương.
- **Bước:** 16.
- **Cấu hình:** mẫu Excel; mẫu ngân hàng.
- **Kiểm soát:** chỉ xuất từ Đã duyệt; ghi lần xuất.
- **Phụ thuộc:** tài khoản ngân hàng trong hồ sơ `[Cần làm rõ]`; Tài chính.
- **Ngoại lệ:** người không tài khoản.

### D18. Phiếu lương chính thức

- **Là gì:** phiếu của phiên bản Đã duyệt, tra cứu được kỳ trước, có công thức tại dòng.
- **Giúp:** nhân viên có bằng chứng.
- **Actor:** hệ thống phát; nhân viên xem.
- **Bước:** 17.
- **Phụ thuộc:** màn hồ sơ cá nhân tầng 0 `[Cần làm rõ]`.
- **Ngoại lệ:** bản in cho người không tài khoản.

### D19. Bảng kê bảo hiểm và thuế

- **Là gì:** bảng kê tháng theo cột chuẩn đối chiếu (thu nhập chịu thuế, giảm trừ, thuế; lương đóng, phần hai bên) sinh khi Đã duyệt `[Đã có căn cứ: quyết định PO 1; Misa-Tax §4.4]`.
- **Giúp:** kê khai ngoài hệ thống không phải tính lại.
- **Actor:** Kế toán lương.
- **Bước:** 15, C3.
- **Kiểm soát:** dòng điều chỉnh mang tháng gốc để kê bổ sung.
- **Ngoại lệ:** phương pháp thuế theo người chưa có nguồn `[Cần làm rõ]`.

### D20. Điều chỉnh, truy lĩnh, truy thu, bảng bổ sung

- **Là gì:** dòng điều chỉnh kỳ kế tiếp có ngày gốc; bảng lương bổ sung cùng kỳ khi cần trả ngay `[Đã có căn cứ: quyết định PO 5]` `[Đề xuất: bảng bổ sung]`.
- **Giúp:** sửa sai không phá bảng đã duyệt.
- **Actor:** Kế toán lương lập; HR Manager duyệt.
- **Bước:** C3.
- **Kiểm soát:** liên kết bảng gốc; trần truy thu; nhân viên xác nhận.
- **Ngoại lệ:** người đã nghỉ việc.

### D21. Khiếu nại lương

- **Là gì:** thắc mắc sau khi có phiếu chính thức, gắn dòng gốc, kết quả là không đổi hoặc điều chỉnh kỳ sau `[Đề xuất]`.
- **Giúp:** khiếu nại có hồ sơ.
- **Actor:** nhân viên, tổ trưởng; Kế toán lương xử lý.
- **Phụ thuộc:** D14, D20.

### D22. Báo cáo chi phí nhân sự

- **Là gì:** quỹ lương theo đơn vị, dự án; xu hướng; cho BOD và HR Manager `[Đã có căn cứ: BOD L3, HR Manager L25]`.
- **Bước:** phase sau; MVP chỉ có tổng theo cột và đơn vị trên bảng.

### Thành phần đánh dấu thuộc module Tài chính

- **Thanh toán và chuyển ngân hàng** (nhiều đợt, trạng thái đã chi, kết nối ngân hàng) và **Hạch toán và phân bổ chi phí** theo phòng ban, dự án: module Lương chỉ xuất bảng và nhận trạng thái `[Đã có căn cứ: quyết định PO 18]` `[Cần làm rõ: FM chưa có tài liệu]`.

### Đề xuất gom, tách và đổi tên so với kế hoạch 10 lát `[Đề xuất]`

| Trong kế hoạch lát | Đề xuất | Lý do người dùng |
|---|---|---|
| S1 Thành phần lương và mẫu; ST.001 phụ cấp; SI.001 và PIT.001 phần tham số | Gom thành nhóm "Chính sách lương" gồm D1, D2 và phần chính sách của phụ cấp | Kế toán khai chính sách một lần, một chỗ |
| S2 Bảng lương văn phòng | Tách rõ D9, D10, D11, D12, D13 và chuyển khoản cộng trừ (D7) từ S4 về đây | Không có khoản thủ công thì bảng bất biến bị né bằng huỷ tạo lại |
| S3 Lương nghiệm thu nông trường | Đổi tên "Lương công nhật và khoán từ dòng công ca" | Nghiệm thu là của Dự án |
| S5 Duyệt và điều chỉnh | Tách D14 và D15 (duyệt) khỏi D20 (điều chỉnh) | Khác actor, khác thời điểm |
| S8 Phiếu lương và xuất | Tách D17 (xuất, cần cho MVP) khỏi D18 (phiếu chính thức, cần màn tầng 0) | Xuất cho Tài chính không thể chờ màn cá nhân |

---
## E. Dòng chảy dữ liệu nghiệp vụ

Dữ liệu nào do HR sở hữu, dữ liệu nào do Kế toán sở hữu, và lương dùng chúng để làm gì.

| Dữ liệu | Nguồn sở hữu | Ai xác nhận | Khi nào lấy | Lương dùng để làm gì | Đầu ra bị ảnh hưởng | Xử lý khi thiếu hoặc sai |
|---|---|---|---|---|---|---|
| Hồ sơ nhân viên: mã, đơn vị, chế độ tính công, trạng thái, ngày vào, ngày nghỉ | HR Officer, HR Manager `[Đã có căn cứ: PF.001, WS.002 RULE-WS.002-10]` | HR Manager | Lúc lập kỳ | Chọn mẫu, phạm vi, điều kiện tham gia bảo hiểm | Toàn bộ | Người thiếu chế độ tính công → cảnh báo chặn |
| Hợp đồng và mức lương: lương thoả thuận, lương cơ bản, lương đóng BH, tỉ lệ hưởng, ngày hiệu lực | HR Officer, HR Manager `[Đã có căn cứ: CT.005]` | HR Manager | Lúc tính, theo ngày hiệu lực trong kỳ | Lương ngày công, lương đóng bảo hiểm | Lương gộp, BHXH, thuế | Thiếu hợp đồng hiệu lực → chặn; đổi giữa kỳ → chia đoạn `[Cần làm rõ]` |
| Phòng ban, vị trí, nơi làm việc | HR Manager `[Đã có căn cứ: DP, PT.005]` | HR Manager | Lúc tính | Phụ cấp theo chức vụ, vùng lương tối thiểu, tổng theo đơn vị | Phụ cấp, BHTN, báo cáo | Điều chuyển giữa kỳ → mốc Work History `[Cần làm rõ hiệu lực phụ cấp]` |
| Chấm công: dòng chốt kỳ | Kế toán khoá; HR Manager đối chiếu `[Đã có căn cứ: ATT.001 §1.3, §1.4.5]` | Kế toán | Khi khoá kỳ | Công, giờ OT thô, nghiệm thu | Lương gộp | Kỳ chưa khoá → không lập; sai sau khoá → bổ sung kỳ trước |
| Ca làm việc, lịch làm việc | HR Manager gán `[Đã có căn cứ: WS.002 §1.3]` | HR Manager | Qua dòng chốt kỳ (công chuẩn) | Công chuẩn từng người | Lương ngày công | Đổi lịch nền sau khoá → bổ sung kỳ trước `[Đã có căn cứ: RULE-WS.002-13]` |
| Nghỉ phép, nghỉ lễ | Department Manager duyệt đơn; LV giữ loại phép và cờ hưởng lương `[Đã có căn cứ: WF.005, LV.001 RULE-LV.001-01, HLD.001]` | Department Manager, HR | Qua dòng chốt kỳ | Công phép hưởng lương theo loại, công lễ | Lương ngày công | Đơn duyệt muộn → bổ sung kỳ trước |
| Làm thêm giờ | Department Manager duyệt đơn; OT giữ chính sách hệ số `[Đã có căn cứ: RULE-OT-01, OT.001–005]` | Department Manager | Giờ thô qua dòng chốt kỳ; hệ số theo chính sách hiệu lực | Tiền làm thêm giờ | Lương gộp, thuế (phần miễn) | Không có đơn duyệt → không tính `[Đã có căn cứ: RULE-OT-01]` |
| Phụ cấp: danh mục và gán | Kế toán lương (chính sách), HR Officer (gán người) `[Đã có căn cứ: ST.001; HR Officer L24]` | HR Manager | Lúc tính | Phụ cấp theo ngày, tháng; cờ thuế; cờ đóng BH | Lương gộp, BHXH, thuế | Thiếu cơ sở quy đổi → dùng mặc định công đi làm `[Đã có căn cứ: quyết định PO 17]` |
| Thưởng, phạt, khoản trừ | Kế toán lương nhập `[Suy luận nghiệp vụ]` | Kế toán lương; HR Manager khi duyệt bảng | Trước gửi duyệt | Khoản cộng trừ thủ công | Lương gộp, thuế | Phát sinh sau duyệt → dòng điều chỉnh kỳ sau |
| Người phụ thuộc | HR Officer `[Đã có căn cứ: HR Officer L43]` | HR Manager | Theo tháng hiệu lực | Giảm trừ | Thuế | Thiếu cấu trúc trong PF.001 `[Cần làm rõ]` |
| Thông tin thuế: mã số thuế, phương pháp, cam kết | HR Officer nhập; nguồn chưa có `[Cần làm rõ: chờ PF, CT]` | HR Manager | Lúc tính | Chọn cách khấu trừ | Thuế, bảng kê | Thiếu → mặc định theo loại đối tượng, cảnh báo |
| Thông tin BHXH: số sổ, tham gia, ngày bắt đầu, vùng | HR Officer `[Cần làm rõ: PF.001 dạng chuỗi]` | HR Manager | Lúc tính | Điều kiện đóng, trần theo vùng | BHXH, bảng kê | Thiếu → cảnh báo chặn cho người thuộc diện |
| Sản lượng, lương khoán: dòng công ca | Tổ trưởng nghiệm thu; Quản lý dự án giữ đơn giá `[Đã có căn cứ: TMB.004, JOB.001]` | Tổ trưởng | Khi khoá kỳ công, chỉ ca đã nghiệm thu | Tiền theo ca | Lương nông trường | Ca nghiệm thu muộn → bổ sung kỳ trước |
| Thay đổi nhân sự trong kỳ: vào, nghỉ, chuyển, đổi lương | HR Manager `[Đã có căn cứ: PF.006, PT.005]` | HR Manager | Lúc tính | Chia đoạn, công đến ngày cuối, phụ cấp theo mốc | Lương gộp, BHXH | Không có ngày hiệu lực lương → sai `[Cần làm rõ]` |
| Tài khoản ngân hàng, hình thức nhận lương | HR Officer `[Cần làm rõ: không persona nào nhận]` | HR Manager | Lúc xuất | File ngân hàng, danh sách tiền mặt | Chi trả | Thiếu → dòng rơi vào tiền mặt hoặc chặn xuất |
| Phân bổ chi phí | Tài chính `[Cần làm rõ]` | — | Sau duyệt | Không dùng trong tính | Báo cáo | — |

Phụ thuộc giữa module Lương và các module khác:

| Module | Lương cần gì | Chiều | Trạng thái tài liệu |
|---|---|---|---|
| HRM Hồ sơ (PF) | Chế độ tính công, trạng thái, người phụ thuộc, thông tin thuế và BH có cấu trúc, tài khoản ngân hàng | PF → Lương | Cần sửa PF.001 `[Đã có căn cứ: gap analysis §4]` |
| HRM Hợp đồng (CT) | Lương và phụ cấp có ngày hiệu lực, lương đóng BH, tỉ lệ hưởng, cờ tham gia BH | CT → Lương | Cần sửa CT.005 |
| HRM Chấm công (ATT) | Dòng chốt kỳ, bổ sung kỳ trước; chặn mở lại kỳ theo trạng thái lương | ATT → Lương; Lương → ATT (chặn) | Cần thêm hai cột và quy tắc chặn `[Đề xuất]` |
| HRM Nghỉ phép (LV), Nghỉ lễ (HLD) | Cờ hưởng lương theo loại phép | Qua ATT | Đủ |
| HRM Lịch làm việc (WS) | Công chuẩn, chế độ tính công | Qua ATT | Đủ |
| HRM Làm thêm giờ (OT) | Hệ số theo chính sách hiệu lực | OT → Lương | Cần chốt ba câu hỏi mở `[Đã có căn cứ: quyết định PO 4]` |
| HRM Phụ cấp (ST) | Danh mục có cờ thuế, cờ BH, cơ sở quy đổi; chuyển vào module Lương | ST → Lương | Cần sửa và di chuyển `[Đã có căn cứ: quyết định PO 17]` |
| Dự án (PM) | Dòng công ca không có tiền | PM → Lương | Cần khai thực thể, bỏ thành tiền `[Cần làm rõ]` |
| Phê duyệt (APV, WFA) | Duyệt bảng lương | Lương → Phê duyệt | MVP dùng trạng thái nội bộ `[Đề xuất]`; WFA cần điểm gắn mới `[Đã có căn cứ: RULE-WFA.004-03]` |
| Tài chính (FM) | Nhận bảng lương đã duyệt, trả trạng thái chi | Lương → FM → Lương | Chưa có tài liệu `[Cần làm rõ]` |
| MES | Sản lượng nhà máy | MES → Lương | Chưa có tài liệu; hiện sản lượng đi qua PM `[Đã có căn cứ: RBAC.004 chỉ là bảng quyền]` |
| Thông báo (NTF) | Phát thông báo phiếu lương, thắc mắc, chờ duyệt, trả về | Lương → NTF | Lương khai bảng trigger trong SRS của mình `[Đã có căn cứ: NTF.001 phụ lục]` |
| Ngân hàng | File lệnh chi | Lương → file → FM | Mẫu theo ngân hàng `[Cần làm rõ]` |

#### Sơ đồ 4a — Từ nguồn đến lương gộp

Mục đích: trả lời "con số này trên phiếu lương được hình thành từ dữ liệu nào và chính sách nào" cho phần thu nhập.

```mermaid
flowchart LR
  subgraph NG["Nguồn"]
    HD["Hợp đồng: lương thoả thuận, tỉ lệ hưởng, hiệu lực"]
    CK["Dòng chốt kỳ: công chuẩn, công đi làm, phép, lễ, OT thô"]
    CA["Dòng công ca: giờ, sản lượng, đơn giá đóng băng"]
    PC["Phụ cấp gán cho người, cơ sở quy đổi"]
    KT["Khoản cộng trừ theo kỳ"]
    BS["Bổ sung kỳ trước"]
  end
  subgraph CS["Chính sách hiệu lực tại kỳ"]
    MAU["Mẫu bảng lương và công thức"]
    HSOT["Hệ số làm thêm giờ"]
  end
  subgraph TINH["Tính thu nhập"]
    T1["Thu thập và kiểm tra đủ"]
    T2["Lương ngày công = lương × tỉ lệ × công hưởng lương ÷ công chuẩn"]
    T3["Tiền ca = giờ × đơn giá + sản lượng × đơn giá"]
    T4["Tiền làm thêm = giờ thô × hệ số × đơn giá giờ"]
    T5["Phụ cấp = mức × cơ sở quy đổi"]
    T6["Lương gộp = tổng thu nhập + khoản cộng + điều chỉnh"]
  end
  HD --> T1
  CK --> T1
  CA --> T1
  PC --> T1
  KT --> T1
  BS --> T1
  MAU --> T2
  MAU --> T5
  HSOT --> T4
  T1 --> T2 --> T6
  T1 --> T3 --> T6
  T1 --> T4 --> T6
  T1 --> T5 --> T6
```

#### Sơ đồ 4b — Từ lương gộp đến đầu ra

```mermaid
flowchart LR
  G["Lương gộp"] --> K1["Lương đóng bảo hiểm và trần"]
  subgraph CS2["Chính sách hiệu lực tại kỳ"]
    BH["Tỷ lệ bảo hiểm, mức tham chiếu, trần, điều kiện"]
    TH["Biểu thuế, giảm trừ, ngưỡng, định mức miễn"]
  end
  HS["Hồ sơ: người phụ thuộc, phương pháp thuế, tham gia BH"]
  BH --> K1
  K1 --> K2["Khấu trừ bảo hiểm phần người lao động"]
  G --> K3["Thu nhập chịu thuế = gộp − khoản miễn"]
  TH --> K3
  K3 --> K4["Thu nhập tính thuế = chịu thuế − giảm trừ − bảo hiểm"]
  HS --> K4
  K4 --> K5["Thuế theo phương pháp của người"]
  K2 --> N["Thực nhận = gộp − bảo hiểm − thuế − khoản trừ − tạm ứng"]
  K5 --> N
  N --> D1["Bảng lương chi tiết, phiên bản"]
  N --> D2["Phiếu lương nháp rồi chính thức"]
  D1 --> D3["Excel đối chiếu, file ngân hàng"]
  D1 --> D4["Bảng kê bảo hiểm và thuế tháng"]
  D1 --> D5["Tổng chi phí theo đơn vị"]
  D1 --> D6["Nhật ký: nguồn, chính sách, phiên bản, người duyệt"]
```

Người đọc cần thấy:

- Mọi số tiền chỉ sinh ra ở hai chỗ: khối "Tính thu nhập" và khối khấu trừ. Nguồn bên trái chỉ có khối lượng và mức; chính sách bên trên chỉ có tỷ lệ và công thức `[Đã có căn cứ: RULE-ATT-09, quyết định PO 3, 4]`.
- Một ô "Lương ngày công" bấm ra được: hợp đồng hiệu lực nào, dòng chốt kỳ nào, mẫu và công thức phiên bản nào.
- Bảo hiểm và thuế không có công thức riêng trong mẫu; chúng lấy tham số hiệu lực tại kỳ và hồ sơ của người.
- Đầu ra đều sinh từ cùng một bảng đã duyệt; không có đầu ra nào tính lại.

---

## F. Ví dụ xuyên suốt

Mọi con số dưới đây là **số minh hoạ**, chọn cho dễ theo dõi; không phải mức quy định hay chính sách công ty. Các tham số bảo hiểm và thuế gọi bằng tên, không nêu tỷ lệ.

### F1. Nhân viên Hành chính

**Bối cảnh.** Anh An, nhân viên văn phòng, hợp đồng hiệu lực từ đầu năm: lương thoả thuận 20.000.000, tỉ lệ hưởng lương 100 %, lương đóng bảo hiểm 12.000.000 (trường riêng trên hợp đồng theo quyết định PO 11). Phụ cấp ăn ca 30.000 mỗi ngày (đơn vị ngày, cơ sở quy đổi mặc định là công đi làm, có định mức miễn thuế theo chính sách hiệu lực), phụ cấp điện thoại 500.000 mỗi tháng (cờ chịu thuế toàn phần cho ví dụ này). Một người phụ thuộc, hiệu lực từ đầu năm. Phương pháp thuế: luỹ tiến.

**Kỳ công tháng 8.** Kế toán khoá kỳ ngày 2/9. Dòng chốt kỳ của An: công chuẩn 22, công đi làm 20, phép hưởng lương 1, nghỉ không lương 1, giờ làm thêm ngày thường 6 giờ, ngày nghỉ 0, ngày lễ 0. Hệ số làm thêm ngày thường theo chính sách OT hiệu lực tại kỳ là H1 (gọi tên, không nêu số).

**Bước lập và tính (Kế toán lương, 3/9).** Kế toán mở kỳ lương tháng 8 theo mẫu Văn phòng. Hệ thống đọc hợp đồng hiệu lực, dòng chốt kỳ, phụ cấp, người phụ thuộc, tham số hiệu lực tháng 8. Kiểm tra: không lỗi chặn. Tính:

| Khoản | Công thức (theo mẫu) | Số minh hoạ | Nguồn bấm ra được |
|---|---|---|---|
| Lương ngày công | 20.000.000 × 100 % × (20 + 1) ÷ 22 | 19.090.909 | Hợp đồng hiệu lực; dòng chốt kỳ tháng 8; mẫu Văn phòng phiên bản kỳ 8 |
| Tiền làm thêm | 6 giờ × H1 × (20.000.000 ÷ 22 ÷ 8) | 6 × H1 × 113.636 | Dòng chốt kỳ; chính sách OT hiệu lực tháng 8; mẫu |
| Phụ cấp ăn ca | 30.000 × 20 công đi làm | 600.000 | Phụ cấp gán cho An; dòng chốt kỳ |
| Phụ cấp điện thoại | 500.000 cố định, chia theo công hưởng lương ÷ công chuẩn nếu vào hoặc nghỉ giữa tháng | 500.000 | Phụ cấp gán cho An |
| Lương gộp | tổng các dòng trên | 20.190.909 + tiền làm thêm | — |
| Bảo hiểm phần người lao động | 12.000.000 × tỷ lệ hiệu lực, không vượt trần | theo tham số | Hợp đồng (lương đóng BH); tham số BH tháng 8 |
| Thu nhập chịu thuế | lương gộp − phần ăn ca trong định mức − phần làm thêm được miễn theo chính sách | theo tham số | Cờ thuế của từng khoản |
| Thu nhập tính thuế | chịu thuế − giảm trừ bản thân − giảm trừ 1 người phụ thuộc − bảo hiểm | theo tham số | Hồ sơ người phụ thuộc; tham số thuế tháng 8 |
| Thuế TNCN | luỹ tiến theo biểu hiệu lực | theo tham số | Phương pháp thuế của An |
| Thực nhận | gộp − bảo hiểm − thuế − tạm ứng (0) | — | — |

Bảng chuyển sang **Đã tính**, phiên bản v1. Kế toán gửi phiếu lương nháp cho toàn bộ khối văn phòng, hạn phản hồi 2 ngày.

**Sai lệch được phát hiện (4/9).** An mở phiếu trên điện thoại, bấm vào "Lương ngày công" và thấy 1 công phép. An nhớ mình nghỉ 2 ngày có đơn. An gửi thắc mắc trên dòng "Công phép". Hệ thống tạo một mục xử lý gắn dòng của An và báo kế toán.

**HR và Kế toán phối hợp.** Kế toán mở mục xử lý, thấy dòng chốt kỳ ghi 1 công phép và 1 nghỉ không lương. Kế toán chuyển câu hỏi cho HR Officer. HR Officer tra đơn từ: đơn phép ngày thứ hai của An được Department Manager duyệt ngày 3/9, sau khi kỳ công đã khoá. Chấm công đã ghi hệ quả của đơn này thành **phần bổ sung từ kỳ trước** với ngày gốc trong tháng 8 `[Đã có căn cứ: ATT.001 §1.4.6]`. Vì bảng lương tháng 8 còn ở Đã tính, kế toán chọn tính lại: hệ thống kéo phần bổ sung vào thành dòng điều chỉnh mang ngày gốc, công phép thành 2, nghỉ không lương thành 0, sinh phiên bản v2. Phiếu nháp v1 của An được đánh dấu lỗi thời và gửi lại.

Nếu bảng đã ở Chờ duyệt trở đi, kế toán không tính lại; phần bổ sung sẽ vào bảng lương tháng 9 thành dòng "Điều chỉnh kỳ trước, ngày gốc tháng 8" `[Đã có căn cứ: quyết định PO 5]`.

**Kết quả sau phê duyệt (6/9).** An xác nhận phiếu v2. Hết hạn, không còn thắc mắc mở; kế toán gửi duyệt. HR Manager mở bảng, xem bảng so sánh với tháng 7 (tổng quỹ tăng do làm thêm), xem lý do phiên bản v2, duyệt. Bảng **Đã duyệt**, bất biến. Hệ thống phát phiếu chính thức, sinh bảng kê bảo hiểm và thuế tháng 8. Kế toán xuất Excel bảng lương và file ngân hàng; Kế toán trưởng duyệt chi ở Tài chính; Tài chính chi ngày 8/9 và báo về, bảng chuyển **Đã chi trả**.

**Phiếu lương An nhìn thấy.** Kỳ tháng 8, phiên bản v2, trạng thái chính thức. Các dòng: công chuẩn 22, công đi làm 20, công phép 2; lương ngày công (bấm ra công thức và ba nguồn); tiền làm thêm 6 giờ với hệ số H1; ăn ca 20 ngày; điện thoại; tổng thu nhập; bảo hiểm phần người lao động; thuế; thực nhận; ngày chi. Phía dưới: "Điều chỉnh kỳ trước: không có" và nút tra cứu tháng 7.

### F2. Công nhân Công nhật ở nông trường (ngắn)

Chị Bình, chế độ Công nhật, thuộc tổ thu hoạch. Trong tháng 8 tổ trưởng nghiệm thu cho chị 18 ca theo giờ (mỗi ca 8 giờ, đơn giá giờ đóng băng 25.000 tại ngày gán) và 4 ca theo sản lượng (tổng 320 bao, đơn giá khoán đóng băng 5.000 mỗi bao). Một ca ngày 30/8 chưa nghiệm thu khi kế toán khoá kỳ nên không nằm trong dòng công ca của kỳ.

Kế toán lập bảng lương tháng 8 theo mẫu Nông trường. Hệ thống cộng dồn dòng công ca: 18 × 8 × 25.000 = 3.600.000 và 320 × 5.000 = 1.600.000; tiền ca 5.200.000, mỗi ca bấm ra được ngày, loại việc, đơn giá, người nghiệm thu. Chị Bình không có tài khoản; tổ trưởng mở phiếu nháp của cả tổ, đọc cho chị, xác nhận thay và ghi tên mình. Bảo hiểm và thuế áp theo hồ sơ của chị (thời vụ ngắn hạn, phương pháp thuế là câu hỏi mở đang chờ PF và CT; ví dụ này để trống).

Ca ngày 30/8 được tổ trưởng nghiệm thu ngày 3/9. Chấm công ghi thành phần bổ sung từ kỳ trước. Bảng tháng 8 lúc đó đã Chờ duyệt, nên tiền của ca này xuất hiện trên phiếu tháng 9 dưới mục "Điều chỉnh kỳ trước, ngày gốc 30/8", với cùng đơn giá đóng băng.

Ví dụ này kiểm tra được bốn mắt xích: Dự án đẩy khối lượng và đơn giá, lương giữ phép nhân; người không tài khoản vẫn xác nhận được; ca muộn không làm mở lại kỳ; phiếu lương nông trường giải thích được từng ca.

---
## G. Tình huống nghiệp vụ cần thiết kế

Mỗi tình huống là một câu hỏi thiết kế phải có câu trả lời trước khi viết SRS. Cột "Quyết định PO" dẫn tới mục K khi chưa chốt.

| # | Tình huống | Điều gì xảy ra | Ai xử lý | Hệ thống hỗ trợ gì | Ràng buộc đã có | Quyết định PO |
|---|---|---|---|---|---|---|
| G1 | Nhân viên vào giữa kỳ | Công chuẩn tính từ ngày vào; phụ cấp tháng chia theo công hưởng lương | Kế toán lương | Đọc ngày vào từ hồ sơ, chia đoạn tự động | Chế độ tính công gán khi vào `[Đã có căn cứ: RULE-WS.002-10]` | Cách chia phụ cấp tháng `[Cần làm rõ]` |
| G2 | Nhân viên nghỉ giữa kỳ | Công đến ngày cuối; phép còn lại; khoản trừ, tạm ứng chưa thu | HR Manager, Kế toán lương | Cảnh báo "nghỉ việc trong kỳ", cho chọn bảng lương nghỉ việc riêng hoặc gộp kỳ | PF.006 để quyết toán ngoài phạm vi `[Đã có căn cứ]` | K5 |
| G3 | Điều chuyển phòng ban hoặc đổi chức vụ giữa kỳ | Phụ cấp chức vụ đổi; đơn vị chịu chi phí đổi | HR Officer | Đọc mốc Work History, chia hai đoạn hoặc áp từ đầu kỳ sau | PT.005 §2.5 chưa nêu hiệu lực `[Đã có căn cứ]` | K6 |
| G4 | Tăng lương giữa kỳ, hiệu lực lùi | Lương hai mức trong một kỳ; kỳ trước cần truy lĩnh | HR Manager | Cần lịch sử lương có hiệu lực; tự sinh dòng điều chỉnh kỳ trước | Chưa có lịch sử hiệu lực `[Đã có căn cứ: CT.005]` | K1 |
| G5 | Nghỉ không lương dài, hưởng bảo hiểm | Không có công, có thể không đóng BH tháng đó | Kế toán lương | Cờ "không đóng BH tháng này" theo ngưỡng công của chính sách | Tham số theo thời gian | Ngưỡng và cờ do ai đặt `[Cần làm rõ]` |
| G6 | Đơn phép, đơn OT duyệt sau khi khoá kỳ | Chấm công ghi thành phần bổ sung kỳ trước | Kế toán lương | Nếu bảng còn Đã tính: tính lại; nếu đã gửi duyệt: dòng điều chỉnh kỳ sau | ATT.001 §1.4.6; quyết định PO 5 | Đã chốt |
| G7 | Nghiệm thu ca muộn ở nông trường | Ca không nằm trong dòng công ca của kỳ | Tổ trưởng, Kế toán lương | Như G6, đơn giá giữ nguyên bản đóng băng | LOGIC.TMB.001 `[Đã có căn cứ]` | Đã chốt |
| G8 | Một người có hai nguồn thu nhập: lương tháng và ca dự án | Cần cả dòng chốt kỳ và dòng công ca | Kế toán lương | Mẫu bảng lương chấp nhận hai nguồn; một người chỉ ở một bảng lương mỗi kỳ | Ràng buộc cứng: một người một bảng lương mỗi kỳ `[Đề xuất]` | K2 (người lai) |
| G9 | Người phụ thuộc thêm hoặc bớt giữa năm | Giảm trừ đổi từ tháng hiệu lực | HR Officer | Đọc theo tháng hiệu lực, không lùi nếu chưa có hồ sơ | PF.001 chưa có cấu trúc | K13 |
| G10 | Thưởng lễ, thưởng tháng 13 | Khoản chịu thuế, có thể không đóng BH | Kế toán lương | Bảng lương bổ sung hoặc cột thưởng trong kỳ; cờ thuế theo loại | Khoản thủ công có cờ thuế, cờ BH `[Đề xuất]` | K4 |
| G11 | Tạm ứng lương giữa kỳ | Trừ vào thực nhận cuối kỳ | Kế toán lương, Kế toán trưởng | Cột tạm ứng nhập tay hoặc nhận từ FM; cảnh báo nếu vượt thực nhận | Quyết định PO 9 | Nguồn tạm ứng từ FM khi nào `[Cần làm rõ]` |
| G12 | Trả lương sai, đã chi | Không mở lại; truy thu hoặc truy lĩnh | Kế toán lương, HR Manager | Dòng điều chỉnh kỳ sau, dòng âm có trần, nhân viên xác nhận; hoặc bảng bổ sung | Sơ đồ 6 | K4, K7 |
| G13 | Nhân viên thắc mắc sau khi bảng đã duyệt | Không sửa bảng đã duyệt | Kế toán lương | Nhận thắc mắc, gắn vào mục xử lý, kết quả đi đường điều chỉnh | Bất biến sau duyệt | Đã chốt |
| G14 | Thay đổi tham số pháp lý giữa năm | Kỳ cũ giữ tham số cũ, kỳ mới dùng tham số mới | Người giữ chính sách | Bộ tham số có ngày hiệu lực; kỳ chọn theo ngày cuối kỳ | Quyết định PO về cấu hình | K8 (ai cập nhật) |
| G15 | Sửa mẫu bảng lương khi kỳ đang Đã tính | Bảng dùng phiên bản mẫu lúc tính | Kế toán lương | Cảnh báo mẫu đã đổi, cho tính lại thành phiên bản mới | Ảnh chụp mẫu theo kỳ `[Đã có căn cứ: MISA A1]` | Đã chốt |
| G16 | Người không có tài khoản hệ thống | Không tự xem phiếu | Tổ trưởng | Xác nhận thay có ghi tên; phiếu in hoặc gửi qua kênh khác | Team Leader persona | K10 |
| G17 | Lương thoả thuận là lương thực nhận | Cần quy đổi ngược ra gộp | Kế toán lương | Hỗ trợ tính ngược theo tham số hiệu lực | Ngoài MVP | K12 |
| G18 | Hai bảng lương cùng kỳ cho cùng mẫu (bổ sung) | Bảng bổ sung đi đủ vòng đời, xuất đề nghị chi riêng, gộp vào bảng kê tháng | Kế toán lương | Đánh dấu "bổ sung", liên kết bảng gốc, không trùng người trên cùng loại dòng | `[Đề xuất]` | K4 |

---

## H. Checklist cấu hình để go-live

Danh sách kiểm tra trước khi chạy kỳ lương thật đầu tiên, theo nhóm. "Loại" nói cấu hình do ai nắm: chính sách, dữ liệu người, kỹ thuật vận hành.

| Nhóm | Hạng mục | Loại | Owner | Thời điểm | Cách kiểm tra | Hậu quả nếu thiếu |
|---|---|---|---|---|---|---|
| 1. Cơ cấu và người | Cây phòng ban, vị trí, nơi làm việc và vùng lương tối thiểu của từng nơi | Dữ liệu | HR Manager | Trước tuần chạy thử | Mỗi nhân viên có đơn vị và nơi làm việc; mỗi nơi có vùng | Sai trần BHTN, sai tổng theo đơn vị |
| 1. Cơ cấu và người | Chế độ tính công gán cho mọi người đang làm việc | Dữ liệu | HR Manager | Trước khoá kỳ | Danh sách người thiếu chế độ rỗng | Không có công chuẩn |
| 2. Hợp đồng và lương | Lương thoả thuận, tỉ lệ hưởng, lương đóng BH có ngày hiệu lực cho mọi người | Dữ liệu | HR Officer, HR Manager | Trước lập kỳ | Báo cáo "người thiếu hợp đồng hiệu lực" rỗng | Chặn tính |
| 2. Hợp đồng và lương | Mức lương cũ nhập thành lịch sử nếu có tăng lương hiệu lực lùi | Dữ liệu | HR Officer | Trước lập kỳ | Đối chiếu với quyết định tăng lương giấy | Sai truy lĩnh |
| 3. Phụ cấp | Danh mục phụ cấp có đơn vị, cơ sở quy đổi, cờ thuế, cờ BH, định mức miễn | Chính sách | Kế toán lương | Trước lập mẫu | Mỗi phụ cấp đủ 5 thuộc tính | Sai thuế, sai BH |
| 3. Phụ cấp | Gán phụ cấp cho từng người có hiệu lực | Dữ liệu | HR Officer | Trước lập kỳ | Số người có phụ cấp khớp danh sách HR | Thiếu tiền |
| 4. Mẫu bảng lương | Mẫu Văn phòng và Nông trường: thành phần, công thức, thứ tự cột, làm tròn | Chính sách | Kế toán lương | Trước chạy thử | Chạy thử 3 người mỗi nhóm, so tay | Sai toàn bảng |
| 4. Mẫu bảng lương | Quy tắc chia đoạn khi vào, nghỉ, đổi lương giữa kỳ | Chính sách | Kế toán lương | Trước chạy thử | Thử một người vào giữa kỳ | Sai tiền người vào, nghỉ |
| 5. Bảo hiểm | Bộ tham số BH hiệu lực: tỷ lệ, mức tham chiếu, trần, điều kiện tham gia | Chính sách | Người giữ chính sách (K8) | Trước chạy thử | Kiểm chứng với bảng kê tháng gần nhất | Sai khấu trừ |
| 5. Bảo hiểm | Thông tin BH từng người: tham gia, ngày bắt đầu, số sổ | Dữ liệu | HR Officer | Trước lập kỳ | Người thuộc diện đều có | Chặn hoặc sai bảng kê |
| 6. Thuế | Bộ tham số thuế hiệu lực: biểu, giảm trừ, ngưỡng, định mức miễn | Chính sách | Người giữ chính sách | Trước chạy thử | So với bảng thuế tháng gần nhất | Sai thuế |
| 6. Thuế | Phương pháp thuế, mã số thuế, người phụ thuộc hiệu lực từng người | Dữ liệu | HR Officer | Trước lập kỳ | Người luỹ tiến có giảm trừ khớp hồ sơ giấy | Sai thuế từng người |
| 7. Làm thêm giờ | Chính sách hệ số theo loại ngày có hiệu lực; ba câu hỏi mở đã chốt | Chính sách | HR Manager | Trước chạy thử | Thử một người có OT lễ | Sai tiền OT |
| 8. Dự án và ca | Danh mục việc, đơn giá, tổ trưởng nghiệm thu; ca đã nghiệm thu đủ | Dữ liệu | Quản lý dự án, Tổ trưởng | Trước khoá kỳ | Số ca chưa nghiệm thu bằng 0 hoặc được chấp nhận đi kỳ sau | Thiếu tiền ca |
| 9. Phân quyền | Ai lập, ai tính, ai duyệt, ai xuất, ai xem lương người khác; cấp trên xem cấp dưới hay không | Kỹ thuật vận hành | System Admin, HR Manager | Trước chạy thử | Thử đăng nhập từng vai | Lộ lương hoặc kẹt duyệt |
| 10. Đầu ra | Mẫu phiếu lương, mẫu Excel bảng lương, mẫu file ngân hàng, kênh cho người không tài khoản | Kỹ thuật vận hành | Kế toán lương, Kế toán trưởng | Trước chạy thử | Mở thử từng mẫu với dữ liệu chạy thử | Không chi được, không phát phiếu |
| 11. Vận hành | Lịch mốc trong tháng, người thay thế khi vắng, danh sách người xử lý thắc mắc, cách lưu nhật ký | Kỹ thuật vận hành | HR Manager, Kế toán trưởng | Trước kỳ thật | Có bảng phân công đã ký | Trễ lương |
| 11. Vận hành | Chạy song song một kỳ với cách làm cũ và đối chiếu từng người | Kỹ thuật vận hành | Kế toán lương | Kỳ thật đầu tiên | Chênh lệch bằng 0 hoặc giải thích được | Không phát hiện sai mẫu |

---
## I. Gap analysis cho kế hoạch hiện tại

Đối tượng đánh giá: kế hoạch chia lát `output/plans/payroll-module-2026-09-09.md` (10 lát S0a–S8, ba pha) và năm tài liệu dự kiến (BRD PAY, SI, PIT; SRS PAY.001, PAY.002, PAY.003, SI.001, PIT.001). Mục này chỉ phân tích và đề xuất. Kế hoạch lát chỉ sửa sau khi PO quyết ở mục K.

| # | Tiêu chí | Nhận xét | Lát hoặc tài liệu | Đề xuất |
|---|---|---|---|---|
| I1 | Mô tả quá kỹ thuật | Kế hoạch gọi tên trường và bảng của chấm công, số cột bảng kê, ngưỡng 30 % khoản trừ. Người đọc nghiệp vụ không đọc được giá trị. `[Đã có căn cứ: S0a, S4, S7]` | S0a, S1, S4, S7 | Giữ tên trường ở SRS; kế hoạch và BRD nói bằng tên dữ liệu nghiệp vụ như mục E. Ngưỡng khoản trừ và các ngưỡng tương tự chuyển thành tham số có hiệu lực, không ghi số trong kế hoạch. `[Đề xuất]` |
| I2 | Chia quá nhỏ làm đứt hành trình | S2 tạo bảng lương gộp chưa có khoản thủ công, S4 mới có; S5 mới có duyệt. Sau pha 1 người dùng chưa chạy được kỳ lương thật vì thiếu thưởng phạt và tạm ứng. | S2, S4, S5 | Chuyển khoản cộng trừ và tạm ứng từ S4 vào S2. Pha 1 phải là "chạy được một kỳ lương văn phòng thật, chưa có bảo hiểm và thuế". `[Đề xuất]` |
| I3 | Trùng trách nhiệm | "Bổ sung kỳ trước" xuất hiện ở S3 (nghiệm thu muộn), S5 (điều chỉnh), ATT.001 §1.4.6. Cách mô tả khác nhau ở ba nơi. Sửa phụ cấp ở S4 nhưng di chuyển ST.001 ở S0a. | S0a, S3, S4, S5 | Một mô tả duy nhất tại thành phần D8 và D20; S3, S5 chỉ dẫn về. Gộp việc di chuyển và sửa nội dung ST.001 vào một đợt. `[Đề xuất]` |
| I4 | Quá nhiều trách nhiệm | PAY.002 nhận nội dung từ S2, S3, S4, S5: lập kỳ, tính hai nhóm, khoản thủ công, vòng đời, duyệt, điều chỉnh, so sánh. Một SRS gánh 8 thành phần D5–D16. | PAY.002 | Tách từ đầu thay vì chờ PO đồng ý: PAY.002 Kỳ lương và tính; PAY.003 Kiểm tra, so sánh và phiếu đối chiếu; PAY.004 Duyệt và điều chỉnh; PAY.005 Đầu ra và bàn giao. `[Đề xuất]` |
| I5 | Nghiệp vụ chưa có nơi xử lý | Quyết toán lương cuối khi nghỉ việc; tài khoản ngân hàng và hình thức nhận lương; phát hành phiếu chính thức khác phiếu đối chiếu; bảng lương bổ sung cùng kỳ; truy thu có trần; báo cáo chi phí theo đơn vị; nhật ký. `[Đã có căn cứ: gap analysis §4; PF.006]` | Không lát nào | Quyết toán nghỉ việc và bảng bổ sung: K4, K5. Tài khoản ngân hàng: tiền đề ở PF (S0a). Phiếu chính thức, nhật ký, báo cáo chi phí: vào lát đầu ra. `[Đề xuất]` |
| I6 | Phụ thuộc chưa thể hiện | Tiền đề lịch sử lương có hiệu lực không có trong S0a nhưng S2 cần. Thuế theo người phụ thuộc sửa PF, CT nhưng hai tài liệu này chưa có lịch. Chặn ATT mở lại kỳ theo trạng thái lương chưa có ở ATT. FM chưa có tài liệu nhưng S5 và S8 bàn giao cho FM. | S0a, S2, S5, S7, S8 | Thêm vào S0a: lịch sử lương hiệu lực (K1), cấu trúc người phụ thuộc, thông tin thuế và BH ở PF, quy tắc chặn mở lại kỳ ở ATT (K7). Ghi rõ FM là ranh giới thủ công cho tới khi có tài liệu. `[Đề xuất]` |
| I7 | Cấu hình bị bỏ sót | Nhóm phân quyền theo phạm vi đơn vị; vùng lương tối thiểu theo nơi làm việc; kênh phiếu lương cho người không tài khoản; hạn phản hồi; người thay thế khi vắng; lịch mốc tháng. `[Đã có căn cứ: mục C1, H]` | S6, S8 | Đưa vào checklist H và vào SRS tương ứng; phân quyền theo phạm vi cần quyết định K9. `[Đề xuất]` |
| I8 | Ngoại lệ chưa tính | Người lai hai nguồn thu nhập (G8); tăng lương hiệu lực lùi (G4); điều chuyển giữa kỳ (G3); thưởng tháng 13 (G10); trả sai đã chi (G12); tham số đổi giữa năm (G14); nghỉ không lương dài (G5). | S2, S3, S5, S6 | Mỗi ngoại lệ có một tình huống ở mục G; SRS phải có UC hoặc RULE tương ứng. `[Đề xuất]` |
| I9 | Quyền và trách nhiệm chưa rõ | Ai nhập thưởng phạt; ai cập nhật tham số pháp lý; Department Manager có xem lương cấp dưới; BOD xem tổng hay chi tiết; ai duyệt tài khoản ngân hàng. `[Đã có căn cứ: B3; mâu thuẫn persona 4, 5]` | BRD PAY | Chốt ở K8, K9, K11 rồi sửa persona trong S0a. `[Cần làm rõ]` |
| I10 | Cần workshop với stakeholder | Quy trình lương thực tế của kế toán hiện nay (Excel, MISA); cách nông trường nghiệm thu và trả lương tiền mặt; nhu cầu chi hai đợt; kênh phiếu cho công nhân; cách thuế và BH đang được kê. | S0b, S3, S8 | Hai buổi: một với Kế toán lương và Kế toán trưởng về vòng đời và đầu ra; một với tổ trưởng nông trường về ca, xác nhận thay và tiền mặt. `[Đề xuất]` |
| I11 | Chưa đủ căn cứ để vào MVP | Lương thực nhận cố định (K12); giờ đêm; khoán tập thể; đơn giá theo nhóm; bảng lương bổ sung cùng kỳ; nối WFA; hạch toán; nhận trạng thái chi tự động từ FM. | Câu hỏi mở của kế hoạch | Để pha sau, ghi rõ trong J. `[Đề xuất]` |

Kết luận cho kế hoạch: khung 10 lát đúng hướng về thứ tự nghiệp vụ, nhưng cần ba thay đổi trước khi viết BRD: bổ sung tiền đề (I6), gom khoản thủ công vào lát lõi (I2), tách PAY.002 (I4). Ba thay đổi này nằm ở K và chờ PO.

---

## J. Đề xuất phạm vi sản phẩm

### J1. Tám capability

| # | Capability | Gồm thành phần | Giá trị nghiệp vụ hoàn chỉnh khi |
|---|---|---|---|
| C1 | Nền tảng và cấu hình | D1, D2, D4 | Kế toán tạo được mẫu, bật thành phần, nhập tham số hiệu lực; phân quyền chạy đúng |
| C2 | Dữ liệu đầu vào | D3, D5, D6, D7, D8 | Mọi đầu vào của một kỳ có chủ, có ngày hiệu lực, có trạng thái chốt |
| C3 | Chạy lương cốt lõi | D9, D10, D11 | Một kỳ tính ra bảng có phiên bản, mỗi ô giải thích được |
| C4 | Kiểm tra và đối chiếu | D12, D13, D14 | Kế toán thấy thiếu và bất thường trước khi gửi duyệt; nhân viên xác nhận ở cấp dòng |
| C5 | Duyệt | D15, D16 | Bảng đi Chờ duyệt, Trả về, Đã duyệt; nhật ký ghi ai làm gì |
| C6 | Đầu ra và bàn giao | D17, D18, D19 | Excel, file ngân hàng, phiếu chính thức, bảng kê; FM nhận và báo chi |
| C7 | Điều chỉnh sau kỳ | D20, D21 | Sai lệch sau duyệt đi đúng đường; thắc mắc có nơi xử lý |
| C8 | Tuân thủ và báo cáo nâng cao | D2 phần BH và thuế, D22, hạch toán | Bảng kê khớp kê khai; chi phí theo đơn vị; phân bổ |

### J2. MVP, pilot, pha sau

**MVP: chạy được một kỳ lương thật cho nhân sự Hành chính, không cần Excel ở giữa.** Gồm C1 (mẫu Văn phòng, tham số BH và thuế nhập tay có hiệu lực), C2 (hợp đồng có hiệu lực, dòng chốt kỳ, phụ cấp, khoản cộng trừ và tạm ứng, bổ sung kỳ trước), C3, C4 (kiểm tra, so sánh với kỳ trước, phiếu đối chiếu trên ứng dụng), C5 (trạng thái nội bộ, HR Manager duyệt), C6 phần Excel và phiếu chính thức, C7 phần dòng điều chỉnh kỳ sau. Bảo hiểm và thuế trong MVP tính theo tham số hiệu lực nhưng bảng kê ở mức Excel đối chiếu, chưa đối chiếu với kê khai.

Không nằm trong MVP: nông trường, file ngân hàng, bảng bổ sung cùng kỳ, quyết toán nghỉ việc tự động, nối WFA, nhận trạng thái chi từ FM tự động, báo cáo chi phí.

**Pilot: thêm nông trường.** C2 thêm dòng công ca; C3 mẫu Nông trường; C4 xác nhận thay bởi tổ trưởng; C6 danh sách chi tiền mặt và file ngân hàng; C7 nghiệm thu muộn. Điều kiện vào pilot: MVP đã chạy song song hai kỳ với cách cũ, chênh lệch giải thích được.

**Pha sau:** C8 đầy đủ (bảng kê khớp kê khai, báo cáo chi phí, phân bổ, hạch toán khi FM có tài liệu); bảng lương bổ sung cùng kỳ; quyết toán nghỉ việc; nối WFA; nhận trạng thái chi tự động; lương thực nhận cố định; giờ đêm; khoán tập thể; đơn giá theo nhóm.

### J3. Thứ tự và phụ thuộc

Bốn mốc theo ngôn ngữ người dùng, thay cho ba pha hiện tại `[Đề xuất]`:

| Mốc | Người dùng nói được gì | Gồm | Đối chiếu 10 lát |
|---|---|---|---|
| M1. Chuẩn bị dữ liệu | "Mọi thứ lương cần đã có chủ và có ngày hiệu lực" | Tiền đề PF, CT, ATT, PM, OT, ST; ba BRD | S0a mở rộng theo I6; S0b |
| M2. Chạy được lương văn phòng | "Kế toán lập, tính, đối chiếu, gửi duyệt, xuất Excel một kỳ thật" | C1, C2, C3, C4, C5, C6 phần Excel và phiếu, C7 dòng điều chỉnh; BH và thuế theo tham số | S1, S2 (+ khoản thủ công từ S4), S5 tách thành duyệt và điều chỉnh, S6, S7 phần công thức, S8 phần phiếu và Excel |
| M3. Chạy được lương nông trường | "Tổ trưởng nghiệm thu, kế toán ra bảng lương tổ, công nhân xác nhận" | Dòng công ca, mẫu Nông trường, xác nhận thay, tiền mặt | S3 đổi tên thành "Lương theo ca nông trường", S4 phần OT nông trường |
| M4. Tuân thủ | "Bảng kê nộp được, phiếu chính thức trên điện thoại, FM báo chi về" | C8, bảng kê khớp kê khai, file ngân hàng, trạng thái chi | S6, S7 phần bảng kê, S8 phần file ngân hàng, việc mới về FM |

Phụ thuộc cứng: M1 trước tất cả; M2 trước M3; M4 cần M2 và tài liệu FM. Trong M2, thứ tự là cấu hình → dữ liệu → tính → kiểm tra → duyệt → đầu ra → điều chỉnh.

### J4. Tiêu chí một pha tạo ra giá trị hoàn chỉnh

- Có một kỳ thật đi từ khoá kỳ công đến bảng đã duyệt mà không cần Excel để tính.
- Mọi ô trên bảng đã duyệt bấm ra được nguồn và chính sách.
- Sai lệch phát sinh sau duyệt có đường đi được ghi trong hệ thống, không sửa tay bảng.
- Nhân viên trong phạm vi pha xem và phản hồi được phiếu.
- Chạy song song một kỳ với cách cũ, chênh lệch bằng 0 hoặc giải thích được từng dòng.
- Người vận hành ký vào checklist H cho các nhóm thuộc pha.

---

## K. Câu hỏi PO cần quyết định

| # | Câu hỏi cần quyết định | Vì sao quan trọng | Thành phần bị ảnh hưởng | Các lựa chọn | Trade-off | Khuyến nghị |
|---|---|---|---|---|---|---|
| K1 | Lịch sử lương có hiệu lực đặt ở hợp đồng hay hồ sơ? | Không có nó thì không tính được đổi lương giữa kỳ và truy lĩnh; là tiền đề của M1 | D3, C2, G4 | (a) Hợp đồng: phụ lục lương có cấu trúc với ngày hiệu lực. (b) Hồ sơ: bảng "quá trình lương" riêng | (a) khớp pháp lý, cần sửa CT.005 sâu. (b) linh hoạt, tách khỏi hợp đồng nhưng hai nơi có thể lệch | (a) |
| K2 | Payroll group là mẫu bảng lương theo chế độ tính công, hay nhóm riêng có thể gán tay? | Quyết định người lai (G8) và cách chia bảng lương | D1, D9, G8 | (a) Mẫu gắn chế độ tính công, mỗi người một bảng. (b) Nhóm lương gán tay, một người có thể ở nhiều bảng | (a) đơn giản, người lai phải chọn một mẫu chấp nhận hai nguồn. (b) linh hoạt, phá ràng buộc một người một bảng, khó kê thuế | (a), mẫu Văn phòng nhận thêm dòng công ca khi cần |
| K3 | Duyệt bảng lương qua trạng thái nội bộ, APV hay WFA? | Quyết định MVP có phụ thuộc điểm gắn mới của WFA hay không | D15, C5 | (a) Nội bộ ở MVP, nối WFA sau. (b) WFA ngay. (c) APV | (a) nhanh, hai cơ chế duyệt tồn tại song song. (b) thống nhất, chậm vì chờ WFA. (c) APV không có kiểu tài liệu bảng lương | (a) |
| K4 | Sai lệch sau duyệt: chỉ dòng điều chỉnh kỳ sau, hay cho phép bảng lương bổ sung cùng kỳ? | Quyết định người lao động có được trả ngay phần thiếu hay chờ tháng sau; ảnh hưởng thuế và bảng kê | D20, sơ đồ 6, G10, G12, G18 | (a) Chỉ kỳ sau. (b) Thêm bảng bổ sung cùng kỳ đi đủ vòng đời. (c) Bảng bổ sung chỉ cho thưởng | (a) đơn giản, người lao động chờ. (b) đúng thực tế, thêm đối tượng và gộp bảng kê. (c) nửa vời | (a) cho MVP, (b) ở M4 |
| K5 | Nghỉ việc giữa kỳ: bảng lương nghỉ việc riêng hay gộp vào kỳ? | PF.006 để ngoài phạm vi; ai trả lương cuối và khi nào | G2, D9, C7 | (a) Gộp vào kỳ, công đến ngày cuối. (b) Bảng nghỉ việc riêng ngay khi có quyết định | (a) không cần thành phần mới, người nghỉ chờ đến kỳ. (b) đúng luật thời hạn, cần vòng đời riêng | (a) cho MVP; (b) sau khi có K4(b) |
| K6 | Phụ cấp đổi theo chức vụ sau điều chuyển có hiệu lực từ ngày điều chuyển hay từ kỳ sau? | PT.005 chưa nói; ảnh hưởng chia đoạn | G3, D3 | (a) Từ ngày điều chuyển, chia đoạn. (b) Từ đầu kỳ sau | (a) chính xác, phức tạp. (b) đơn giản, lệch vài ngày | (b) cho MVP |
| K7 | Chấm công có bị chặn mở lại kỳ khi bảng lương từ Chờ duyệt trở đi không? | Bảo vệ bất biến của bảng lương; hiện BR-ATT-07/09 cho mở lại | D5, D8, sơ đồ 3, ATT | (a) Chặn từ Chờ duyệt. (b) Chặn từ Đã duyệt. (c) Không chặn, mọi thay đổi đi bổ sung kỳ trước | (a) an toàn nhất, kế toán phải trả về mới sửa được. (b) cho phép sửa khi đang chờ duyệt nhưng bảng lệch nguồn. (c) không đổi ATT, nhưng bổ sung kỳ trước mang cả hệ quả của sửa công cùng kỳ | (a) |
| K8 | Ai cập nhật tham số bảo hiểm, thuế, lương tối thiểu và ai duyệt? | Ba persona cùng nhận; sai tham số làm sai toàn bảng | D2, H nhóm 5, 6 | (a) Kế toán lương nhập, Kế toán trưởng duyệt. (b) HR Manager nhập, Kế toán trưởng duyệt. (c) System Admin nhập | (a) đúng chuyên môn. (b) HR nắm luật lao động. (c) không hiểu nghiệp vụ | (a) |
| K9 | Department Manager có xem lương cấp dưới không? BOD xem tổng hay chi tiết? | Phân quyền dữ liệu nhạy cảm; ảnh hưởng màn hình và RBAC | D4 | (a) DM không xem; BOD xem tổng theo đơn vị. (b) DM xem tổng phòng; BOD xem chi tiết. (c) Cấu hình theo công ty | (a) chặt, khó cho DM đề xuất tăng lương. (b) dễ lộ. (c) linh hoạt, thêm cấu hình | (a) cho MVP |
| K10 | Người không có tài khoản nhận phiếu lương qua kênh nào? | Nông trường có nhiều người không dùng ứng dụng | D14, D18, G16 | (a) Tổ trưởng xác nhận thay, phiếu in. (b) Gửi qua tin nhắn điện thoại. (c) Cả hai | (a) không phụ thuộc kênh ngoài. (b) cần dịch vụ gửi tin. (c) đầy đủ | (a) ở pilot |
| K11 | Tài khoản ngân hàng: ai nhập, ai duyệt, đổi giữa kỳ áp từ khi nào? | Không persona nào nhận; sai tài khoản là chi sai người | D3, D17 | (a) HR Officer nhập, HR Manager duyệt, áp cho bảng chưa xuất. (b) Nhân viên tự khai, HR duyệt | (a) kiểm soát, HR thêm việc. (b) đúng người, cần màn cá nhân tầng 0 chưa có SRS | (a) |
| K12 | Có hỗ trợ lương thoả thuận là lương thực nhận không? | Cần tính ngược, phức tạp công thức | D1, G17 | (a) Không ở MVP. (b) Có | (a) đơn giản. (b) phục vụ hợp đồng thực tế nếu có | (a); hỏi HR có hợp đồng dạng này không |
| K13 | Phương pháp thuế theo người và người phụ thuộc lấy từ đâu, mặc định thế nào? | PF và CT chưa có; thuế sai từng người | D2, D3, G9 | (a) Mặc định theo loại đối tượng, ghi đè ở hồ sơ. (b) Bắt buộc khai từng người | (a) chạy được ngay, rủi ro sai mặc định. (b) chính xác, chặn tính khi thiếu | (a) kèm cảnh báo |
| K14 | Nhật ký lưu gì và ai xem? | Kiểm toán và khiếu nại; quyết định độ chi tiết | D16 | (a) Thay đổi trạng thái, phiên bản, người, lý do, nguồn và chính sách đã dùng. (b) Thêm mọi thay đổi ô | (a) đủ giải thích. (b) nặng | (a) |
| K15 | Bảng lương Đã chi trả tính ở đợt chi cuối hay từng đợt? | Chi nhiều đợt ở FM | D15, D17 | (a) Đợt cuối. (b) Trạng thái theo từng người | (a) đơn giản. (b) chính xác cho tiền mặt nhiều đợt | (a) cho MVP |
| K16 | PM giữ "thành tiền" trên ca để tham khảo hay bỏ hẳn? | Tránh hai con số tiền cho một ca | D6, S0a | (a) Bỏ hẳn. (b) Giữ, ghi rõ chỉ tham khảo | (a) một nguồn tiền. (b) quản lý dự án vẫn xem chi phí ước tính | (b) với nhãn "ước tính, không dùng trả lương" |
| K17 | Trần truy thu mỗi kỳ và việc nhân viên xác nhận dòng âm? | Bảo vệ người lao động; tránh thực nhận âm | D20, G12 | (a) Trần là tham số có hiệu lực, dòng âm cần xác nhận. (b) Không trần, kế toán tự quyết | (a) an toàn. (b) linh hoạt | (a) |
| K18 | Chấp nhận ba thay đổi kế hoạch ở mục I: mở rộng S0a, gom khoản thủ công vào S2, tách PAY.002? | Quyết định cấu trúc tài liệu trước khi viết BRD | Kế hoạch lát | (a) Chấp nhận cả ba. (b) Chỉ mở rộng S0a. (c) Giữ nguyên | (a) tài liệu gọn từng hành trình. (c) PAY.002 quá nặng | (a) |

---

## Phụ lục: nguồn đã dùng

- `output/rnd/payroll-current-state-2026-09-09.md`; `output/rnd/payroll-gap-analysis-2026-09-09.md`; `output/plans/payroll-module-2026-09-09.md`.
- `output/research/Misa-Payroll-System-Synthesis-2026-09-09.md` và năm tài liệu khối `Misa-*`; `output/research/vn-payroll-legal-parameters-2026-09-09.md`.
- `erp-docs`: persona HR Officer, HR Manager, Accountant, Finance Manager, BOD, Department Manager, Team Leader, Staff; PF.001/004/006; CT.005/008; ST.001; PT.005; DP; ATT.001/003; WS.001/002; LV; OT.001–006; HLD.001; JOB.001; TMB.002/004; LOGIC.TMB.001; WF.005; WFA.004; NTF.001; RBAC.001/002/004.
