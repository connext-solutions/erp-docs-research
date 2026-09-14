---
description: "Entry point duy nhất cho R&D một nghiệp vụ/module mới: lấy insight, so sánh hướng, ghi quyết định PO, thiết kế module và bàn giao cho BA viết BRD/SRS."
---

# R&D một nghiệp vụ hoặc module mới

## Mục tiêu

Điều phối một chuỗi liền mạch:

```text
Yêu cầu PO → Evidence → Finding/Gap → Option → PO Decision
→ Module Capability → BRD/SRS Handoff
```

Command sở hữu thứ tự và checkpoint. Skill sở hữu kỹ thuật phân tích. Module Research
Blueprint sở hữu kết quả cuối và Decision Register.

## Đầu vào tối thiểu

- Tên nghiệp vụ/module và vấn đề cần nghiên cứu.
- Nhóm người dùng hoặc bối cảnh doanh nghiệp đã biết.
- Repository/tài liệu nội bộ cần đối chiếu, nếu có.
- Đối thủ, nguồn web hoặc nhóm pháp lý cần khảo sát, nếu PO đã chỉ định.

Nếu thiếu dữ kiện không làm đổi scope, ghi `[Cần xác nhận]` rồi tiếp tục. Chỉ dừng hỏi PO khi
thiếu dữ kiện có thể làm thay đổi actor, boundary, workflow, dữ liệu, quyết định hoặc MVP.

## Giai đoạn 0 — Mở hồ sơ module

1. Tìm `output/modules/{module-slug}/README.md`.
2. Nếu chưa có, tạo từ `modules/template/template-module-research-blueprint.md`.
3. Không tạo blueprint thứ hai cho cùng module.
4. Ghi trạng thái `Đang nghiên cứu` và phạm vi research đã thống nhất.
5. Tìm output lịch sử theo tên file, nội dung và link; dùng link thay vì sao chép.

## Giai đoạn 1 — Lấy insight và bằng chứng

1. Chạy `business-research` cho nguồn web, pháp lý và hiện trạng nội bộ.
2. Khi cần xem sản phẩm đối thủ đã đăng nhập, chạy `competitor-research` ở chế độ read-only.
3. Gán `EV-{MODULE}-NNN` cho từng evidence có thể dùng để ra quyết định.
4. Tách rõ:
   - `[Nguồn]`: tài liệu, URL, màn hình hoặc xác nhận gốc;
   - `[Quan sát]`: điều thấy trực tiếp;
   - `[Finding]`: kết luận tổng hợp từ một hay nhiều quan sát;
   - `[Suy luận]`: cách hiểu chưa được xác nhận.
5. Cập nhật Evidence Index và phần “Insight chính” của blueprint bằng tóm tắt; không chép
   nguyên research.

Checkpoint 1: trình PO các finding có khả năng thay đổi boundary hoặc phạm vi nghiên cứu.

## Giai đoạn 2 — So sánh và PO xác nhận hướng đi

1. Từ mỗi gap hoặc câu hỏi kiến trúc có ảnh hưởng lớn, chạy skill `rnd`.
2. Chỉ tạo option khi có ít nhất hai hướng thực sự khác nhau. Không tạo phương án giả để đủ số.
3. Dùng cùng tiêu chí cho mọi phương án: giá trị người dùng, phù hợp quy trình, dependency,
   tuân thủ, khả năng truy vết, độ phức tạp vận hành và khả năng mở rộng.
4. Ghi recommendation với nhãn `[Đề xuất]`; chưa coi đó là quyết định.
5. Hỏi PO theo nhóm tối đa 3–4 quyết định có liên quan.
6. Ngay sau khi PO trả lời, cập nhật Decision Register trong blueprint:
   - ID `DEC-{MODULE}-NNN`;
   - loại quyết định;
   - nội dung đã chốt;
   - người quyết định và ngày;
   - evidence/finding làm căn cứ;
   - phương án đã loại;
   - capability/artifact bị ảnh hưởng;
   - quyết định bị thay thế, nếu có.

Checkpoint 2: PO xác nhận các quyết định chặn module design. Không giữ quyết định chỉ trong
hội thoại hoặc option note.

## Giai đoạn 3 — Diễn giải khái quát nghiệp vụ/module

Chạy `module-design` và hoàn thiện blueprint theo thứ tự:

1. Vì sao module cần tồn tại và phục vụ ai.
2. Module bắt đầu/kết thúc ở đâu và không làm gì.
3. Actor phối hợp với nhau thế nào.
4. Luồng AS-IS và TO-BE end-to-end ở mức người dùng nhìn thấy.
5. Người dùng cần chuẩn bị/cấu hình những nhóm gì.
6. Module nhận thông tin gì và tạo ra kết quả gì.
7. Các capability chính và vai trò của từng capability trong luồng.
8. Các tình huống quan trọng cần BA nghiên cứu tiếp.
9. MVP/pilot/later theo giá trị nghiệp vụ hoàn chỉnh.
10. Quyết định, rủi ro và câu hỏi còn mở.

Không mô tả công thức, field, business rule chi tiết, FR, AC, API, database schema,
validation hoặc layout màn hình. Nếu một chi tiết chỉ cần khi viết SRS, đưa nó vào “Điểm BA
cần làm rõ”, không giải quyết trong blueprint.

Checkpoint 3: PO duyệt narrative, boundary, capability và MVP. Phần chưa duyệt giữ đúng nhãn
`[Đề xuất]` hoặc `[Cần xác nhận]`.

## Giai đoạn 4 — Bàn giao cho BA

1. Tạo bảng traceability:

   `EV → FN/GAP → DEC → CAP → HND`.

2. Tạo danh sách breakdown gợi ý cho BA gồm đúng một BRD cấp module, các nhóm feature/SRS dự
   kiến và câu hỏi phải làm rõ trước khi viết. Không đặt trước FR, RULE hoặc cấu trúc SRS.
3. Không tạo delivery plan theo component trong repo này.
4. Chuyển trạng thái blueprint thành `Sẵn sàng viết BRD` chỉ khi không còn câu hỏi mở làm đổi
   module boundary hoặc MVP.

## Điều kiện hoàn tất

- Một người mới trả lời được vấn đề, actor, workflow, configuration, data, capability,
  decision, open question và MVP từ phần đọc nhanh trong 10 phút.
- Decision Register là nơi duy nhất sở hữu quyết định PO.
- Mỗi capability có mục đích, actor, vị trí trong luồng và kết quả chính.
- Mỗi recommendation truy ngược được evidence.
- Handoff có một BRD cấp module và SRS theo feature/capability.
- Link nội bộ tồn tại; ID không trùng; Mermaid parse được.
- Evidence lịch sử không bị xóa hoặc viết lại chỉ để phù hợp narrative mới.
