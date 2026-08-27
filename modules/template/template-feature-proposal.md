# Template Feature Proposal — PRD Chuẩn 18 Mục

> **Mục đích**: Template này hướng dẫn Claude viết một **Feature Proposal / PRD (Product Requirements Document)** hoàn chỉnh để trình lên client hoặc stakeholder nội bộ. Cấu trúc gồm 18 mục, dựa trên format chuẩn dùng cho sản phẩm SaaS B2B.

---

## Nguyên tắc bắt buộc tuân thủ

1. **Cụ thể, không chung chung**: Mỗi mô tả, ID, persona phải gắn với tính năng thực tế — không để placeholder rỗng. Nếu thiếu thông tin, đánh dấu `{cần xác nhận: ...}` thay vì bỏ trống.
2. **Đánh ID rõ ràng**: Yêu cầu chức năng dùng prefix `FR-` (FR-A1, FR-A2, FR-B1...), Yêu cầu màn hình dùng `SC-` (SC-A1, SC-B1...). Nhóm theo các module logic (A, B, C...).
3. **Có thể đo lường**: KPI / KGI phải là chỉ số đo được (MAU, churn rate, NPS, conversion rate...), không phải mục tiêu mơ hồ kiểu "tăng trải nghiệm".
4. **Persona cụ thể**: Vấn đề (As-Is) và giải pháp (To-Be) phải gắn với role rõ ràng.
5. **Đối chiếu đối thủ**: Luôn so sánh tối thiểu 3 sản phẩm đối thủ và chỉ ra điểm sản phẩm của ta có thể vượt trội.
6. **MVP mindset**: Mục "Những việc không làm" rất quan trọng — phải liệt kê những gì KHÔNG có trong scope hiện tại để tránh phình scope.
7. **Ngôn ngữ output**: Mặc định viết bằng tiếng Việt.

---

## Phần đầu tài liệu (metadata bắt buộc)

| Trường thông tin    | Giá trị                                |
| ------------------- | -------------------------------------- |
| Tên tài liệu        | YYYY/MM/DD\_\<Sản phẩm\>\_\<Tên tính năng\>  |
| Trạng thái tài liệu | Đang soạn / Đang review / Đã duyệt     |
| Tóm tắt tác động    | \<1 dòng tóm tắt impact của tính năng\>  |
| Người sở hữu        | \<tên PdM\>                              |
| Sản phẩm            | \<tên sản phẩm\>                         |
| Ngày tạo            | YYYY/MM/DD                             |
| Ngày duyệt kế hoạch | YYYY/MM/DD                             |
| Liên kết Epic       | \<link JIRA epic\>                       |

### Trạng thái review

| Trường thông tin                           | Giá trị |
| ------------------------------------------ | ------- |
| Ngày yêu cầu review lần 1                  |         |
| Điểm cần review (focus chính của reviewer) |         |
| Người review                               |         |
| Bình luận                                  |         |

---

## 1. Cơ cấu tổ chức dự án

| Bộ phận liên quan                                              | Người phụ trách | Ghi chú |
| -------------------------------------------------------------- | --------------- | ------- |
| Project Owner                                                  |                 |         |
| Planner / Người lập kế hoạch                                   |                 |         |
| Designer                                                       |                 |         |
| Business (BD là chính, tùy case có thêm OP / Sales)            |                 |         |
| Tech / Development                                             |                 |         |
| Corporate (Kế toán / Pháp lý / Tổng hợp tùy tính năng)        |                 |         |
| Q&A (Product Planning là chính, tùy case có thêm user nội bộ) |                 |         |

---

## 2. Effort phát triển (man-day)

| Estimate đề xuất (man-day) | Estimate nội bộ (man-day) | Kết quả refinement | Chênh lệch | Thực tế |
| -------------------------- | ------------------------- | ------------------ | ---------- | ------- |
| \<số\>                     | \<số\>                    |                    |            |         |

---

## 3. Tóm tắt (Summary)

Sử dụng template Geoffrey Moore positioning statement:

```
For      <đối tượng người dùng mục tiêu>
Who      <vấn đề / pain point họ đang gặp>
Our Product is a   <tên / loại sản phẩm>
That     <ba lợi ích chính sản phẩm cung cấp>
Unlike   <đối thủ chính>
Our Product   <điểm khác biệt / lợi thế cạnh tranh, kết thúc bằng outcome cụ thể>
```

---

## 4. Bối cảnh & Mục đích

### Bối cảnh vấn đề

\<Đoạn dẫn dắt\> + 4 bullet mô tả vấn đề / sự không hiệu quả hiện tại:

- **\<Tên vấn đề 1\>**: \<giải thích chi tiết\>
- **\<Tên vấn đề 2\>**: \<giải thích\>
- **\<Tên vấn đề 3\>**: \<giải thích\>
- **\<Tên vấn đề 4\>**: \<giải thích\>

### Mục đích

- **Tăng năng suất**: \<bằng cách nào\>
- **Hoạt động kinh doanh dựa trên dữ liệu**: \<bằng cách nào\>
- **Tạo lợi thế cạnh tranh cho sản phẩm**: \<bằng cách nào\>

### Điều kiện tiên quyết

- ① Phạm vi ảnh hưởng: \<vd: Chỉ áp dụng cho web app\>
- ② Đối tượng nghiệp vụ: \<vd: Lead, Account, Contact\>
- ③ \<thêm nếu cần\>

---

## 5. Vấn đề khách hàng cần giải quyết / Giá trị mang lại

Bảng 3 cột × N persona. Bắt buộc có ít nhất 2 persona (end-user + manager). Mỗi pain phải có đúng 1 value đối ứng (mapping 1-1).

| Persona (Vai trò) | Vấn đề của khách hàng (As-Is) | Giải pháp / Giá trị mang lại (To-Be) |
| ----------------- | ----------------------------- | ------------------------------------- |
| \<Persona 1\>     | • \<pain 1\>                  | • \<value 1\>                         |
|                   | • \<pain 2\>                  | • \<value 2\>                         |
|                   | • \<pain 3\>                  | • \<value 3\>                         |
| \<Persona 2\>     | • \<pain 1\>                  | • \<value 1\>                         |
|                   | • \<pain 2\>                  | • \<value 2\>                         |

---

## 6. Kết quả kinh doanh, mục tiêu hoặc chỉ số (KGI / KPI)

| Loại | Chỉ số                                        | Ghi chú              |
| ---- | --------------------------------------------- | -------------------- |
| KGI  | • \<metric 1, vd: Giảm churn rate theo MRR\>  | \<ý nghĩa kinh doanh\> |
|      | • \<metric 2, vd: Tăng NPS\>                  |                      |
| KPI  | • \<metric 1, vd: Tỷ lệ MAU của tính năng\>   | \<cách đo\>           |
|      | • \<metric 2\>                                |                      |
|      | • \<metric 3\>                                |                      |
|      | • \<metric 4\>                                |                      |

**Phân biệt**:
- **KGI** = chỉ số kinh doanh tổng thể (revenue, retention, satisfaction)
- **KPI** = chỉ số đo việc tính năng có được sử dụng đúng cách hay không (MAU, số action, conversion rate)

---

## 7. Khảo sát đối thủ cạnh tranh

Tối thiểu **3 đối thủ**, mỗi đối thủ 1 dòng:

| Tên đối thủ / Dịch vụ | Tổng quan tính năng                               | Đặc điểm UI/UX                   | Cơ hội để sản phẩm của ta vượt trội |
| ---------------------- | ------------------------------------------------- | --------------------------------- | ----------------------------------- |
| \<Đối thủ 1\>          | • \<feature 1\><br>• \<feature 2\>                | • \<UX point 1\><br>• \<UX point 2\> | • \<advantage 1\><br>• \<advantage 2\> |
| \<Đối thủ 2\>          | ...                                               | ...                               | ...                                 |
| \<Đối thủ 3\>          | ...                                               | ...                               | ...                                 |

---

## 8. Use case & Hình dung phương án triển khai

### Use case

| STT | Ngành / Vai trò     | Mô tả use case                                                                   |
| --- | ------------------- | -------------------------------------------------------------------------------- |
| 1   | \<Ngành\> / \<Vai trò\> | \<narrative end-to-end mô tả user làm gì, theo thứ tự thao tác cụ thể. Bắt đầu bằng trigger, kết thúc bằng kết quả mong đợi\> |
| 2   | \<Ngành\> / \<Vai trò\> | \<...\>                                                                          |
| 3   | \<Ngành\> / \<Vai trò\> | \<...\>                                                                          |

### Hình dung phương án triển khai

- **\<Component / Flow 1\>** (FR-X1):
  - \<chi tiết tiếp cận\>
  - \<library / API sử dụng nếu có\>
- **\<Component / Flow 2\>** (SC-X3):
  - \<...\>
- **\<Tích hợp với hệ thống bên ngoài\>**:
  - \<protocol, vd: OAuth 2.0, Webhook...\>

---

## 9. Yêu cầu chức năng (Functional Requirements)

Chia thành các nhóm A, B, C... theo module logic. Mỗi nhóm là một bảng riêng.

### A. \<Tên module 1\>

| ID    | Tên chức năng | Mô tả chức năng (làm gì + khi nào trigger + kết quả) | Ghi chú |
| ----- | ------------- | ---------------------------------------------------- | ------- |
| FR-A1 | \<tên\>       | \<mô tả gói gọn 1–3 câu\>                            | \<constraint, edge case, hoặc `{cần xác nhận: ...}`\> |
| FR-A2 | ...           | ...                                                  | ...     |

### B. \<Tên module 2\>

| ID    | Tên chức năng | Mô tả chức năng | Ghi chú |
| ----- | ------------- | --------------- | ------- |
| FR-B1 | ...           | ...             | ...     |

---

## 10. Yêu cầu màn hình (Screen Requirements)

Đặt link Figma ngay đầu mục (nếu có). Chia bảng theo cùng nhóm A/B/C như mục 9. Mỗi SC phải mapping 1-N với FR ở mục 9.

### A. \<Tên module 1\>

| ID    | Tên màn hình | Mô tả màn hình (layout + thành phần chính + tương tác chính) | Ghi chú |
| ----- | ------------ | ------------------------------------------------------------ | ------- |
| SC-A1 | \<tên screen\> | \<mô tả\>                                                  | \<gợi ý UI: modal / tab / incremental search...\> |
| SC-A2 | ...          | ...                                                          | ...     |

---

## 11. Yêu cầu phi chức năng (Non-functional Requirements)

| Hạng mục         | Yêu cầu |
| ---------------- | ------- |
| Hiệu năng        | • \<response time target\><br>• \<throughput, số user concurrent\><br>• `{cần xác nhận: metric cụ thể}` |
| Bảo mật          | • \<auth: OAuth 2.0 / SAML / SSO...\><br>• \<mã hóa token khi lưu trữ\><br>• \<xử lý khi user disconnect\> |
| Giám sát         | • \<theo dõi API call, error rate, response time\><br>• \<theo dõi queue length, độ trễ\> |
| Backup / Restore | • \<theo policy hiện có hoặc define mới\> |
| Kế hoạch release | • \<khách hàng đối tượng, object đối tượng, schedule\> hoặc `{cần xác nhận: ...}` |

---

## 12. Trade-off / Rủi ro

| STT | Trade-off / Rủi ro | Tác động       | Phân loại xử lý                                | Phương án xử lý |
| --- | ------------------ | -------------- | ---------------------------------------------- | --------------- |
| 1   | \<tên rủi ro\>     | \<mô tả impact\> | Giảm thiểu / Chấp nhận / Tránh / Chuyển giao  | • \<mitigation\> |
| 2   | ...                | ...            | ...                                            | ...             |

**Rủi ro phổ biến cần cân nhắc**: thay đổi API bên thứ ba, ảnh hưởng hiệu năng, toàn vẹn dữ liệu, scope creep, bảo mật/compliance.

---

## 13. Plan / Giá

- **Hình thức cung cấp**: \<Tính năng chuẩn cho mọi plan / Plan cao cấp trở lên / Option có phí\>
- **Định giá**: \<Miễn phí / X.XXX đồng/tháng / Theo usage\>
- **So sánh với giá đối thủ**: \<...\>
- **Chi phí hạ tầng cần tính đến**: \<API fee, storage, bandwidth...\>
- `{cần xác nhận: ...}` nếu chưa quyết

---

## 14. Test case

```
{cần xác nhận: Test case sẽ được liệt kê ở tài liệu riêng}
```

Hoặc đặt link đến công cụ quản lý test case (TestRail, JIRA Xray, Notion...).

---

## 15. Góc nhìn Customer Support

| Vấn đề cần xác định                                             | Câu trả lời từ PM   | Ghi chú (task) |
| ---------------------------------------------------------------- | ------------------- | -------------- |
| Có phải release cho toàn bộ khách hàng không?                   | Toàn bộ / Một phần  |                |
| Có phải tính năng mở mặc định không?                            | Yes / No            |                |
| └ (Nếu No) TechCS có quyền mở cho khách hàng không?             | -                   |                |
| Có cần setup hệ thống ban đầu không?                            | Yes / No            |                |
| └ Chia sẻ tài liệu setup                                        | \<URL nếu Yes\>     |                |
| └ Ai phụ trách setup?                                           | \<tên nếu Yes\>     |                |
| Có chi phí khởi tạo khi bắt đầu sử dụng không?                  | Yes / No            |                |
| Có chi phí hàng tháng không?                                    | Yes / No            |                |
| Có tính phí theo usage không?                                   | Yes / No            |                |
| Có giới hạn theo plan không?                                    | Không / \<chi tiết\> |               |
| Khách hàng cần điều kiện gì để dùng?                            | \<mô tả\>           |                |
| Có hạn chế chức năng nào cần lưu ý?                             | \<vd: Chỉ áp dụng cho một số object\> |     |
| Có release theo phase không?                                    | Yes / No            |                |
| └ Nếu Yes thì lịch ra sao?                                      | \<mô tả\>           |                |
| └ Yêu cầu cho giai đoạn hiện tại đã được cập nhật chưa?         | Yes / No            |                |
| Có cần viết release note không (hiển thị trên login screen)?    | Yes / No            |                |
| Có cần thông báo riêng cho khách hàng cụ thể không?             | Yes / No            |                |
| Có đưa vào tài liệu sales không?                                | Yes / No            |                |
| Có phát press release không?                                    | Yes / No            |                |
| Có tổ chức seminar (giới thiệu bên ngoài) không?                | Yes / No            |                |
| Có làm video training nội bộ không?                             | Yes / No            |                |

---

## 16. Q&A và kết luận

| Câu hỏi     | Trạng thái          | Người đặt câu hỏi | Thảo luận / Câu trả lời | Kết luận     |
| ----------- | ------------------- | ----------------- | ----------------------- | ------------ |
| \<câu hỏi 1\> | Mở / Đã giải quyết | \<tên\>          | \<tóm tắt thảo luận\>   | \<quyết định\> |
| \<câu hỏi 2\> | ...               | ...               | ...                     | ...          |

> Anticipate trước 2–3 câu hỏi obvious mà reviewer chắc chắn sẽ hỏi.

---

## 17. Những việc không làm (Not Doing)

Liệt kê những gì KHÔNG làm trong scope này — **cực kỳ quan trọng để khóa scope**. Tối thiểu 3 items. Đặc biệt liệt kê những thứ stakeholder **dễ nhầm là sẽ có**.

| Việc không làm     | Lý do |
| ------------------- | ----- |
| \<task / feature 1\> | \<lý do: ngoài MVP scope / để phase 2 / không match nhu cầu user...\> |
| \<task / feature 2\> | \<...\> |
| \<task / feature 3\> | \<...\> |

---

## 18. Link tài liệu liên quan

| Tên tài liệu                                          | URL |
| ----------------------------------------------------- | --- |
| Thư mục dự án                                         |     |
| Tài liệu thảo luận phát triển / Danh sách hạng mục dev |     |
| Tài liệu thảo luận yêu cầu                            |     |
| PRD liên quan của sản phẩm                            |     |
| Thiết kế Figma                                        |     |
| \<Bổ sung theo nhu cầu\>                              |     |

---

## Checklist tự kiểm (Claude phải verify trước khi output)

- [ ] Đủ 18 mục chính, không thiếu mục nào
- [ ] Mục 3 (Tóm tắt) dùng đúng template "For / Who / Our Product / That / Unlike / Our Product"
- [ ] Mục 5 (Vấn đề & Giá trị) có **≥ 2 persona**, mỗi pain đều có value đối ứng 1-1
- [ ] Mục 6 (KGI / KPI) có ít nhất 2 KGI và 3 KPI **đo được**
- [ ] Mục 7 (Đối thủ) có ≥ 3 đối thủ
- [ ] Mục 8 (Use case) có ≥ 3 use case kèm narrative cụ thể
- [ ] Mục 9 (FR) có **ID đầy đủ** (FR-A1, FR-A2...) chia thành ≥ 2 nhóm module
- [ ] Mục 10 (SC) có mapping rõ ràng với FR ở mục 9
- [ ] Mục 12 (Rủi ro) có ≥ 3 risk với phân loại xử lý rõ ràng
- [ ] Mục 15 (CS) fill đủ **TẤT CẢ** các dòng checklist
- [ ] Mục 17 (Không làm) có ≥ 3 items
- [ ] Mọi open question được đánh dấu rõ bằng `{cần xác nhận: ...}`
- [ ] Không còn placeholder kiểu `<TODO>` hoặc `[lorem ipsum]` còn sót lại

---

## Lưu ý sử dụng theo context

- **Proposal cho client (external)**: Bỏ mục 1, 2, 15, 16 — đây là phần nội bộ, không nên show ra ngoài.
- **RFP response**: Tập trung mạnh vào mục 5, 7, 8, 11.
- **Sales pitch**: Chỉ cần mục 3, 5, 7, 8 — đóng gói thành executive summary 1–2 trang.
- **Review nội bộ**: Stakeholder thường focus vào mục 6, 12, 15, 17 — chuẩn bị kỹ phần này.
