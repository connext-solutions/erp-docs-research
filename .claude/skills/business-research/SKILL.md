---
name: business-research
description: "Dùng để lấy insight và bằng chứng cho một nghiệp vụ/module mới từ nguồn web, pháp lý hoặc tài liệu nội bộ trước khi so sánh phương án. Không dùng để chốt product direction."
---

# Nghiên cứu nghiệp vụ

## Trách nhiệm

Thu thập, kiểm tra và tổng hợp bằng chứng đủ để hình thành finding/gap. Skill không thiết kế
module, không khuyến nghị scope và không ghi quyết định PO.

## Khi dùng

- Cần hiểu quy trình nghiệp vụ, best practice hoặc thuật ngữ ngành.
- Cần tra cứu yêu cầu pháp lý hoặc tham số có hiệu lực.
- Cần rà BRD/SRS/persona hiện có để biết Connext đã có gì.
- Cần xác định pain point, actor, input/output hoặc dependency trước khi thiết kế.

## Khi không dùng

- Cần khảo sát trực tiếp một demo đối thủ đã đăng nhập → `competitor-research`.
- Đã có evidence và cần chọn giữa các hướng → `rnd`.
- Hướng đã chốt và cần dựng blueprint → `module-design`.

## Phương pháp

1. Xác định câu hỏi research và phạm vi không nghiên cứu.
2. Kiểm tra artifact hiện có trước khi tạo file mới; không tạo báo cáo trùng.
3. Thu thập nguồn phù hợp:
   - nguồn nghiệp vụ nội bộ;
   - nguồn pháp lý/chính thống;
   - tài liệu sản phẩm hoặc tài liệu kỹ thuật của nhà cung cấp;
   - nguồn thứ cấp chỉ để bổ trợ.
4. Với thông tin có thể thay đổi theo thời gian, ghi ngày hiệu lực/ngày kiểm tra.
5. Tách từng đơn vị thông tin thành Source → Observation → Finding.
6. Gắn ID `EV-{MODULE}-NNN`; một evidence có thể hỗ trợ nhiều finding.
7. Ghi giới hạn nghiên cứu và điểm chưa xác minh.

## Phân loại bắt buộc

- `[Nguồn]`: nguồn gốc và vị trí cụ thể.
- `[Quan sát]`: dữ kiện thấy hoặc đọc trực tiếp.
- `[Finding]`: kết luận có thể truy về observation.
- `[Suy luận]`: diễn giải hợp lý nhưng chưa được xác nhận.
- `[Cần xác nhận]`: thiếu dữ kiện quan trọng.

Không dùng `[Đề xuất]` hoặc `[Quyết định PO]` trong evidence report.

## Output

Mặc định lưu tại:

`output/modules/{module-slug}/evidence/{type}-{topic}-{YYYY-MM-DD}.md`

Outline:

1. Mục tiêu và phạm vi.
2. Câu hỏi research.
3. Nguồn và mức xác minh.
4. Observations theo Evidence ID.
5. Findings.
6. Giới hạn và điểm chưa xác minh.
7. Liên kết tới blueprint.

Chỉ đưa vào blueprint bản tóm tắt finding và Evidence ID, không sao chép toàn bộ nội dung.

## Điều kiện hoàn tất

- Mọi finding dẫn được tới ít nhất một Evidence ID.
- Fact có tính thời điểm ghi ngày hiệu lực hoặc ngày kiểm tra.
- Không trộn cách đối thủ làm với hướng Connext sẽ làm.
- Không có product recommendation hoặc decision chưa được PO xác nhận.
