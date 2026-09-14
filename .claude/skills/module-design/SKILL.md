---
name: module-design
description: "Dùng sau khi có insight và các hướng chính đã được PO xác nhận để diễn giải một module ở mức nghiệp vụ khái quát, giúp mọi người hiểu luồng chung và giúp BA biết cần breakdown những feature nào."
---

# Diễn giải nghiệp vụ và module

## Trách nhiệm

Chuyển evidence và quyết định PO thành một câu chuyện module liền mạch, dễ đọc. Người chưa biết
module phải hiểu được vì sao cần module, ai dùng, luồng chính diễn ra thế nào, module gồm những
phần nào và BA cần nghiên cứu sâu thêm ở đâu.

Blueprint không phải bản thiết kế chi tiết, data contract hay SRS sơ bộ.

## Điều kiện bắt đầu

- Có `output/modules/{module-slug}/README.md`.
- Decision Register đã có các quyết định chặn về actor, boundary, workflow và MVP; điểm chưa
  chốt còn lại được đánh dấu rõ.
- Evidence có ID và link.

## Quy trình thiết kế

### 1. Narrative và boundary

- Viết “Module trong 10 phút”: vấn đề, actor, điểm bắt đầu, điểm kết thúc, giá trị và MVP.
- Nêu rõ module sở hữu gì, chỉ đọc gì và bàn giao gì cho module khác.
- Vẽ context map.

### 2. Actor và phối hợp

- Với mỗi actor: mục tiêu, việc chính trong luồng và điểm bàn giao cho actor tiếp theo.
- Chỉ mô tả quyền/boundary khi cần để tránh hiểu sai trách nhiệm.

### 3. Workflow end-to-end

- Mô tả AS-IS đủ để thấy pain point.
- Mô tả TO-BE từ configuration ban đầu đến vận hành, approval, output và xử lý sau kỳ.
- Dùng swimlane khi có từ hai actor trở lên.
- Tách happy path, exception và post-period correction.

### 4. Chuẩn bị, input và output

- Gom cấu hình theo nhóm người dùng phải chuẩn bị trước khi vận hành; không liệt kê field.
- Nêu các nhóm input module nhận, nơi nhận và các output chính; không mô tả data contract.

### 5. Capability map

- Gán `CAP-{MODULE}-NNN`.
- Mỗi capability chỉ cần trả lời: dùng để làm gì, ai dùng, nằm ở đâu trong luồng và tạo kết
  quả gì.
- Capability là kết quả người dùng/hệ thống cần đạt, không phải tên một file hoặc layer kỹ thuật.

### 6. Tình huống cần chú ý

- Có một happy path xuyên suốt.
- Liệt kê ngoại lệ quan trọng để BA tiếp tục discovery; chưa thiết kế cách xử lý chi tiết.
- Chỉ vẽ lifecycle khi không có sơ đồ đó thì người đọc dễ hiểu sai luồng.

### 7. Scope và phasing

- MVP phải tạo ra một outcome end-to-end kiểm chứng được.
- Không gọi một tập cấu hình hoặc một nhóm document là MVP nếu người dùng chưa hoàn tất được
  nghiệp vụ chính.
- Tách Pilot/Later theo value, dependency và risk.

### 8. Handoff cho BA

- Một module có đúng một BRD.
- Nêu các nhóm feature BA có thể breakdown từ từng capability.
- Đề xuất SRS theo hành trình/người dùng, không theo bảng dữ liệu hoặc component kỹ thuật.
- Không đặt trước Business Requirement, FR, RULE, màn hình hoặc LOGIC.
- Ghi câu hỏi nào BA phải trả lời trước khi viết từng nhóm feature.

## Giới hạn độ chi tiết

- Phần đọc nhanh tối đa khoảng ba màn hình.
- Một capability tối đa 3–5 dòng hoặc một hàng bảng.
- Không chép field, công thức, rule, API, validation hoặc UI từ SRS.
- Không chép nguyên văn research; chỉ tóm tắt và dẫn ID.
- Dùng appendix/link khi detail không cần cho việc hiểu hoặc quyết định module.

## Điều kiện hoàn tất

- Pass bài kiểm tra 10 phút trong template.
- Decision Register không có hai dòng cùng sở hữu một quyết định đang hiệu lực.
- Mỗi capability có mục đích, actor, vị trí trong luồng và feature breakdown gợi ý.
- Open Question không được trình bày như decision.
- Blueprint có trạng thái `Sẵn sàng viết BRD` chỉ khi không còn câu hỏi làm đổi boundary/MVP.
