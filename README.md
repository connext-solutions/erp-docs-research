# erp-docs-research

Repo chứa **tài liệu nghiên cứu và sản phẩm PO/client** của Connext ERP, tách ra từ
`erp-docs` — repo đó chỉ giữ tài liệu nghiệp vụ (BRD/SRS/LOGIC/OVERVIEW/PERSONA/CHANGELOG).

## Cấu trúc

| Thư mục | Nội dung |
|---|---|
| `output/rnd/` | Báo cáo R&D nội bộ (so sánh phương án, gap analysis, audit) + `diagrams/` đi kèm |
| `output/proposals/` | Proposal tính năng gửi khách hàng và bản khả thi |
| `.claude/commands/` | Các command PO: nghiên cứu, proposal, báo cáo, roadmap, biên bản họp… |
| `.claude/skills/` | Các skill nghiên cứu: khảo sát đối thủ, R&D, product insight, cắt lát tính năng, viết báo cáo |
| `.claude/rules/client/` | Chuẩn ngôn ngữ và đối tượng đọc cho mọi file dưới `output/` |
| `modules/template/` | Template của các sản phẩm trên |

Cấu trúc thư mục giữ nguyên như khi còn nằm trong `erp-docs` để đường dẫn nội bộ trong
toolkit tiếp tục hoạt động; danh sách artifact tra trực tiếp trong từng thư mục theo
`description` ở frontmatter, không duy trì bảng liệt kê hay số lượng.

## Lưu ý

- Các file được chuyển nguyên trạng từ HEAD của `erp-docs` (trước đợt Việt hóa toolkit trên
  branch `refactor/srs-work-schedule`); một số file vì vậy còn ở bản tiếng Anh hoặc còn nhắc
  tới đường dẫn/quy ước của `erp-docs`.
- Tài liệu nghiệp vụ trong `erp-docs` khi dẫn nguồn nghiên cứu chỉ ghi chú tên báo cáo kèm
  "lưu tại repo nghiên cứu, ngoài erp-docs" — không link chéo giữa hai repo.
