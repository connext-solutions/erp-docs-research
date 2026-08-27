# Product Roadmap Q{N} {YYYY}

---

## Thông tin tài liệu

| Trường | Nội dung |
|--------|---------|
| Người lập | [Tên PO / PM] |
| Ngày lập | [DD/MM/YYYY] |
| Cập nhật lần cuối | [DD/MM/YYYY] |
| Version | v1.0 |
| Status | Draft / In Review / Approved |
| Audience | [Internal / Client / BOD] |

---

## Tổng quan mục tiêu quý

> Mô tả ngắn gọn (3–5 câu) về định hướng chiến lược và ưu tiên của quý này.

**Chủ đề chính (Theme):** [VD: Hoàn thiện nền tảng HRM — ổn định vận hành trước khi mở rộng module mới]

**Mục tiêu quý:**
- [ ] **Mục tiêu 1**: [VD: Hoàn thành toàn bộ module Hợp đồng lao động và nghiệm thu với khách hàng]
- [ ] **Mục tiêu 2**: [VD: Ra mắt tính năng Quản lý nghỉ phép — hỗ trợ ít nhất 3 khách hàng dùng thử]
- [ ] **Mục tiêu 3**: [VD: Đảm bảo hệ thống hoạt động ổn định — không có sự cố nghiêm trọng trong 30 ngày]

---

## Timeline theo tháng

### Tháng {N} — [Tên tháng, VD: Tháng 1 / January]

**Theme tháng:** [VD: Hoàn thiện & nghiệm thu HRM Core]

| # | Feature / Deliverable | Module | Priority | Status | Ghi chú |
|---|----------------------|--------|----------|--------|---------|
| 1 | [VD: Quản lý hợp đồng lao động] | HRM | Must | In Progress | [VD: Đang hoàn thiện màn hình ký hợp đồng] |
| 2 | [VD: Phê duyệt đơn nghỉ phép] | HRM | Must | Planned | — |
| 3 | [VD: Báo cáo chấm công theo tháng] | HRM | Should | Planned | — |
| 4 | [VD: Cấu hình lịch nghỉ lễ] | HRM | Could | Backlog | [VD: Phụ thuộc vào feature phê duyệt nghỉ phép] |

---

### Tháng {N+1} — [Tên tháng]

**Theme tháng:** [VD: Mở rộng — Ra mắt module Quản lý sản xuất cơ bản]

| # | Feature / Deliverable | Module | Priority | Status | Ghi chú |
|---|----------------------|--------|----------|--------|---------|
| 1 | [VD: Quản lý quy trình sản xuất] | MES | Must | Planned | — |
| 2 | [VD: Theo dõi đơn hàng sản xuất] | MES | Must | Planned | — |
| 3 | [VD: Dashboard tiến độ sản xuất] | MES | Should | Planned | [VD: Cần dữ liệu từ feature Đơn hàng sản xuất] |
| 4 | [VD: Cải tiến màn hình Hồ sơ nhân viên theo phản hồi khách hàng] | HRM | Should | Backlog | — |

---

### Tháng {N+2} — [Tên tháng]

**Theme tháng:** [VD: Ổn định & Chuẩn bị release Q{N+1}]

| # | Feature / Deliverable | Module | Priority | Status | Ghi chú |
|---|----------------------|--------|----------|--------|---------|
| 1 | [VD: Kiểm thử tổng thể toàn hệ thống] | All | Must | Planned | — |
| 2 | [VD: Tài liệu hướng dẫn sử dụng cho khách hàng] | All | Must | Planned | — |
| 3 | [VD: Demo & nghiệm thu với [Tên khách hàng]] | HRM + MES | Must | Planned | — |
| 4 | [VD: Lập kế hoạch Q{N+1}] | — | Should | Planned | — |

---

## Priority Legend

| Nhãn | Ý nghĩa |
|------|---------|
| **Must** | Bắt buộc hoàn thành trong quý — ảnh hưởng đến cam kết với khách hàng hoặc deadline cứng |
| **Should** | Quan trọng, nên hoàn thành — có thể điều chỉnh nếu có rủi ro phát sinh |
| **Could** | Mong muốn có — chỉ làm nếu còn nguồn lực sau khi hoàn thành Must + Should |

## Status Legend

| Nhãn | Ý nghĩa |
|------|---------|
| Done | Đã hoàn thành và nghiệm thu |
| In Progress | Đang phát triển |
| Planned | Đã lên kế hoạch, chưa bắt đầu |
| Backlog | Ghi nhận nhưng chưa xếp lịch cụ thể |
| Blocked | Đang bị chặn — xem phần Dependencies & Rủi ro |

---

## Dependencies & Rủi ro

| # | Nội dung | Loại | Ảnh hưởng | Hướng xử lý |
|---|----------|------|-----------|-------------|
| 1 | [VD: Feature Phê duyệt nghỉ phép phụ thuộc vào tính năng Quản lý lịch nghỉ lễ — cần hoàn thành trước] | Dependency | Tháng {N+1} | [VD: Đẩy Lịch nghỉ lễ lên ưu tiên Tháng {N}] |
| 2 | [VD: Khách hàng [Tên] chưa cung cấp dữ liệu thực tế để kiểm thử] | Rủi ro | Tháng {N+2} | [VD: Đặt deadline cung cấp dữ liệu trước 15/{N+1}] |
| 3 | [VD: Nhân sự dev có thể thay đổi trong tháng {N+1}] | Rủi ro | Toàn quý | [VD: Chuẩn bị tài liệu onboarding kỹ thuật] |

---

## Ghi chú & Assumptions

### Assumptions (Giả định)

- [VD: Khách hàng sẽ phản hồi UAT trong vòng 5 ngày làm việc sau khi nhận bản demo]
- [VD: Team có đủ 4 developer trong suốt quý, không tính đến nghỉ phép dài hạn]
- [VD: Môi trường production được thiết lập xong trước ngày 15/{tháng đầu quý}]

### Ghi chú bổ sung

- [VD: Roadmap sẽ được review lại vào cuối mỗi sprint — thay đổi nếu có]
- [VD: Mọi thay đổi ảnh hưởng đến cam kết Must cần thông báo cho khách hàng trước ít nhất 1 tuần]
- [VD: Danh sách backlog đầy đủ xem tại Jira: [link]]

---

> **Cập nhật lần cuối bởi:** [Tên] — [DD/MM/YYYY]
> **Review tiếp theo:** [DD/MM/YYYY — hoặc "Cuối Sprint {N}"]
