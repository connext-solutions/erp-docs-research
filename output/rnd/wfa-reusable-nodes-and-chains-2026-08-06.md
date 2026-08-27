# R&D — Tái sử dụng node và chuỗi node trong WFA (saved nodes & chains)

## 1. Thông tin nghiên cứu

| Trường | Nội dung |
|---|---|
| **Ngày** | 06/08/2026 |
| **Người nghiên cứu** | BA — Connext Solutions |
| **Bài toán** | Cho `quản trị viên quy trình` lưu một node đã cấu hình, hoặc một chuỗi node đã nối, thành mục dùng lại trong palette — kéo vào workflow bất kỳ là dùng được; kèm CRUD danh mục palette tự tạo (3 nhóm gốc khoá). |
| **Trạng thái** | Chờ PO chốt phương án — chưa viết docs |

## 2. Tóm tắt (Executive Summary)

- Hiện mỗi lần dựng workflow, quản trị viên phải cấu hình lại từ đầu những node giống hệt nhau giữa các workflow — ví dụ cụm 3 node Truy vấn của luồng `nghỉ phép` (Kiểm tra hiện trạng · Lấy ca trong khoảng nghỉ · Đếm đơn chồng lấn) sẽ lặp lại gần nguyên xi ở luồng `sửa công` và `tăng ca`.
- Nghiên cứu 3 phương án: **(A)** lưu node đơn — copy khi kéo vào; **(B)** lưu cả node đơn lẫn chuỗi node — copy khi kéo vào; **(C)** component chia sẻ dạng tham chiếu sống (sửa một nơi, áp mọi workflow).
- **Đề xuất: phương án B** — copy-on-insert cho cả node và chuỗi. Đơn giản nhất về vòng đời (sửa/xoá mục đã lưu không ảnh hưởng workflow đã dùng), khớp trọn với các luật nền hiện có (mã bước tự cấp, tên bước duy nhất, data registry cấp theo workflow), và giải đúng ví dụ PO nêu. Phương án C hoãn — bài toán version xuyên workflow quá đắt cho bản đầu.
- Danh mục palette: 3 nhóm gốc (dữ liệu · điều kiện · con người) khoá cứng; danh mục tự tạo CRUD tự do trong phạm vi công ty.
- Đề xuất chỗ đặt trong doc set: SRS mới `SRS.ERP.WFA.006-Reusable-Nodes` own toàn bộ nghiệp vụ lưu/quản lý; WFA.002 chỉ thêm FR mở rộng palette + menu "Lưu thành mục dùng lại".

## 3. Bối cảnh & Bài toán

**Hiện trạng.** Palette của builder bày đúng 8 loại node nghiệp vụ + khu Trigger, gom 3 nhóm (dữ liệu · điều kiện · con người) — xem [[WFA.002] Workflow Builder](../../modules/WFA/SRS.ERP.WFA.002-Workflow-Builder.md). Kéo một loại node vào canvas là nhận một node **trắng**: hệ thống tự cấp `mã bước`, còn toàn bộ cấu hình (nguồn dữ liệu, tham số, biểu thức, người duyệt…) phải điền tay từng lần. Cấp tái sử dụng duy nhất đang có là **bộ workflow mẫu cấp công ty** ([FR-WFA.001-07](../../modules/WFA/SRS.ERP.WFA.001-Workflow-Catalog-And-Publishing.md#fr-wfa-001-07)) — tái sử dụng cả workflow, không tái sử dụng được từng mảnh.

**Cái giá của việc thiếu.** Ba workflow đơn từ seed dùng chung các mô-típ truy vấn rất giống nhau (tra ca làm việc, tra bản ghi `chấm công`, đếm đơn chồng lấn — so sánh cột "Các node chính" trong danh mục mẫu của FR-WFA.001-08). Mỗi công ty tự dựng thêm workflow riêng sẽ lặp lại các cụm này; cấu hình tay từng lần vừa tốn công vừa dễ lệch nhau giữa các workflow (cùng một phép "đếm đơn chồng lấn" mà mỗi nơi gán tham số một kiểu).

**Ràng buộc phải tôn trọng (luật nền hiện có):**
- `mã bước` do hệ thống tự cấp khi thả node vào canvas ([FR-WFA.002-02](../../modules/WFA/SRS.ERP.WFA.002-Workflow-Builder.md#fr-wfa-002-02)); biến lưu dạng `{{buoc_X.truong_Y}}` nhưng người dùng chọn theo `tên bước` + output name ([RULE-WFA.L000-13](../../modules/WFA/nodes/LOGIC.ERP.WFA.000-Nodes-Overview.md#rule-wfa-l000-13)).
- `tên bước` duy nhất trong một workflow ([RULE-WFA.L000-12](../../modules/WFA/nodes/LOGIC.ERP.WFA.000-Nodes-Overview.md#rule-wfa-l000-12)).
- Nguồn dữ liệu phải được **cấp cho từng workflow** qua data registry ([FR-WFA.004-07](../../modules/WFA/SRS.ERP.WFA.004-Triggers-And-Data-Registry.md#fr-wfa-004-07)); node trỏ nguồn chưa cấp thì validate chặn ban hành.
- Kết quả validate gắn vấn đề với đúng một node/edge ([RULE-WFA.002-26](../../modules/WFA/SRS.ERP.WFA.002-Workflow-Builder.md#fr-wfa-002-07)).

**Tiêu chí thành công:** kéo mục đã lưu từ palette vào canvas là chạy tiếp được ngay (chỉ sửa phần đặc thù); không phá bất kỳ luật nền nào; vòng đời mục đã lưu không tạo bài toán bảo trì mới (sửa mẫu không âm thầm đổi workflow đang chạy).

## 4. Nguồn tham khảo

- [[WFA.001] Workflow Catalog And Publishing](../../modules/WFA/SRS.ERP.WFA.001-Workflow-Catalog-And-Publishing.md) — FR-08 bộ workflow mẫu (tiền lệ tái sử dụng cấp workflow, cờ `is_seeded`).
- [[WFA.002] Workflow Builder](../../modules/WFA/SRS.ERP.WFA.002-Workflow-Builder.md) — palette, FR-02 thả node + tự cấp mã bước, FR-06 chọn biến, FR-07 validate.
- [[WFA.004] Triggers And Data Registry](../../modules/WFA/SRS.ERP.WFA.004-Triggers-And-Data-Registry.md) — FR-07 cấp nguồn theo workflow; 9 nguồn bản đầu.
- [[WFA.L000] Nodes Overview](../../modules/WFA/nodes/LOGIC.ERP.WFA.000-Nodes-Overview.md) — RULE-12 tên bước duy nhất, RULE-13 chọn biến theo tên.
- [[WFA.L010] Sample Flow Leave Request](../../modules/WFA/nodes/LOGIC.ERP.WFA.010-Sample-Flow-Leave-Request.md) — cụm 3 node Truy vấn (buoc_1 · buoc_2 · buoc_3) chính là ví dụ PO nêu.
- Tiền lệ ngành *[Giả định — kiến thức nền, chưa khảo sát lại]*: n8n có template/sub-workflow (Execute Workflow node — dạng tham chiếu) và cộng đồng dùng copy-paste node JSON (dạng copy); Camunda có Call Activity (tham chiếu process khác); Zapier không có reuse cấp step, chỉ copy Zap. Điểm chung: **dạng copy phổ biến và ít rủi ro hơn dạng tham chiếu**; tham chiếu sống chỉ xuất hiện ở công cụ hướng kỹ sư.

## 5. Các phương án (Options Analysis)

### Phương án A — "Saved node": lưu node đơn, copy khi kéo vào

**Mô tả.** Trên canvas, menu ngữ cảnh của một node đã cấu hình có "Lưu thành mục dùng lại" → đặt tên hiển thị (vd "Truy vấn số ngày phép của nhân sự") + chọn danh mục → mục xuất hiện trong palette (nhóm danh mục tự tạo). Kéo vào workflow bất kỳ → hệ thống tạo **bản sao độc lập**: `mã bước` cấp mới, toàn bộ cấu hình giữ nguyên, `tên bước` giữ nguyên (tự thêm hậu tố nếu trùng).

**Ưu:** đơn giản nhất; không đụng luật nền nào; sửa/xoá mục đã lưu không ảnh hưởng workflow đã dùng.
**Nhược:** không giải được nửa còn lại của yêu cầu — cụm nhiều node + edge (ví dụ của PO là chuỗi 3 node).
**Effort:** S–M. **Fit:** Trung bình — thiếu một nửa yêu cầu.

### Phương án B — "Saved node + saved chain": lưu cả node đơn lẫn chuỗi node, copy khi kéo vào  ⭐ đề xuất

**Mô tả.** Như A, cộng thêm: chọn ≥2 node trên canvas (cùng các edge nối **giữa chúng**) → "Lưu thành mục dùng lại" → mục dạng **chuỗi**. Kéo chuỗi vào canvas → hệ thống **bung thành các node rời** (không phải một siêu-node): mỗi node nhận `mã bước` mới, edge nội bộ chuỗi được nối lại y nguyên.

**Cách hoạt động — 4 luật bung chuỗi phải chốt:**
1. **Re-map biến nội bộ:** tham chiếu `{{buoc_X.…}}` giữa các node **trong chuỗi** được ghi lại theo map mã-bước-cũ→mới lúc bung — người dùng không phải nối lại tay.
2. **Tham chiếu ra ngoài chuỗi** (node trong chuỗi trỏ biến của node không thuộc chuỗi, kể cả `{{khoi_phat.*}}`): giữ nguyên dạng lưu; nếu workflow đích không có nguồn biến đó → node mang nhãn Chưa cấu hình và validate báo đúng nhóm vấn đề tham chiếu hiện có (RULE-WFA.002-26) — không cần cơ chế mới.
3. **Tên bước trùng** với node có sẵn trong workflow đích: hệ thống tự thêm hậu tố số ("Kiểm tra hiện trạng (2)") để giữ RULE-WFA.L000-12; người dùng đổi lại sau.
4. **Nguồn dữ liệu chưa cấp** cho workflow đích: **không tự cấp** (giữ ranh giới quyền của WFA.004) — node vẫn bung, validate chặn lúc ban hành như hiện nay, panel cấp nguồn liệt kê sẵn các nguồn mục này cần.

**Danh mục palette (chung cho A/B):** 3 nhóm gốc (dữ liệu · điều kiện · con người) khoá — không sửa/xoá/đổi tên, không thêm mục lưu vào đó; danh mục tự tạo CRUD tự do (tạo/đổi tên/xoá), phạm vi công ty. Mục đã lưu: sửa cấu hình (tạo "phiên bản" mới chỉ áp cho lần kéo sau), đổi danh mục, xoá — tất cả không ảnh hưởng workflow đã dùng vì là copy. Trên card mục hiển thị: tên, loại (node đơn / chuỗi N node), các nguồn dữ liệu nó cần.

**Giới hạn chủ đích:** chuỗi **không chứa node Trigger** (chế độ kích hoạt thuộc từng workflow) và không chứa node Kết thúc lửng nhánh — chỉ các node nghiệp vụ giữa Trigger và Kết thúc.

**Ưu:** giải trọn ví dụ PO; toàn bộ hành vi sau khi bung trùng với hành vi node thường — không sinh khái niệm chạy (runtime) mới; validate hiện có bắt hết trường hợp lệch.
**Nhược:** cần chốt 4 luật bung ở trên; UI chọn nhiều node trên canvas là tương tác mới của builder.
**Effort:** M. **Fit:** Cao.

### Phương án C — Shared component tham chiếu sống (sửa một nơi, áp mọi workflow)

**Mô tả.** Mục đã lưu là **một thực thể sống**; workflow chứa *tham chiếu* tới nó. Sửa mục → mọi workflow đang dùng đổi theo (hoặc theo phiên bản + ghim).

**Ưu:** đồng nhất tuyệt đối giữa các workflow; sửa chính sách một chỗ.
**Nhược:** phá mô hình ghim phiên bản hiện có (run ghim phiên bản workflow — giờ phải ghim thêm phiên bản component); sửa mục đã lưu trở thành thay đổi có tầm ảnh hưởng xuyên workflow cần impact-check + quy trình ban hành riêng; validate và danh sách chọn biến phải hiểu ranh giới component. Đây đúng là lớp phức tạp mà kiến trúc "run giữ nguyên phiên bản workflow" (RULE-WFA.L000-10) đang cố tránh.
**Effort:** L–XL. **Fit:** Thấp cho bản đầu — chỉ đáng làm khi có bằng chứng các công ty cần đồng bộ chính sách xuyên workflow ở mức mảnh.

## 6. Bảng so sánh

| Tiêu chí | A — node đơn (copy) | B — node + chuỗi (copy) ⭐ | C — tham chiếu sống |
|---|---|---|---|
| Giải ví dụ PO (chuỗi 3 node Truy vấn) | ❌ | ✅ | ✅ |
| Đụng luật nền (mã bước, tên bước, registry, ghim phiên bản) | Không | Không — chỉ thêm 4 luật bung | Phá mô hình ghim phiên bản |
| Vòng đời mục đã lưu | Không ảnh hưởng workflow đã dùng | Như A | Sửa mục = thay đổi xuyên workflow, cần quy trình riêng |
| Khái niệm mới cho người chạy vận hành | 0 | 0 (sau khi bung là node thường) | Component + phiên bản component |
| Effort | S–M | M | L–XL |
| Khả năng mở rộng lên C sau này | — | ✅ (dữ liệu lưu chuỗi dùng lại được làm nền cho C) | — |

## 7. Đề xuất & Lý do

**Chọn phương án B — saved node + saved chain, copy khi kéo vào.**

- Giải đúng và đủ hai ví dụ PO nêu (node đơn "Truy vấn số ngày phép của nhân sự"; chuỗi 3 node Truy vấn của luồng nghỉ phép).
- Không thêm khái niệm nào vào lúc chạy: sau khi bung, workflow đích chỉ gồm node thường — run, validate, ghim phiên bản, data registry đều hành xử như hiện tại.
- Copy-on-insert né trọn bài toán "sửa mẫu ảnh hưởng workflow đang chạy" — cái giá đắt nhất của C — trong khi dữ liệu lưu (đồ thị con + cấu hình) vẫn là nền để nâng lên C sau này nếu thực tế đòi.
- Khi nào B không đủ: công ty muốn đổi một chính sách ở MỘT chỗ và áp tự động cho 20 workflow — lúc đó mới cân nhắc C (pha sau, cần bằng chứng nhu cầu).

**Chỗ đặt trong doc set (đề xuất, PO chốt ở cổng):**

| Việc | Doc |
|---|---|
| Màn quản lý mục đã lưu + CRUD danh mục + save-dialog + luật bung chuỗi | **SRS mới `SRS.ERP.WFA.006-Reusable-Nodes`** (submodule WFA, cùng thư mục) |
| Palette hiện mục đã lưu theo danh mục + menu "Lưu thành mục dùng lại" + chọn nhiều node trên canvas | 2–3 FR bổ sung vào **WFA.002** (đợt sửa có bump version + entry changelog) |
| Card mục hiển thị nguồn cần cấp | Ghi chú chéo trong **WFA.004** (không FR mới) |

## 8. Next Steps

1. PO chốt: phương án (B?), 5 Open Questions ở §10, chỗ đặt doc.
2. Cập nhật bảng layout submodule WFA (OVERVIEW §6) + đăng ký `WFA.006` — theo `authoring/srs-layout.md`.
3. Viết docs: `SRS.ERP.WFA.006-Reusable-Nodes` mới + FR bổ sung WFA.002 (srs-doc-author; đợt mới → bump version WFA.002 + entry changelog).
4. Wireframe bổ sung: palette có nhóm danh mục tự tạo + save-dialog + màn quản lý mục (GATE W0 phỏng vấn bố cục trước).

## 9. Rủi ro

| Rủi ro | Khả năng | Tác động | Giảm thiểu |
|---|---|---|---|
| Người dùng kỳ vọng "sửa mẫu là mọi workflow đổi theo" (ngữ nghĩa C) trong khi hệ làm copy | Trung bình | Trung bình — hiểu lầm vận hành | Card mục + save-dialog ghi rõ "kéo vào là bản sao độc lập"; tài liệu hoá trong SRS |
| Bung chuỗi vào workflow thiếu nguồn/biến → node lỗi hàng loạt, người dùng tưởng hỏng | Trung bình | Thấp | Nhãn Chưa cấu hình + validate liệt kê đúng từng node; card mục hiện trước "nguồn cần cấp" |
| Danh mục tự tạo bùng nổ, palette rối | Thấp | Thấp | Palette có lọc/tìm; cân nhắc giới hạn mềm số danh mục (Open Question) |
| Chuỗi lưu chứa cấu hình lỗi thời (nguồn bị gỡ khỏi registry) | Thấp | Thấp | Lúc kéo vào, validate hiện có bắt; thêm cảnh báo trên card khi nguồn không còn tồn tại |

## 10. Open Questions (cần PO trả lời trước khi viết docs)

1. **Xoá danh mục còn mục bên trong**: chặn xoá cho tới khi dời hết mục, hay tự dời mục về danh mục mặc định "Đã lưu"? (Đề xuất: chặn — hành vi dễ đoán.)
2. **Ai được lưu/sửa/xoá mục**: chỉ `quản trị viên quy trình` (đề xuất), hay tách quyền xem-và-dùng khỏi quyền quản lý mục?
3. **Phạm vi chia sẻ**: mục đã lưu thuộc một công ty (tenant) — có nhu cầu chia sẻ xuống các `công ty con` trong mô hình `tổng công ty` (ADM) không, hay để pha sau?
4. **Bung chuỗi có giữ nhãn nhánh trên edge nội bộ không** (đề xuất: giữ nguyên)? Và chuỗi có được chứa node Lặp kèm các node con trong vùng lặp không (đề xuất: có — vùng lặp là một phần của đồ thị con)?
5. **Cập nhật mục đã lưu từ canvas**: có cho "Lưu đè lên mục hiện có" từ một node/chuỗi đang mở, hay chỉ tạo mục mới + sửa trong màn quản lý? (Đề xuất: cho lưu đè, có xác nhận.)
