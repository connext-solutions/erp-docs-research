---
name: competitor-research
description: "Dùng để khảo sát read-only một module trong hệ thống đối thủ đã đăng nhập và tạo evidence về actor, cấu hình, dữ liệu, workflow, trạng thái và đầu ra. Không dùng để chốt hướng Connext."
---

# Nghiên cứu hệ thống đối thủ

## Trách nhiệm

Ghi lại những gì thực sự quan sát được trong sản phẩm đối thủ và cách các phần nối với nhau.
Output là evidence cho bước R&D, không phải proposal hay quyết định sản phẩm.

## Khi dùng

- Có quyền truy cập hợp lệ vào demo/tài khoản đối thủ.
- Cần hiểu màn hình, trường, trạng thái, cấu hình, data flow hoặc workflow thực tế.
- Tài liệu marketing/public không đủ để trả lời câu hỏi nghiệp vụ.

## Khi không dùng

- Chỉ cần tra tài liệu công khai → `business-research`.
- Cần so sánh và chọn hướng → `rnd`.
- Cần thiết kế module Connext → `module-design`.

## Quy tắc an toàn bắt buộc

1. Chỉ đọc. Không bấm Lưu, Gửi, Xóa, Đồng ý, Phê duyệt, Từ chối, Import hoặc hành động làm
   thay đổi dữ liệu.
2. Có thể mở form/popup/tab để đọc. Đóng bằng Hủy, X hoặc Escape.
3. Nếu hệ thống hỏi có lưu thay đổi hay không, luôn chọn “Không lưu”.
4. Không nhập dữ liệu thật, không tải lên file và không hoàn tất wizard.
5. Không ghi credential, dữ liệu cá nhân hoặc thông tin nhạy cảm vào report.
6. Nếu không quan sát được, ghi rõ “chưa quan sát được”; không suy đoán UI hoặc logic ẩn.

## Phạm vi khảo sát

Với mỗi vùng nghiệp vụ, ghi tối thiểu:

- mục tiêu và actor;
- entry point/menu;
- configuration cần có;
- bảng/form và trường quan trọng;
- trạng thái và hành động;
- input/output;
- điểm nối sang vùng khác;
- happy path và ngoại lệ quan sát được;
- giới hạn quan sát.

## Cách tổ chức output

Mặc định một file cho một đối thủ × một module:

`output/modules/{module-slug}/evidence/competitor-{competitor}-{YYYY-MM-DD}.md`

Chỉ tách báo cáo submodule khi có ít nhất bốn vùng độc lập hoặc file chính vượt mức dễ đọc.
Khi tách, file competitor chính bắt buộc có executive synthesis, index và reading order.

Sơ đồ có thể đặt inline trong evidence nếu chỉ dùng một lần. Chỉ tạo file `.mmd` riêng khi sơ
đồ cần tái sử dụng hoặc quá lớn; không sửa sidebar hay cấu hình site.

## Cấu trúc report

1. Mục tiêu, phạm vi và thời điểm khảo sát.
2. Bản đồ module/submodule.
3. Workflow end-to-end quan sát được.
4. Configuration, dữ liệu, trạng thái và đầu ra theo khu vực.
5. Evidence Index `EV-{MODULE}-NNN`.
6. Findings và điểm chưa quan sát được.
7. Link về Module Research Blueprint.

Không tạo các mục “Dùng lại”, “Cải tiến”, “Bỏ qua” trong evidence. Những nội dung đó thuộc
`rnd` và chỉ trở thành product direction sau khi PO xác nhận.

## Điều kiện hoàn tất

- Demo giữ nguyên trạng thái ban đầu.
- Observation và inference được tách rõ.
- Mỗi finding có Evidence ID.
- Không có product decision trong competitor report.
- Người đọc hiểu được các submodule nối với nhau mà không phải tự ghép nhiều file không có index.
