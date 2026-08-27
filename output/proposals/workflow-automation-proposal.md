# Đề Xuất Tính Năng — Tự Động Hóa Quy Trình Làm Việc (Workflow Automation)

| Trường thông tin | Giá trị |
| --- | --- |
| Tên tài liệu | 2026/06/25_Connext ERP_Tự Động Hóa Quy Trình |
| Trạng thái tài liệu | Đang soạn |
| Tóm tắt tác động | Cho phép tự dựng quy trình tự động xuyên suốt các bộ phận — giảm thao tác tay, duyệt trên điện thoại, mọi việc có nhật ký |
| Người sở hữu | {cần xác nhận: tên PdM phụ trách} |
| Sản phẩm | Connext ERP |
| Ngày tạo | 2026/06/25 |
| Ngày duyệt kế hoạch | {cần xác nhận} |
| Liên kết Epic | {cần xác nhận: link Jira ERP} |

### Trạng thái review

| Trường thông tin | Giá trị |
| --- | --- |
| Ngày yêu cầu review lần 1 | {cần xác nhận} |
| Điểm cần review | Phạm vi giai đoạn 1, mô hình "Connext dựng — khách vận hành", ưu tiên nghiệp vụ thí điểm |
| Người review | {cần xác nhận} |
| Bình luận | |

> **Cách dùng tài liệu:** Bản này dành cho Ban Lãnh Đạo (đầy đủ 18 mục). Khi gửi khách hàng DongBac, **ẩn Mục 1, 2, 15, 16** (phần nội bộ). Mục 3–8 là phần trình bày giá trị; Mục 8 chứa **3 ví dụ quy trình chạy thực tế từ đầu đến cuối**.

---

## 1. Cơ cấu tổ chức dự án

> *(Nội bộ — ẩn khi gửi khách hàng)*

| Bộ phận liên quan | Người phụ trách | Ghi chú |
| --- | --- | --- |
| Project Owner | {cần xác nhận} | |
| Planner / Người lập kế hoạch | {cần xác nhận} | |
| Designer | {cần xác nhận} | Màn hình dựng quy trình + màn hình theo dõi |
| Business (BD / OP / Sales) | {cần xác nhận} | Làm việc với DongBac chọn nghiệp vụ thí điểm |
| Tech / Development | {cần xác nhận} | Phát triển trên nền module Phê duyệt sẵn có |
| Corporate (Kế toán / Pháp lý) | {cần xác nhận} | Rà soát bước liên quan chi tiền + dữ liệu |
| Q&A (Product Planning) | {cần xác nhận} | |

---

## 2. Effort phát triển (man-day)

> *(Nội bộ — ẩn khi gửi khách hàng)*

| Estimate đề xuất (man-day) | Estimate nội bộ (man-day) | Kết quả refinement | Chênh lệch | Thực tế |
| --- | --- | --- | --- | --- |
| {cần xác nhận: ~8 tuần cho Giai đoạn 1 (MVP)} | {cần xác nhận: phụ thuộc quy mô team} | | | |

Cơ sở ước lượng: phần lớn nền tảng đã có sẵn ở module Phê duyệt. Lộ trình 3 giai đoạn: Thí điểm (~8 tuần) → Mở rộng nội bộ (~6 tuần) → Kết nối dịch vụ ngoài (~8 tuần). Chi tiết kỹ thuật ở [tài liệu khả thi nội bộ](./Workflow-Automation-Engine-Feasibility-Proposal.md).

---

## 3. Tóm tắt (Summary)

```
For      Lãnh đạo và quản lý cấp cao của doanh nghiệp nông nghiệp xuất khẩu (DongBac)
Who      đang mất nhiều giờ mỗi tuần để chờ ký duyệt giấy, nhập lại số liệu giữa các bộ phận và đối soát thủ công
Our Product is a   công cụ tự dựng quy trình tự động ngay trong hệ thống Connext ERP
That     (1) tự động chuyển việc giữa các bộ phận không cần nhập lại, (2) cho phép duyệt mọi việc trên điện thoại, (3) ghi nhật ký đầy đủ mọi thao tác
Unlike   các công cụ tự động hóa rời bên ngoài (Zapier, Make) vốn không hiểu dữ liệu nông trường — kho lạnh — công nợ và không chạy được trên đồng ruộng
Our Product   gắn liền dữ liệu thật của Connext, dùng được trên điện thoại ngoài hiện trường, giúp một đề nghị thanh toán đi từ 3 ngày xuống dưới 4 giờ
```

---

## 4. Bối cảnh & Mục đích

### Bối cảnh vấn đề

DongBac vận hành chuỗi khép kín `vườn → nhà máy → kho lạnh → container → kế toán → nhân sự`. Hiện mỗi bộ phận ghi chép riêng và chuyển việc cho nhau bằng giấy, Zalo hoặc Excel. Connext ghi nhận 4 vấn đề:

- **Dữ liệu rời rạc, phải nhập lại**: Số liệu thu hoạch ghi sổ, gửi nhà máy nhập lại, kho cập nhật riêng — ba nơi lệch nhau. (P1)
- **Duyệt bằng giấy, chậm và dễ kẹt**: Đề nghị thanh toán chờ ký tay; lãnh đạo đi công tác là việc đứng lại nhiều ngày. (P3)
- **Giao việc và nghiệm thu bằng miệng/giấy**: Không có dấu thời gian, ảnh, vị trí — khó quy trách nhiệm khi sai sót. (P5)
- **Không có cảnh báo chủ động**: Hợp đồng sắp hết hạn, hàng kho lạnh sắp hết hạn dùng, ngân sách sắp vượt — đều phát hiện muộn. (P4)

### Mục đích

- **Tăng năng suất**: Việc tự chạy từ bộ phận này sang bộ phận khác, bỏ bước nhập lại và chờ giấy tờ.
- **Hoạt động kinh doanh dựa trên dữ liệu**: Mọi quy trình đều ghi nhật ký, lãnh đạo theo dõi tiến độ và điểm tắc theo thời gian thực.
- **Tạo lợi thế cạnh tranh cho sản phẩm**: Connext trở thành hệ thống "tự động hóa được" theo đặc thù nông nghiệp xuất khẩu — điều các ERP phổ thông không có.

### Điều kiện tiên quyết

- ① Phạm vi ảnh hưởng: Áp dụng cho cả web và điện thoại; người duyệt và người vận hành dùng điện thoại ngoài hiện trường.
- ② Đối tượng nghiệp vụ: Các quy trình thuộc Nhân sự, Sản xuất, Kho, Tài chính, Dự án.
- ③ Mô hình vận hành: Connext (chuyên viên triển khai) dựng sẵn quy trình mẫu; quản lý DongBac chỉ chọn, chỉnh thông số và bấm chạy.

---

## 5. Vấn đề khách hàng cần giải quyết / Giá trị mang lại

| Persona (Vai trò) | Vấn đề của khách hàng (As-Is) | Giải pháp / Giá trị mang lại (To-Be) |
| --- | --- | --- |
| **Giám đốc Tài chính** | • Đề nghị thanh toán bằng giấy, ký tay, chậm | • Duyệt thanh toán trên điện thoại, có kiểm tra ngân sách tự động trước khi trình (D4) |
| | • Vượt ngân sách phát hiện cuối kỳ | • Hệ thống tự chặn/cảnh báo khi đề nghị vượt hạn mức |
| | • Tạm ứng quá hạn không ai nhắc | • Tự nhắc và báo cấp trên khi tạm ứng quá hạn |
| **Trưởng phòng Nhân sự** | • Tổng hợp công 5 điểm làm bằng Excel mỗi tháng | • Quy trình chốt công cuối tháng tự khóa và báo bộ phận lương |
| | • Hợp đồng hết hạn theo dõi thủ công | • Tự nhắc trước 30 ngày và mở luồng gia hạn |
| **Quản đốc / Tổ trưởng (hiện trường)** | • Giao việc, nghiệm thu qua Zalo, không dấu vết | • Xác nhận trên điện thoại kèm ảnh + vị trí + thời gian (P5, D2) |
| | • Sản lượng thu hoạch ghi tay, nhà máy nhập lại | • Xác nhận thu hoạch một lần, hệ thống tự sinh lệnh sản xuất và cập nhật kho (D1) |
| **Thủ kho (kho lạnh)** | • Hàng sắp hết hạn dùng phát hiện muộn → hao hụt | • Tự đếm ngược hạn dùng và cảnh báo để bán/chuyển kịp (P4) |
| **Ban Lãnh Đạo** | • Báo cáo trễ ~10 ngày, không thấy bức tranh chung | • Theo dõi tiến độ và điểm tắc của mọi quy trình theo thời gian thực (D5) |

---

## 6. Kết quả kinh doanh, mục tiêu hoặc chỉ số (KGI / KPI)

| Loại | Chỉ số | Ghi chú |
| --- | --- | --- |
| KGI | • Giảm thời gian duyệt đề nghị thanh toán từ 3 ngày xuống dưới 4 giờ | Đo bằng thời gian từ lúc gửi tới lúc duyệt xong |
| | • Giảm thời gian đối soát thủ công (công, sản lượng, công nợ) ít nhất 8 giờ/tuần cho mỗi bộ phận | So sánh trước/sau khi áp dụng |
| | • 100% việc quan trọng (duyệt, chốt, nghiệm thu) có nhật ký đầy đủ | Hiện trạng phần lớn không có dấu vết |
| KPI | • Số quy trình đang hoạt động trên hệ thống | Mục tiêu Giai đoạn 1: ≥ 5 quy trình thật |
| | • Tỷ lệ đơn/đề nghị xử lý hoàn toàn trên hệ thống (không giấy/Zalo) | Mục tiêu: ≥ 80% trong 3 tháng đầu |
| | • Thời gian duyệt trung bình mỗi bước | Theo dõi để phát hiện điểm tắc |
| | • Số lần quy trình chạy mỗi tháng | Đo mức độ sử dụng thực tế |

---

## 7. Khảo sát đối thủ cạnh tranh

| Tên đối thủ / Dịch vụ | Tổng quan tính năng | Đặc điểm UI/UX | Cơ hội để sản phẩm của ta vượt trội |
| --- | --- | --- | --- |
| **Zapier** | • Nối hàng nghìn ứng dụng đám mây<br>• Tự động chạy theo sự kiện | • Kéo-thả đơn giản<br>• Hợp dân văn phòng | • Không hiểu dữ liệu nông trường/kho lạnh/công nợ của ERP<br>• Không dùng được ngoài đồng ruộng, không có ảnh + vị trí |
| **Make (Integromat)** | • Dựng kịch bản nhiều bước phức tạp<br>• Nhiều nhánh điều kiện | • Trực quan dạng sơ đồ<br>• Học hơi khó với người không kỹ thuật | • Là công cụ rời, dữ liệu vẫn nằm ngoài ERP — phải nhập lại<br>• Không có quy trình duyệt theo phòng ban dựng sẵn |
| **Microsoft Power Automate** | • Tự động hóa gắn bộ Office<br>• Có luồng duyệt | • Quen với ai dùng Microsoft 365 | • Gắn chặt hệ sinh thái Microsoft, chi phí cao<br>• Không thiết kế cho nông nghiệp xuất khẩu Việt Nam |
| **Base.vn (Workflow)** | • Quy trình duyệt nội bộ cho doanh nghiệp Việt | • Tiếng Việt, dễ dùng | • Không gắn dữ liệu sản xuất — kho — tài chính trong cùng một hệ thống vận hành |

**Khác biệt cốt lõi:** các đối thủ là công cụ **rời**, đứng ngoài dữ liệu vận hành. Connext tự động hóa **ngay trên** dữ liệu thật (vườn, kho, lương, công nợ), dùng được ngoài hiện trường, và kế thừa luồng duyệt đã chạy thật trong hệ thống.

---

## 8. Use case & Hình dung phương án triển khai

### Use case

| STT | Vai trò | Mô tả use case |
| --- | --- | --- |
| 1 | Nhân viên + Quản lý (Nhân sự) | Nhân viên mở điện thoại gửi đơn xin nghỉ. Hệ thống tự kiểm tra số phép còn lại, nếu đủ thì chuyển quản lý duyệt; quản lý duyệt một chạm; hệ thống tự trừ phép, cập nhật bảng công và báo lại nhân viên — không qua Zalo, có dấu vết. |
| 2 | Người đề nghị + Giám đốc Tài chính (Tài chính) | Kế toán lập đề nghị thanh toán. Hệ thống tự lấy ngân sách còn lại của phòng; nếu trong hạn mức và ≤ 10 triệu thì trưởng phòng duyệt, nếu vượt thì cần thêm Giám đốc Tài chính; duyệt xong hệ thống ghi chi và trừ ngân sách — lãnh đạo duyệt từ xa trên điện thoại. |
| 3 | Tổ trưởng + Quản đốc + Thủ kho (Sản xuất) | Tổ trưởng xác nhận sản lượng thu hoạch một lô vườn kèm ảnh và vị trí. Hệ thống tự tạo phiếu bàn giao nhà máy, sinh lệnh sản xuất và cập nhật tồn nguyên liệu, rồi báo quản đốc và thủ kho — không nơi nào phải nhập lại. |
| 4 | Thủ kho (Kho lạnh) | Mỗi sáng hệ thống tự rà hàng trong kho lạnh, phát hiện lô sắp hết hạn dùng và gửi cảnh báo cho thủ kho để bán hoặc chuyển kịp — không còn phát hiện muộn gây hao hụt. |

### Ba ví dụ quy trình chạy thực tế từ đầu đến cuối (E2E)

> Mỗi quy trình gồm các bước: **Khởi chạy** (ai/điều gì kích hoạt) → các bước xử lý → **kết quả**. Ô `[Điều kiện?]` là điểm rẽ nhánh theo dữ liệu.

#### Ví dụ 1 — Nhân sự: Đơn xin nghỉ phép / tăng ca *(nghiệp vụ thí điểm Giai đoạn 1)*

**Hiện tại (As-Is):** Nhân viên nhắn Zalo cho tổ trưởng → tổ trưởng hỏi quản lý → quản lý đồng ý miệng → nhân sự nhập tay vào hệ thống → trừ phép. Không dấu thời gian, dễ sót, hay tranh cãi.

**Sau khi tự động hóa (To-Be):**

```
[Khởi chạy] Nhân viên bấm "Gửi đơn nghỉ" trên điện thoại
      │
      ▼
[Lấy số phép còn lại]  ──►  [Đủ phép?] ──(Không)──► [Báo nhân viên: không đủ phép] → Kết thúc
      │ (Có)
      ▼
[Quản lý duyệt]  (hạn 24 giờ; quá hạn tự báo cấp trên)
      │
   ┌──┴────────────┐
(Duyệt)        (Từ chối)
   │                │
   ▼                ▼
[Trừ phép +      [Báo nhân viên
 cập nhật bảng    lý do từ chối]
 công]                │
   │                  ▼
   ▼               Kết thúc
[Báo nhân viên + bộ phận lương] → Kết thúc
```

**Giá trị:** bỏ Zalo, có dấu vết đầy đủ; duyệt một chạm trên điện thoại; số phép và bảng công tự cập nhật, không nhập lại. (P5, P3, D2)

#### Ví dụ 2 — Tài chính: Đề nghị thanh toán có kiểm tra ngân sách

**Hiện tại (As-Is):** Lập phiếu giấy → trình ký từng cấp → sếp đi công tác là kẹt nhiều ngày → vượt ngân sách phát hiện cuối kỳ.

**Sau khi tự động hóa (To-Be):**

```
[Khởi chạy] Kế toán lập "Đề nghị thanh toán"
      │
      ▼
[Lấy ngân sách còn lại của phòng/dự án]
      │
      ▼
[Số tiền > 10 triệu  HOẶC  vượt ngân sách?]
      │
  ┌───┴───────────────┐
(Không)             (Có)
  │                    │
  ▼                    ▼
[Trưởng phòng      [Trưởng phòng duyệt]
 duyệt]                 │
  │                     ▼
  │               [Giám đốc Tài chính duyệt]
  │                     │
  └─────────┬───────────┘
            ▼
[Ghi nhận chi + trừ ngân sách]
            │
            ▼
[Báo người đề nghị + kế toán] → Kết thúc
```

**Giá trị:** lãnh đạo duyệt trên điện thoại từ xa (D4); ngân sách kiểm tra tự động trước khi chi (P3); mọi bước có nhật ký để đối chiếu.

#### Ví dụ 3 — Sản xuất: Xác nhận thu hoạch → Lệnh sản xuất → Cập nhật kho *(luồng "dữ liệu tự chảy" — D1)*

**Hiện tại (As-Is):** Tổ trưởng ghi sản lượng ra sổ/Excel → gửi nhà máy → nhà máy nhập tay lệnh sản xuất → kho cập nhật riêng. Ba nơi số liệu lệch, không truy ngược được từ thùng hàng về lô vườn.

**Sau khi tự động hóa (To-Be):**

```
[Khởi chạy] Tổ trưởng xác nhận sản lượng thu hoạch lô vườn
            trên điện thoại (kèm ảnh + vị trí + thời gian)
      │
      ▼
[Tạo phiếu bàn giao cho nhà máy]
      │
      ▼
[Sinh lệnh sản xuất tương ứng]
      │
      ▼
[Cập nhật tồn nguyên liệu trong kho]
      │
      ▼
[Báo quản đốc nhà máy + thủ kho] → Kết thúc
```

**Giá trị:** xác nhận một lần, ba bộ phận tự cập nhật, không nhập lại (D1); mỗi thùng hàng truy ngược được về đúng lô vườn và người thu hoạch (P2 — yêu cầu của thị trường EU/Nhật).

### Hình dung phương án triển khai

- **Nền tảng kế thừa**: Xây trên module Phê duyệt đang chạy thật (đã có người duyệt theo vai trò/phòng ban, hạn xử lý, nhật ký, tách dữ liệu theo từng khách hàng). Bước "duyệt" trở thành một loại bước trong quy trình.
- **Các loại bước (Giai đoạn 1)**: lấy dữ liệu, rẽ nhánh theo điều kiện, duyệt, ghi/cập nhật dữ liệu, gửi thông báo.
- **Cách khởi chạy**: bấm tay, theo lịch (ví dụ mỗi sáng), hoặc theo sự kiện (ví dụ "xác nhận thu hoạch").
- **Kết nối dịch vụ bên ngoài** (Giai đoạn 2): gửi email (Gmail), ghi ra Google Sheets, nhắn nhóm chat — gắn thêm vào bước "gửi thông báo" của các quy trình trên.

---

## 9. Yêu cầu chức năng (Functional Requirements)

### A. Dựng & quản lý quy trình

| ID | Tên chức năng | Mô tả chức năng (làm gì + khi nào + kết quả) | Ghi chú |
| --- | --- | --- | --- |
| FR-A1 | Kho quy trình mẫu | Quản lý chọn một quy trình mẫu dựng sẵn (nghỉ phép, thanh toán…), chỉnh thông số, rồi bật chạy. | Là màn hình chính cho người dùng không kỹ thuật |
| FR-A2 | Màn hình dựng quy trình (kéo-thả) | Chuyên viên Connext kéo-thả các bước để tạo quy trình mới cho khách. | Dành cho người dựng (admin), không cho người vận hành thường |
| FR-A3 | Lưu phiên bản & khóa khi đang chạy | Khi chỉnh quy trình, các việc đang chạy giữ nguyên quy trình cũ tới khi xong. | Kế thừa từ module Phê duyệt |
| FR-A4 | Phân quyền quy trình | Quy định ai được tạo / sửa / chạy / duyệt từng quy trình. | Theo vai trò |

### B. Các bước xử lý trong quy trình

| ID | Tên chức năng | Mô tả chức năng | Ghi chú |
| --- | --- | --- | --- |
| FR-B1 | Bước lấy dữ liệu | Quy trình tự đọc dữ liệu sẵn có (số phép, ngân sách, tồn kho) để dùng cho bước sau. | Chỉ đọc trong phạm vi được phép |
| FR-B2 | Bước rẽ nhánh theo điều kiện | Quy trình rẽ hướng khác nhau tùy số liệu (ví dụ số tiền > 10 triệu). | |
| FR-B3 | Bước duyệt | Trình người/nhóm/phòng duyệt; hỗ trợ duyệt 1 người hoặc tất cả; có hạn xử lý và người thay thế khi quá hạn. | Kế thừa module Phê duyệt |
| FR-B4 | Bước ghi/cập nhật dữ liệu | Quy trình tự ghi kết quả vào hệ thống (trừ phép, ghi chi, sinh lệnh sản xuất). | Có kiểm soát để không ghi trùng |
| FR-B5 | Bước gửi thông báo | Gửi thông báo trong ứng dụng cho người liên quan khi tới bước cần biết. | Email/chat ở Giai đoạn 2 |

### C. Khởi chạy & theo dõi

| ID | Tên chức năng | Mô tả chức năng | Ghi chú |
| --- | --- | --- | --- |
| FR-C1 | Khởi chạy bằng tay | Người dùng bấm nút để chạy một quy trình. | |
| FR-C2 | Khởi chạy theo lịch | Quy trình tự chạy theo lịch (ví dụ rà hàng kho lạnh mỗi sáng). | |
| FR-C3 | Khởi chạy theo sự kiện | Quy trình tự chạy khi một việc xảy ra (ví dụ xác nhận thu hoạch). | |
| FR-C4 | Màn hình theo dõi | Xem các quy trình đang chạy, đã xong, hoặc bị lỗi và lỗi ở bước nào. | |

### D. Kết nối dịch vụ bên ngoài *(Giai đoạn 2)*

| ID | Tên chức năng | Mô tả chức năng | Ghi chú |
| --- | --- | --- | --- |
| FR-D1 | Gửi email | Bước thông báo gửi được email cho người trong/ngoài công ty. | {cần xác nhận: ưu tiên dịch vụ email} |
| FR-D2 | Ghi ra Google Sheets | Quy trình tự ghi một dòng vào bảng tính lãnh đạo theo dõi. | |
| FR-D3 | Nhắn nhóm chat | Gửi cảnh báo vào nhóm chat của tổ/phòng. | {cần xác nhận: chọn nền tảng chat} |

---

## 10. Yêu cầu màn hình (Screen Requirements)

> Link Figma: {cần xác nhận — sẽ bổ sung ở bước thiết kế}

### A. Dựng & quản lý quy trình

| ID | Tên màn hình | Mô tả màn hình | Ghi chú |
| --- | --- | --- | --- |
| SC-A1 | Kho quy trình mẫu | Danh sách quy trình mẫu theo bộ phận; mỗi mẫu có nút "Dùng" và phần chỉnh thông số. | Mapping FR-A1 |
| SC-A2 | Màn hình dựng quy trình | Vùng kéo-thả các bước nối thành sơ đồ; bảng cấu hình cho từng bước. | Mapping FR-A2, FR-B1–B5 |

### C. Khởi chạy & theo dõi

| ID | Tên màn hình | Mô tả màn hình | Ghi chú |
| --- | --- | --- | --- |
| SC-C1 | Danh sách lần chạy | Bảng các lần chạy kèm trạng thái (đang chạy/xong/lỗi) và thời gian từng bước. | Mapping FR-C4 |
| SC-C2 | Chi tiết một lần chạy | Sơ đồ quy trình tô đậm bước đã qua, dừng ở bước lỗi kèm lý do. | Mapping FR-C4 |

> Bước nền (FR-B1, FR-B4 chạy ngầm) không cần màn hình riêng.

---

## 11. Yêu cầu phi chức năng (Non-functional Requirements)

| Hạng mục | Yêu cầu |
| --- | --- |
| Hiệu năng | • Mỗi bước xử lý xong trong vài giây với việc thông thường<br>• Chịu được mùa cao điểm khi lượng việc tăng 30–50%<br>• `{cần xác nhận: số lần chạy đồng thời mục tiêu}` |
| Bảo mật | • Mỗi quy trình chỉ đọc/ghi đúng phạm vi dữ liệu được cấp phép<br>• Dữ liệu các khách hàng tách biệt tuyệt đối, không lẫn<br>• Bước chạm tới dữ liệu nhạy cảm (tiền, lương) phải giới hạn theo danh sách cho phép |
| Giám sát | • Theo dõi tỷ lệ chạy thành công, thời gian mỗi bước, hàng đợi xử lý<br>• Cảnh báo khi tỷ lệ lỗi vượt ngưỡng |
| Backup / Restore | • Theo chính sách sao lưu hiện hành của Connext ERP<br>• Một quy trình lỗi giữa chừng không được để lại dữ liệu ghi dở |
| Kế hoạch release | • Giai đoạn 1 thí điểm nghiệp vụ Nhân sự cho DongBac<br>• Mở rộng Tài chính + Sản xuất sau khi thí điểm ổn |

---

## 12. Trade-off / Rủi ro

| STT | Trade-off / Rủi ro | Tác động | Phân loại xử lý | Phương án xử lý |
| --- | --- | --- | --- | --- |
| 1 | Người không kỹ thuật khó tự dựng quy trình nhiều nhánh | Công cụ có thể ít người dùng nếu bắt khách tự dựng | Giảm thiểu | • Connext dựng sẵn quy trình mẫu; khách chỉ chọn và chỉnh thông số |
| 2 | Bước tự ghi dữ liệu (tiền, kho, lương) có thể ghi sai phạm vi | Sai lệch dữ liệu vận hành nghiêm trọng | Giảm thiểu | • Giới hạn theo danh sách dữ liệu cho phép + kiểm soát quyền chặt chẽ ngay từ Giai đoạn 1 |
| 3 | Quy trình lỗi giữa chừng để lại việc làm dở | Dữ liệu nửa vời, khó đối soát | Giảm thiểu | • Ghi nhật ký từng bước; thiết kế bước ghi không trùng và có thể chạy lại an toàn |
| 4 | Kết nối dịch vụ ngoài (Gmail, Google Sheets, chat) có thể đổi/chập chờn | Thông báo ra ngoài lỗi | Chấp nhận + Giảm thiểu | • Đưa về Giai đoạn 2; chọn từng kết nối theo nhu cầu thật, không làm dàn trải |
| 5 | Phình phạm vi (đòi làm tất cả nghiệp vụ cùng lúc) | Chậm tiến độ, khó kiểm soát chất lượng | Tránh | • Cố định thí điểm Nhân sự trước; mở rộng theo từng giai đoạn có cổng kiểm soát |

---

## 13. Plan / Giá

- **Hình thức cung cấp**: {cần xác nhận} — đề xuất gói cao cấp (gắn với giai đoạn "Tự động hóa" GĐ3 trong lộ trình DongBac) hoặc tính năng tăng thêm có phí.
- **Định giá**: {cần xác nhận}
- **So sánh với giá đối thủ**: Công cụ rời bên ngoài (Zapier/Make) tính phí theo số lần chạy hằng tháng; Connext gắn sẵn trong hệ thống nên không phát sinh phí kết nối rời.
- **Chi phí hạ tầng cần tính đến**: phần xử lý nền chạy ngầm; phí dịch vụ email/Google ở Giai đoạn 2.

---

## 14. Test case

```
{cần xác nhận: Test case sẽ được liệt kê ở tài liệu riêng}
```

---

## 15. Góc nhìn Customer Support

> *(Nội bộ — ẩn khi gửi khách hàng)*

| Vấn đề cần xác định | Câu trả lời từ PM | Ghi chú (task) |
| --- | --- | --- |
| Có phải release cho toàn bộ khách hàng không? | Một phần (thí điểm DongBac trước) | |
| Có phải tính năng mở mặc định không? | No | Bật theo từng khách |
| └ (Nếu No) TechCS có quyền mở cho khách hàng không? | {cần xác nhận} | |
| Có cần setup hệ thống ban đầu không? | Yes | Connext dựng quy trình mẫu cho khách |
| └ Chia sẻ tài liệu setup | {cần xác nhận: URL} | |
| └ Ai phụ trách setup? | Chuyên viên triển khai Connext | |
| Có chi phí khởi tạo khi bắt đầu sử dụng không? | {cần xác nhận} | |
| Có chi phí hàng tháng không? | {cần xác nhận} | |
| Có tính phí theo usage không? | {cần xác nhận} | |
| Có giới hạn theo plan không? | {cần xác nhận} | |
| Khách hàng cần điều kiện gì để dùng? | Đã dùng module liên quan (Nhân sự/Tài chính/Sản xuất) | |
| Có hạn chế chức năng nào cần lưu ý? | Giai đoạn 1 chưa có kết nối dịch vụ ngoài | |
| Có release theo phase không? | Yes | 3 giai đoạn |
| └ Nếu Yes thì lịch ra sao? | Thí điểm → Mở rộng nội bộ → Kết nối ngoài | |
| └ Yêu cầu cho giai đoạn hiện tại đã được cập nhật chưa? | {cần xác nhận} | |
| Có cần viết release note không? | Yes | |
| Có cần thông báo riêng cho khách hàng cụ thể không? | Yes | DongBac |
| Có đưa vào tài liệu sales không? | Yes | |
| Có phát press release không? | {cần xác nhận} | |
| Có tổ chức seminar không? | {cần xác nhận} | |
| Có làm video training nội bộ không? | Yes | Hướng dẫn quản lý dùng quy trình mẫu |

---

## 16. Q&A và kết luận

> *(Nội bộ — ẩn khi gửi khách hàng)*

| Câu hỏi | Trạng thái | Người đặt câu hỏi | Thảo luận / Câu trả lời | Kết luận |
| --- | --- | --- | --- | --- |
| Có làm lại từ đầu hay tận dụng module Phê duyệt? | Đã giải quyết | Nội bộ | Tận dụng và mở rộng module Phê duyệt; bước "duyệt" thành một loại bước | Mở rộng, không làm mới |
| Khách tự dựng quy trình hay Connext dựng? | Đã giải quyết | Nội bộ | Connext dựng mẫu, khách chỉnh thông số và vận hành | Mô hình "Connext dựng — khách vận hành" |
| Khi nào làm kết nối Google Sheets/Gmail/chat? | Mở | Nội bộ | Đưa vào Giai đoạn 2 sau khi engine nội bộ ổn | Giai đoạn 2 |
| Nghiệp vụ nào thí điểm trước? | Đã giải quyết | Nội bộ | Nhân sự (nghỉ phép/tăng ca/hợp đồng) — gần module sẵn có nhất | Thí điểm Nhân sự |

---

## 17. Những việc không làm (Not Doing)

| Việc không làm | Lý do |
| --- | --- |
| Kết nối Google Sheets / Gmail / nhóm chat | Để Giai đoạn 2 — engine nội bộ phải ổn trước; kết nối ngoài tốn chi phí vận hành lâu dài |
| Để quản lý DongBac tự dựng quy trình từ màn hình trống | Dựng quy trình nhiều nhánh cần tư duy logic; Connext dựng sẵn mẫu cho khách |
| Chạy nhiều nhánh song song / quy trình lồng quy trình | Tính năng nâng cao, để giai đoạn sau khi nhu cầu rõ |
| Làm tất cả nghiệp vụ (Nhân sự + Tài chính + Sản xuất + Dự án) cùng lúc | Khóa phạm vi: thí điểm Nhân sự trước, mở rộng theo giai đoạn |
| Thay thế hoàn toàn cách duyệt hiện có ngay lập tức | Chạy song song một thời gian rồi mới chuyển hẳn để tránh gián đoạn |

---

## 18. Link tài liệu liên quan

| Tên tài liệu | URL |
| --- | --- |
| Tài liệu khả thi nội bộ (kỹ thuật) | [Workflow-Automation-Engine-Feasibility-Proposal.md](./Workflow-Automation-Engine-Feasibility-Proposal.md) |
| Thiết kế kiến trúc gốc | `materials/erpdev-Workflow Automation Engine - Architecture Design` |
| Personas | [personas/](../../modules/personas/) |
| Đề xuất tổng thể DongBac | [DongBac-ERP-Feature-Proposal.md](./DongBac-ERP-Feature-Proposal.md) |
| Thiết kế Figma | {cần xác nhận} |

---

*Connext Solutions — Đồng hành cùng doanh nghiệp nông nghiệp Việt Nam trong hành trình số hóa vận hành.*
