# Tham số pháp lý tính lương Việt Nam — tra cứu ngày 09/09/2026

Mục đích: xác lập giá trị hiện hành của các tham số tính lương (làm thêm giờ, thuế TNCN,
bảo hiểm bắt buộc, lương tối thiểu, trả lương) để đối chiếu với cấu hình demo MISA và làm
đầu vào cho tài liệu Payroll của Connext ERP.

Cách đọc:

- **Hiện hành** = giá trị áp dụng tại ngày 09/09/2026.
- **Thay đổi đã biết** = văn bản đã ban hành nhưng có mốc hiệu lực khác hoặc mốc chuyển
  tiếp cần lưu ý (kể cả thay đổi đã xảy ra trong năm 2026 để nhận diện cấu hình cũ).
- **Mức xác minh**: *đã xác minh* khi có ít nhất một nguồn chính thống (chinhphu.vn,
  mof.gov.vn, baohiemxahoi.gov.vn, luatvietnam.vn, thuvienphapluat.vn) nêu rõ số hiệu
  văn bản và giá trị; *chưa xác minh* khi chỉ có nguồn thứ cấp hoặc chưa tìm được điều
  khoản cụ thể.
- Trong ngày tra cứu, nhiều trang thuvienphapluat.vn chặn truy cập tự động (lỗi 403); các
  mục liên quan được xác minh qua luatvietnam.vn, chinhphu.vn, mof.gov.vn hoặc
  baohiemxahoi.gov.vn.

## 1. Bảng tóm tắt

| Tham số | Giá trị hiện hành (09/09/2026) | Văn bản | Hiệu lực | Thay đổi đã biết | Mức xác minh |
|---|---|---|---|---|---|
| Làm thêm ngày thường | ≥ 150 % đơn giá/lương giờ thực trả | BLLĐ 45/2019/QH14 Điều 98 k.1; NĐ 145/2020 Điều 55 | 01/01/2021 | Không có văn bản sửa đổi | Đã xác minh |
| Làm thêm ngày nghỉ hằng tuần | ≥ 200 % | Như trên | 01/01/2021 | Không | Đã xác minh |
| Làm thêm ngày lễ, tết, nghỉ có hưởng lương | ≥ 300 % (chưa kể lương ngày lễ với người hưởng lương ngày) | Như trên | 01/01/2021 | Không | Đã xác minh |
| Làm việc ban đêm | + ≥ 30 % lương giờ ngày làm việc bình thường | BLLĐ Điều 98 k.2; NĐ 145/2020 Điều 56 | 01/01/2021 | Không | Đã xác minh |
| Làm thêm giờ ban đêm | thêm + 20 % tính trên lương giờ ban ngày của ngày làm việc bình thường / ngày nghỉ tuần / ngày lễ | BLLĐ Điều 98 k.3; NĐ 145/2020 Điều 57 | 01/01/2021 | Không | Đã xác minh |
| Khung giờ ban đêm | 22 giờ đến 6 giờ sáng hôm sau | BLLĐ Điều 106 | 01/01/2021 | Không | Đã xác minh |
| Giới hạn làm thêm | ≤ 50 % giờ làm việc bình thường/ngày; ≤ 12 giờ/ngày khi làm theo tuần; ≤ 40 giờ/tháng; ≤ 200 giờ/năm (300 giờ/năm ngành đặc thù, phải thông báo Sở) | BLLĐ Điều 107; NĐ 145/2020 Điều 59–62 | 01/01/2021 | Không | Đã xác minh |
| Giảm trừ bản thân | 15.500.000 đ/tháng (186.000.000 đ/năm) | NQ 110/2025/UBTVQH15 (17/10/2025); Luật Thuế TNCN 109/2025/QH15 Điều 10 | 01/01/2026, áp dụng từ kỳ tính thuế 2026 | Thay mức 11.000.000 đ của NQ 954/2020 | Đã xác minh |
| Giảm trừ người phụ thuộc | 6.200.000 đ/tháng/người | Như trên | Như trên | Thay mức 4.400.000 đ | Đã xác minh |
| Biểu thuế luỹ tiến (tháng) | 5 bậc: ≤10 tr 5 %; >10–30 tr 10 %; >30–60 tr 20 %; >60–100 tr 30 %; >100 tr 35 % | Luật 109/2025/QH15 (thông qua 10/12/2025) | Luật hiệu lực 01/07/2026; phần tiền lương, tiền công cá nhân cư trú áp dụng từ kỳ tính thuế 2026 | Thay biểu 7 bậc của Luật 04/2007 | Đã xác minh |
| Khấu trừ 10 % tại nguồn (không HĐLĐ / HĐLĐ < 3 tháng) | Bắt buộc khi trả **từ 5.000.000 đ/lần** trở lên; dưới 5 triệu chỉ khấu trừ khi cá nhân yêu cầu | NĐ 253/2026/NĐ-CP (30/06/2026) Điều 50 k.2 | 01/07/2026 | Trước 01/07/2026: 2.000.000 đ/lần theo TT 111/2013 điểm i k.1 Điều 25 | Đã xác minh |
| Cam kết không khấu trừ | Vẫn được làm cam kết khi ước tính tổng thu nhập chịu thuế chưa đến mức phải nộp; mẫu 08/CK-TNCN (TT 80/2021/TT-BTC) tiếp tục dùng | NĐ 253/2026 Điều 50; TT 80/2021 | 01/07/2026 | Mẫu mới theo TT 87/2026: chưa tìm thấy | Đã xác minh (điều kiện); chưa xác minh (mẫu mới) |
| Thuế cá nhân không cư trú | 20 % trên tiền lương, tiền công phát sinh tại Việt Nam | Luật 109/2025/QH15 | 01/07/2026 | Giữ nguyên mức 20 % | Đã xác minh |
| Tiền ăn giữa ca, ăn trưa | Chi bằng tiền không quá **1.200.000 đ/người/tháng** không tính thuế; tổ chức nấu ăn/suất ăn/phiếu ăn không giới hạn | NĐ 253/2026 Điều 8 k.2 | 01/07/2026 | Trước 01/07/2026: không còn trần 730.000 đ vì TT 26/2016/TT-BLĐTBXH bị bãi bỏ từ 15/06/2025, DN tự định mức trong quy chế | Đã xác minh |
| Tiền lương làm thêm giờ, làm đêm | **Miễn thuế toàn bộ** phần tiền lương làm thêm/làm đêm trong giới hạn của pháp luật lao động; phần vượt giới hạn giờ (40 giờ/tháng, 200/300 giờ/năm) tính vào thu nhập chịu thuế tháng phát sinh | Luật 109/2025 Điều 4 k.8; NĐ 253/2026 Điều 26 | Áp dụng từ kỳ tính thuế 2026 | Trước đây chỉ miễn phần trả cao hơn đơn giá ngày thường | Đã xác minh |
| Trang phục, điện thoại, công tác phí, xăng xe | Không tính vào thu nhập chịu thuế khi chi theo quy chế phục vụ công việc; **mức trần bằng tiền cụ thể theo NĐ 253 chưa xác minh** (TT 111/2013 cũ: trang phục bằng tiền ≤ 5.000.000 đ/năm) | NĐ 253/2026; TT 87/2026/TT-BTC (30/06/2026) | 01/07/2026 | TT 111/2013 hết hiệu lực, thay bằng TT 87/2026 | Chưa xác minh mức số |
| Tiền nhà DN trả thay | Tính vào TNCT theo số thực trả nhưng không quá 15 % tổng TNCT tại đơn vị | NĐ 253/2026 Điều 8 | 01/07/2026 | Giữ như trước | Đã xác minh |
| Giảm trừ bảo hiểm bắt buộc | BHXH, BHYT, BHTN, BH trách nhiệm nghề nghiệp bắt buộc được trừ khi tính thu nhập tính thuế; hưu trí tự nguyện/bổ sung tối đa 3.000.000 đ/tháng | Luật 109/2025 (khoản giảm trừ, Điều 10–11); NĐ 253/2026 | 01/07/2026 | Hưu trí tự nguyện tăng từ 1 triệu lên 3 triệu | Đã xác minh |
| BHXH — người lao động | 8 % (quỹ hưu trí, tử tuất) | Luật BHXH 41/2024/QH15 Điều 33 | 01/07/2025 | Không | Đã xác minh |
| BHXH — người sử dụng lao động | 3 % ốm đau thai sản + 14 % hưu trí tử tuất + 0,5 % TNLĐ-BNN (0,3 % nếu đủ điều kiện) = 17,5 % | Luật BHXH 2024 Điều 34; NĐ 58/2020/NĐ-CP | 01/07/2025; NĐ 58 từ 15/07/2020 | Không | Đã xác minh |
| BHYT | NSDLĐ 3 % + NLĐ 1,5 % = 4,5 % | Luật BHYT 51/2024/QH15; NĐ 188/2025/NĐ-CP | 01/07/2025 | Luật cho phép tối đa 6 %, chưa dùng | Đã xác minh |
| BHTN | NLĐ 1 % + NSDLĐ 1 % (luật ghi "tối đa 1 %") | Luật Việc làm 74/2025/QH15 Điều 33 | 01/01/2026 | Không | Đã xác minh |
| Lương cơ sở / mức tham chiếu | **2.530.000 đ/tháng** từ 01/07/2026 (trước đó 2.340.000 đ) | NĐ 161/2026/NĐ-CP (15/05/2026); Luật BHXH 2024: mức tham chiếu bằng lương cơ sở khi chưa bãi bỏ lương cơ sở | 01/07/2026 | Thay NĐ 73/2024 | Đã xác minh |
| Trần lương đóng BHXH, BHYT | 20 × mức tham chiếu = **50.600.000 đ/tháng** từ 01/07/2026 (trước đó 46.800.000 đ); sàn = mức tham chiếu | Luật BHXH 2024 Điều 31; Luật BHYT 2024 | 01/07/2026 | Trước 01/07/2026: 46.800.000 đ | Đã xác minh (suy từ hai văn bản) |
| Trần lương đóng BHTN | 20 × lương tối thiểu vùng (vùng I: 106.200.000 đ; vùng IV: 74.000.000 đ) | Luật Việc làm 2025 Điều 34 k.2 | 01/01/2026 | Trước 2026 cũng 20 × LTT vùng theo Luật Việc làm 2013 | Đã xác minh |
| Tiền lương làm căn cứ đóng BHXH | Mức lương theo công việc + phụ cấp lương bù đắp điều kiện lao động + khoản bổ sung xác định được mức tiền cụ thể, trả thường xuyên, ổn định; loại trừ khoản biến động theo năng suất, chất lượng | Luật BHXH 2024 Điều 31; NĐ 158/2025/NĐ-CP (25/06/2025) Điều 7 | 01/07/2025 | Không | Đã xác minh |
| Đối tượng bắt buộc | HĐLĐ từ đủ 1 tháng; người nước ngoài có HĐLĐ xác định thời hạn từ đủ 12 tháng; người thử việc không thuộc diện | Luật BHXH 2024 Điều 2; NĐ 158/2025 | 01/07/2025 | Không | Đã xác minh |
| Không đóng khi nghỉ không lương | Không làm việc và không hưởng lương từ 14 ngày làm việc trở lên trong tháng thì không đóng tháng đó (hai bên có thể thoả thuận đóng tiếp) | Luật BHXH 2024 Điều 33 k.5 (số khoản chưa xác minh); NĐ 158/2025 | 01/07/2025 | Không | Đã xác minh (nội dung) |
| Kinh phí công đoàn | 2 % quỹ tiền lương làm căn cứ đóng BHXH bắt buộc, DN đóng cùng kỳ BHXH, chậm nhất ngày cuối tháng sau | Luật Công đoàn 50/2024/QH15 Điều 29; NĐ 105/2026/NĐ-CP (31/03/2026) | Luật 01/07/2025; NĐ 16/05/2026 | Không | Đã xác minh |
| Đoàn phí công đoàn | **0,5 %** tiền lương làm căn cứ đóng BHXH (hoặc lương thực nhận tuỳ nhóm), tối đa 10 % lương cơ sở | Quyết định 61/QĐ-TLĐ (29/07/2025) của Tổng LĐLĐ VN | 01/07/2025 | Thay mức 1 % của QĐ 1408/QĐ-TLĐ 2024; không ghi ngày kết thúc | Đã xác minh |
| Lương tối thiểu vùng (tháng) | I: 5.310.000; II: 4.730.000; III: 4.140.000; IV: 3.700.000 đ | NĐ 293/2025/NĐ-CP (10/11/2025) | 01/01/2026 | Thay NĐ 74/2024 (4.960.000 / 4.410.000 / 3.860.000 / 3.450.000) | Đã xác minh |
| Lương tối thiểu vùng (giờ) | I: 25.500; II: 22.700; III: 20.000; IV: 17.800 đ/giờ | Như trên | 01/01/2026 | Thay 23.800 / 21.200 / 18.600 / 16.600 | Đã xác minh |
| Kỳ hạn trả lương | Lương giờ/ngày/tuần: trả sau kỳ hoặc gộp ≤ 15 ngày; lương tháng: 1 lần/tháng hoặc nửa tháng; lương sản phẩm/khoán: theo thoả thuận, nếu kéo dài nhiều tháng thì tạm ứng hằng tháng | BLLĐ Điều 97 | 01/01/2021 | Không | Đã xác minh |
| Trả chậm | Chỉ được chậm vì bất khả kháng, tối đa 30 ngày; chậm ≥ 15 ngày phải đền bù ít nhất bằng lãi tiền gửi kỳ hạn 1 tháng của ngân hàng trả lương | BLLĐ Điều 97 k.4 | 01/01/2021 | Không | Đã xác minh |
| Khấu trừ lương | Chỉ để bồi thường hư hỏng dụng cụ, tài sản; không quá 30 % tiền lương thực trả hằng tháng sau khi trừ BHXH, BHYT, BHTN, thuế TNCN | BLLĐ Điều 102 | 01/01/2021 | Không | Đã xác minh |
| Tạm ứng lương | Theo thoả thuận, không tính lãi; nghỉ hằng năm được tạm ứng ít nhất bằng lương những ngày nghỉ; hoàn tạm ứng không phải là khấu trừ | BLLĐ Điều 101 | 01/01/2021 | Không | Đã xác minh |
| Lao động chưa thành niên, cao tuổi | Điều 143–147 (chưa thành niên); Điều 148–149 (cao tuổi) | BLLĐ 2019 | 01/01/2021 | Không | Đã xác minh (ở mức điều khoản) |

## 2. Chi tiết từng mục

### 2.1 Làm thêm giờ, làm việc ban đêm

Căn cứ: Bộ luật Lao động số 45/2019/QH14 (Điều 98, 106, 107) và Nghị định 145/2020/NĐ-CP
(Điều 55–57, 59–62). Bản hợp nhất mới nhất là Văn bản hợp nhất 18/VBHN-VPQH năm 2026; các
luật sửa đổi BLLĐ có hiệu lực 2026 (Luật Công nghiệp công nghệ số, Luật Dân số, Luật Giáo dục
nghề nghiệp) không chạm tới Điều 98, 106, 107. Chương trình lập pháp 2026 chỉ bổ sung Luật
An toàn, vệ sinh lao động (sửa đổi) và Luật Người lao động Việt Nam làm việc ở nước ngoài
(sửa đổi), chưa có dự án sửa BLLĐ về tiền lương làm thêm.

- Tỷ lệ tối thiểu theo Điều 98 khoản 1: ngày thường "ít nhất bằng 150 %", ngày nghỉ hằng
  tuần "ít nhất bằng 200 %", ngày nghỉ lễ, tết, ngày nghỉ có hưởng lương "ít nhất bằng
  300 %" — chưa kể tiền lương ngày lễ với người hưởng lương ngày.
- Làm việc ban đêm (Điều 98 khoản 2, NĐ 145 Điều 56): trả thêm "ít nhất bằng 30 %" tiền
  lương tính theo đơn giá/lương giờ thực trả của ngày làm việc bình thường.
- Làm thêm giờ vào ban đêm (Điều 98 khoản 3, NĐ 145 Điều 57): ngoài phần làm thêm và phần
  ban đêm, trả thêm 20 % tính trên "tiền lương giờ vào ban ngày" của ngày làm việc bình
  thường, ngày nghỉ hằng tuần hoặc ngày lễ. Công thức cho người hưởng lương theo thời gian:
  lương giờ thực trả × (150 % / 200 % / 300 %) + lương giờ thực trả × 30 % + 20 % × lương
  giờ ban ngày tương ứng, nhân với số giờ làm thêm ban đêm. Lương giờ ban ngày của ngày làm
  việc bình thường là 100 % nếu ngày đó không làm thêm ban ngày, 150 % nếu có làm thêm ban
  ngày trước đó; ngày nghỉ tuần là 200 %; ngày lễ là 300 %.
- Khung giờ ban đêm (Điều 106): "từ 22 giờ đến 06 giờ sáng ngày hôm sau".
- Giới hạn (Điều 107): không quá 50 % giờ làm việc bình thường trong ngày; nếu làm theo tuần
  thì tổng giờ bình thường và làm thêm không quá 12 giờ/ngày; không quá 40 giờ/tháng; không
  quá 200 giờ/năm; tối đa 300 giờ/năm cho các ngành dệt may, da giày, chế biến nông lâm thuỷ
  sản, điện, viễn thông, lọc dầu, cấp thoát nước và các trường hợp Chính phủ quy định, kèm
  nghĩa vụ thông báo cơ quan chuyên môn về lao động cấp tỉnh. Nghị quyết 17/2022/UBTVQH15
  nới trần trong đại dịch đã hết hiệu lực từ 31/12/2022.

### 2.2 Thuế thu nhập cá nhân

Khung pháp lý mới:

- Luật Thuế TNCN số 109/2025/QH15, Quốc hội thông qua 10/12/2025, 4 chương 30 điều. "Luật
  có hiệu lực thi hành từ ngày 01/7/2026, riêng các quy định liên quan đến thu nhập từ kinh
  doanh, từ tiền lương, tiền công của cá nhân cư trú áp dụng từ kỳ tính thuế năm 2026"
  (Viện Chiến lược và Chính sách kinh tế – tài chính, Bộ Tài chính).
- Nghị quyết 110/2025/UBTVQH15 ngày 17/10/2025 về giảm trừ gia cảnh, hiệu lực 01/01/2026,
  áp dụng từ kỳ tính thuế 2026.
- Nghị định 253/2026/NĐ-CP ngày 30/06/2026, hiệu lực 01/07/2026, thay thế Nghị định
  65/2013/NĐ-CP.
- Thông tư 87/2026/TT-BTC ngày 30/06/2026, hiệu lực 01/07/2026, thay thế Thông tư
  111/2013/TT-BTC; phần tiền lương tiền công cá nhân cư trú áp dụng từ kỳ tính thuế 2026.

Giá trị:

- **Giảm trừ gia cảnh**: bản thân 15.500.000 đ/tháng (186.000.000 đ/năm), mỗi người phụ
  thuộc 6.200.000 đ/tháng. Luật 109/2025 Điều 10 giữ nguyên hai mức này. Mức
  11.000.000 / 4.400.000 đ của Nghị quyết 954/2020 chỉ còn áp dụng cho kỳ tính thuế 2025
  trở về trước. Thông tư 87/2026 nâng ngưỡng thu nhập bình quân của người phụ thuộc lên
  3.000.000 đ/tháng.
- **Biểu thuế luỹ tiến từng phần** (Luật 109/2025, phần biểu thuế): 5 bậc theo tháng
  ≤ 10 triệu: 5 %; trên 10 đến 30 triệu: 10 %; trên 30 đến 60 triệu: 20 %; trên 60 đến
  100 triệu: 30 %; trên 100 triệu: 35 %. Theo năm tương ứng 120 / 360 / 720 / 1.200 triệu.
  Áp dụng cho cả kỳ tính thuế 2026 (tức từ 01/01/2026) dù luật hiệu lực 01/07/2026.
- **Khấu trừ 10 % tại nguồn**: Nghị định 253/2026 Điều 50 khoản 2: tổ chức trả tiền lương,
  tiền công cho cá nhân cư trú "không ký hợp đồng lao động hoặc ký hợp đồng lao động dưới 03
  tháng mà mức chi trả thu nhập từ 05 triệu đồng/lần trở lên thì phải khấu trừ thuế theo tỷ
  lệ 10 %". Dưới 5 triệu/lần: chỉ khấu trừ khi cá nhân yêu cầu. Ngưỡng 2.000.000 đ/lần của
  Thông tư 111/2013 (điểm i khoản 1 Điều 25) chỉ áp dụng cho khoản trả trước 01/07/2026.
- **Bản cam kết**: cá nhân có thu nhập chịu khấu trừ nhưng ước tính tổng thu nhập chịu thuế
  trong năm chưa đến mức phải nộp được làm cam kết gửi tổ chức trả thu nhập để tạm thời chưa
  khấu trừ; điều kiện: cư trú, chỉ có thu nhập tại một nơi thuộc diện khấu trừ, đã có mã số
  thuế tại thời điểm cam kết. Mẫu 08/CK-TNCN ban hành kèm Thông tư 80/2021/TT-BTC tiếp tục
  được dùng; chưa tìm thấy mẫu thay thế trong Thông tư 87/2026 (chưa xác minh).
- **Cá nhân không cư trú**: thuế = tổng tiền lương, tiền công phát sinh tại Việt Nam × 20 %.
- **Khoản không tính vào thu nhập chịu thuế / miễn thuế**:
  - Tiền ăn giữa ca, ăn trưa: Nghị định 253 Điều 8 khoản 2 — chi bằng tiền "vượt quá 1,2
    triệu đồng/người/tháng" mới tính vào thu nhập chịu thuế; tổ chức nấu ăn, mua suất ăn,
    cấp phiếu ăn thì không giới hạn. Trước 01/07/2026: Thông tư 26/2016/TT-BLĐTBXH (mốc
    730.000 đ) đã bị bãi bỏ từ 15/06/2025, doanh nghiệp tự định mức trong quy chế.
  - Tiền lương làm thêm giờ, làm đêm: Luật 109/2025 Điều 4 khoản 8 miễn thuế "tiền lương
    làm việc ban đêm, làm thêm giờ" và tiền lương trả cho ngày phép chưa nghỉ; Nghị định 253
    Điều 26 giới hạn: chỉ miễn khi làm thêm đúng điều kiện, thời giờ của pháp luật lao động;
    phần tương ứng giờ vượt 40 giờ/tháng hoặc vượt 200/300 giờ/năm tính vào thu nhập chịu
    thuế tháng phát sinh. Đây là thay đổi lớn so với cách cũ (chỉ miễn phần trả cao hơn
    đơn giá ngày thường).
  - Trang phục, điện thoại, công tác phí, xăng xe: theo luatvietnam.vn, Nghị định 253 tiếp
    tục loại trừ khỏi thu nhập chịu thuế các khoản này khi chi theo quy chế phục vụ công
    việc; **mức trần bằng tiền cụ thể (ví dụ trang phục 5.000.000 đ/năm của Thông tư
    111/2013) chưa xác minh được trong văn bản mới** — cần đọc toàn văn Nghị định 253 và
    Thông tư 87/2026 trước khi cấu hình.
  - Tiền nhà do doanh nghiệp trả thay: tính vào thu nhập chịu thuế theo số thực trả nhưng
    không quá 15 % tổng thu nhập chịu thuế tại đơn vị (giữ như trước).
  - Trợ cấp thôi việc, mất việc, trợ cấp khó khăn đột xuất: không tính, kể cả phần vượt mức
    nếu quy chế nội bộ cao hơn luật.
- **Giảm trừ bảo hiểm**: các khoản đóng BHXH, BHYT, BHTN, bảo hiểm trách nhiệm nghề nghiệp
  bắt buộc, bảo hiểm hưu trí bổ sung được trừ trước khi tính thu nhập tính thuế; hưu trí tự
  nguyện và bảo hiểm nhân thọ trừ tối đa 3.000.000 đ/tháng (tăng từ 1.000.000 đ). Luật cũng
  thêm giảm trừ chi phí y tế (23 triệu/năm) và giáo dục (24 triệu/năm) theo Nghị định 253.

### 2.3 Bảo hiểm bắt buộc

Căn cứ: Luật BHXH số 41/2024/QH15 (hiệu lực 01/07/2025) và Nghị định 158/2025/NĐ-CP
(25/06/2025, hiệu lực 01/07/2025); Luật BHYT sửa đổi số 51/2024/QH15 (01/07/2025) và
Nghị định 188/2025/NĐ-CP; Luật Việc làm số 74/2025/QH15 (01/01/2026); Nghị định
58/2020/NĐ-CP về quỹ TNLĐ-BNN (còn hiệu lực).

| Quỹ | Người lao động | Người sử dụng lao động | Căn cứ |
|---|---|---|---|
| Hưu trí, tử tuất | 8 % | 14 % | Luật BHXH 2024 Điều 33, 34 |
| Ốm đau, thai sản | — | 3 % | Điều 34 |
| TNLĐ-BNN | — | 0,5 % (0,3 % nếu đủ điều kiện giảm) | NĐ 58/2020 Điều 4 |
| BHYT | 1,5 % | 3 % | Luật BHYT 2024; NĐ 188/2025 |
| BHTN | 1 % | 1 % | Luật Việc làm 2025 Điều 33 |
| **Tổng** | **10,5 %** | **21,5 %** | |

- Mức tham chiếu: Luật BHXH 2024 quy định "khi chưa bãi bỏ mức lương cơ sở thì mức tham
  chiếu bằng mức lương cơ sở". Lương cơ sở 2.340.000 đ (NĐ 73/2024) áp dụng đến 30/06/2026;
  từ 01/07/2026 là 2.530.000 đ theo Nghị định 161/2026/NĐ-CP (15/05/2026), thay thế
  NĐ 73/2024. Nghị định 161 không nêu riêng mức tham chiếu, nên mức tham chiếu đi theo lương
  cơ sở mới.
- Trần và sàn tiền lương đóng BHXH (Luật BHXH 2024 Điều 31): thấp nhất bằng mức tham chiếu,
  cao nhất bằng 20 lần mức tham chiếu tại thời điểm đóng → 46.800.000 đ đến 30/06/2026 và
  50.600.000 đ từ 01/07/2026. BHYT dùng cùng trần 20 lần mức tham chiếu.
- Trần BHTN (Luật Việc làm 2025 Điều 34 khoản 2): "tối đa bằng 20 lần mức lương tối thiểu
  vùng" → vùng I 106.200.000 đ, vùng II 94.600.000 đ, vùng III 82.800.000 đ, vùng IV
  74.000.000 đ từ 01/01/2026.
- Tiền lương làm căn cứ đóng (Luật BHXH 2024 Điều 31, NĐ 158/2025 Điều 7): mức lương theo
  công việc hoặc chức danh; phụ cấp lương bù đắp điều kiện lao động, tính chất phức tạp,
  sinh hoạt, thu hút không phụ thuộc năng suất; khoản bổ sung khác xác định được mức tiền
  cụ thể, trả thường xuyên, ổn định. Không gồm khoản phụ thuộc hoặc biến động theo năng
  suất, quá trình, chất lượng công việc.
- Đối tượng bắt buộc (Luật BHXH 2024 Điều 2): người làm việc theo HĐLĐ không xác định thời
  hạn hoặc xác định thời hạn từ đủ 1 tháng trở lên, kể cả thoả thuận bằng tên gọi khác có
  nội dung trả công, trả lương và quản lý; người nước ngoài làm việc tại Việt Nam theo HĐLĐ
  xác định thời hạn từ đủ 12 tháng trở lên (trừ di chuyển nội bộ, đã đủ tuổi hưu, điều ước
  quốc tế khác). Nghị định 158/2025 khẳng định người thử việc không thuộc đối tượng bắt
  buộc; người làm việc không trọn thời gian có lương tháng thấp hơn mức tối thiểu cũng không
  tham gia.
- Nghỉ không lương: "không làm việc và không hưởng tiền lương từ 14 ngày làm việc trở lên
  trong tháng thì không đóng BHXH tháng đó" (Luật BHXH 2024 Điều 33; số khoản chưa xác minh),
  hai bên có thể thoả thuận tiếp tục đóng theo mức tháng liền trước. Nghỉ ốm ≥ 14 ngày làm
  việc: không đóng BHXH, BHYT, BHTN nhưng vẫn hưởng BHYT; nghỉ thai sản ≥ 14 ngày: thời gian
  được tính là đã đóng, cơ quan BHXH đóng BHYT.
- Kinh phí công đoàn: 2 % quỹ tiền lương làm căn cứ đóng BHXH bắt buộc (Luật Công đoàn
  50/2024/QH15 Điều 29; Nghị định 105/2026/NĐ-CP ngày 31/03/2026, hiệu lực 16/05/2026),
  đóng cùng thời điểm với BHXH, chậm nhất ngày cuối tháng sau; có cơ chế miễn, giảm tối đa
  20 % trong 6 tháng, tạm dừng tối đa 12 tháng.
- Đoàn phí: Quyết định 61/QĐ-TLĐ ngày 29/07/2025 của Tổng Liên đoàn giảm mức đoàn phí từ
  1 % xuống **0,5 %** tiền lương làm căn cứ đóng BHXH (hoặc lương thực nhận tuỳ nhóm), tối
  đa 10 % lương cơ sở, áp dụng từ 01/07/2025 và không ghi ngày kết thúc (thay mức 1 % của
  Quyết định 1408/QĐ-TLĐ 2024). Một số bài tổng hợp vẫn ghi 1 % là chưa cập nhật.

### 2.4 Lương tối thiểu vùng và lương cơ sở

- Nghị định 293/2025/NĐ-CP ngày 10/11/2025, hiệu lực 01/01/2026, thay Nghị định 74/2024:
  vùng I 5.310.000 đ/tháng – 25.500 đ/giờ; vùng II 4.730.000 – 22.700; vùng III 4.140.000
  – 20.000; vùng IV 3.700.000 – 17.800. Mức tăng bình quân 7,2 %. Danh mục địa bàn áp dụng
  đã cập nhật theo 34 tỉnh thành sau sáp nhập.
- Chưa có văn bản ban hành cho lương tối thiểu 2027; báo chí mới nêu dự kiến điều chỉnh.
- Lương cơ sở: 2.340.000 đ (NĐ 73/2024) đến 30/06/2026; 2.530.000 đ từ 01/07/2026
  (NĐ 161/2026/NĐ-CP). Lương cơ sở dùng cho khu vực nhà nước, đồng thời là mức tham chiếu
  BHXH/BHYT và trần đoàn phí như nêu ở mục 2.3.

### 2.5 Trả lương (BLLĐ Điều 94–97, 101, 102)

- Điều 94: trả lương trực tiếp, đầy đủ, đúng hạn; không được hạn chế quyền tự quyết chi
  tiêu của người lao động.
- Điều 95: trả theo tiền lương thoả thuận, năng suất và chất lượng công việc; tiền lương
  ghi trong HĐLĐ và trả bằng Đồng Việt Nam (người nước ngoài có thể trả ngoại tệ); mỗi lần
  trả phải có bảng kê.
- Điều 96: hình thức trả theo thời gian, sản phẩm hoặc khoán; bằng tiền mặt hoặc chuyển
  khoản, phí mở tài khoản và chuyển tiền do người sử dụng lao động chịu.
- Điều 97: lương giờ/ngày/tuần trả sau kỳ làm việc hoặc gộp không quá 15 ngày; lương tháng
  trả một tháng một lần hoặc nửa tháng một lần; lương sản phẩm/khoán theo thoả thuận, công
  việc kéo dài nhiều tháng thì hằng tháng tạm ứng theo khối lượng đã làm. Khoản 4: chậm trả
  chỉ vì lý do bất khả kháng, không quá 30 ngày; "chậm từ 15 ngày trở lên thì phải đền bù"
  ít nhất bằng lãi tiền gửi kỳ hạn 1 tháng của ngân hàng trả lương.
- Điều 101: tạm ứng theo thoả thuận, không tính lãi; nghỉ hằng năm được tạm ứng ít nhất
  bằng lương những ngày nghỉ; tạm ứng khi tạm đình chỉ công việc theo Điều 128.
- Điều 102: chỉ khấu trừ để bồi thường hư hỏng dụng cụ, thiết bị, tài sản; phải cho người
  lao động biết lý do; "không được quá 30 % tiền lương thực trả hằng tháng" sau khi trích
  nộp BHXH, BHYT, BHTN, thuế TNCN.

### 2.6 Lao động chưa thành niên và cao tuổi

BLLĐ 2019 Điều 143–147 (chưa thành niên: dưới 15 tuổi tối đa 4 giờ/ngày, 20 giờ/tuần, không
làm thêm, không làm đêm; 15 đến dưới 18 tuổi tối đa 8 giờ/ngày, 40 giờ/tuần, làm thêm/làm
đêm chỉ với nghề trong danh mục) và Điều 148–149 (cao tuổi: được rút ngắn giờ làm hằng
ngày hoặc làm không trọn thời gian, không bố trí công việc nặng nhọc độc hại trừ khi đủ điều
kiện) — không có sửa đổi.

## 3. Đối chiếu với cấu hình demo MISA

| Tham số demo MISA | Giá trị demo | Luật hiện hành (09/09/2026) | Kết luận |
|---|---|---|---|
| Giảm trừ bản thân | 11.000.000 đ | 15.500.000 đ (NQ 110/2025, Luật 109/2025) từ kỳ tính thuế 2026 | **Lệch** — demo dùng mức cũ của NQ 954/2020 |
| Giảm trừ người phụ thuộc | 4.400.000 đ | 6.200.000 đ | **Lệch** |
| Biểu thuế 5 bậc 5/10/20/30/35 %, mốc tháng 10/30/60/100 triệu | Như nêu | Đúng biểu của Luật 109/2025, áp dụng từ kỳ tính thuế 2026 | **Khớp** |
| BHXH người lao động 8 / 1,5 / 1 % | Như nêu | 8 % BHXH, 1,5 % BHYT, 1 % BHTN | **Khớp** |
| BHXH doanh nghiệp 17,5 / 3 / 1 % + KPCĐ 2 % | Như nêu | 17,5 % (14 + 3 + 0,5), 3 % BHYT, 1 % BHTN, KPCĐ 2 % | **Khớp** (0,3 % TNLĐ-BNN chỉ khi được duyệt giảm) |
| Lương cơ sở 2.340.000 đ | 2.340.000 | 2.530.000 đ từ 01/07/2026 (NĐ 161/2026) | **Lệch** từ 01/07/2026 |
| Trần đóng bảo hiểm 46.800.000 đ | 46.800.000 | BHXH, BHYT: 50.600.000 đ từ 01/07/2026; BHTN: 20 × lương tối thiểu vùng (vùng I 106.200.000 đ) từ 01/01/2026 | **Lệch** — cả mức số lẫn cách áp một trần chung cho BHTN |
| Ngưỡng khấu trừ 10 % là 5.000.000 đ | 5.000.000 | 5.000.000 đ/lần từ 01/07/2026 (NĐ 253/2026 Điều 50) | **Khớp** cho khoản trả từ 01/07/2026; khoản trả trước đó dùng 2.000.000 đ |

Điểm cần lưu ý thêm khi thiết kế cấu hình Connext:

- Các tham số thuế đổi theo **kỳ tính thuế** (giảm trừ, biểu thuế) khác các tham số đổi theo
  **ngày trả thu nhập** (ngưỡng khấu trừ 10 %, tiền ăn 1,2 triệu) và tham số đổi theo **ngày
  đóng** (mức tham chiếu, trần BHXH). Cấu hình nên có hiệu lực theo ngày cho từng nhóm.
- Nếu demo vẫn tính miễn thuế làm thêm giờ theo "phần vượt đơn giá ngày thường" thì đã lệch:
  từ kỳ tính thuế 2026 miễn toàn bộ tiền làm thêm/làm đêm trong giới hạn giờ hợp pháp, và
  phải tách phần vượt 40 giờ/tháng hoặc 200/300 giờ/năm để tính thuế.
- Đoàn phí nếu cấu hình 1 % là mức cũ; mức hiện hành 0,5 % (tối đa 10 % lương cơ sở).
- Trần BHTN không còn liên hệ với lương cơ sở; phải tra theo vùng của nơi làm việc.

## 4. Nguồn tham khảo

Chính thống và bán chính thống:

- Cổng TTĐT Chính phủ — Nghị định 253/2026/NĐ-CP: https://chinhphu.vn/?pageid=27160&docid=218684
- Cổng TTĐT Chính phủ — Thông tư 87/2026/TT-BTC: https://vanban.chinhphu.vn/?pageid=27160&docid=218772
- Cổng TTĐT Chính phủ — Nghị định 105/2026/NĐ-CP: https://vanban.chinhphu.vn/?pageid=27160&docid=217500
- Cổng TTĐT Chính phủ — Nghị định 158/2025/NĐ-CP: https://vanban.chinhphu.vn/?pageid=27160&docid=214189
- Cổng TTĐT Chính phủ — Luật BHYT sửa đổi 51/2024/QH15: https://vanban.chinhphu.vn/?pageid=27160&docid=212479
- Cổng TTĐT Chính phủ — Nghị định 58/2020/NĐ-CP: https://vanban.chinhphu.vn/default.aspx?pageid=27160&docid=200108
- Báo Chính phủ — Tăng lương tối thiểu vùng từ 1/1/2026 (NĐ 293/2025): https://baochinhphu.vn/tang-luong-toi-thieu-vung-tu-1-1-2026-102251110175033018.htm
- Xây dựng chính sách (Chính phủ) — Nghị định 158/2025/NĐ-CP: https://xaydungchinhsach.chinhphu.vn/nghi-dinh-158-2025-nd-cp-quy-dinh-moi-ve-bao-hiem-xa-hoi-bat-buoc-119250626172814006.htm
- Xây dựng chính sách (Chính phủ) — Mức đóng, thời hạn đóng BHXH bắt buộc: https://xaydungchinhsach.chinhphu.vn/quy-dinh-muc-dong-thoi-han-dong-bhxh-bat-buoc-cua-nguoi-lao-dong-11924072609183397.htm
- Xây dựng chính sách (Chính phủ) — Nghị định 105/2026/NĐ-CP: https://xaydungchinhsach.chinhphu.vn/toan-van-nghi-dinh-105-2026-nd-cp-ve-quy-dinh-huong-dan-thi-hanh-tai-chinh-cong-doan-119260414115729178.htm
- Viện Chiến lược và Chính sách kinh tế – tài chính (Bộ Tài chính) — Nội dung chính Luật Thuế TNCN 109/2025/QH15: https://nief.mof.gov.vn/tin-tuc/noi-dung-chinh-cua-luat-thue-thu-nhap-ca-nhan-so-109-2025-qh15-11929.html
- BHXH Việt Nam — Mức đóng BHYT theo Luật BHYT 2024: https://baohiemxahoi.gov.vn/gioithieu/Pages/gioi-thieu-chung.aspx?CateID=0&ItemID=25140
- BHXH Việt Nam — Giảm đoàn phí xuống 0,5 % từ 01/7/2025 (QĐ 61/QĐ-TLĐ): https://baohiemxahoi.gov.vn/chidaodieuhanh/Pages/thong-tin-bao-chi.aspx?CateID=0&ItemID=25228
- BHXH TP Hà Nội — Mức đóng BHTN tối đa từ 1/1/2026: https://hanoi.baohiemxahoi.gov.vn/UserControls/Publishing/News/BinhLuan/pFormPrint.aspx?UrlListProcess=%2Fcontent%2Ftintuc%2FLists%2FNews&ItemID=35866&IsTA=False
- Sở Tư pháp Hải Phòng — Tiền lương làm thêm giờ, làm việc ban đêm (NĐ 145/2020 Điều 55–57): https://pbgdpl.haiphong.gov.vn/Cong-tac-PBGDPL/Quy-dinh-ve-tien-luong-lam-them-gio-lam-viec-vao-ban-dem-94576.html

LuatVietnam:

- Áp dụng biểu thuế luỹ tiến 5 bậc từ kỳ tính thuế 2026: https://luatvietnam.vn/tin-van-ban-moi/ap-dung-bieu-thue-luy-tien-5-bac-tu-ky-tinh-thue-2026-186-106263-article.html
- Nâng ngưỡng khấu trừ thu nhập vãng lai lên 5 triệu/lần từ 01/7/2026: https://luatvietnam.vn/tin-van-ban-moi/chinh-thuc-nang-nguong-khau-tru-thue-thu-nhap-vang-lai-len-5-trieu-dong-lan-tu-01-7-2026-186-110066-article.html
- Tiền ăn giữa ca vượt 1,2 triệu mới tính thuế: https://luatvietnam.vn/thue-phi-le-phi/tien-an-giua-ca-an-trua-vuot-qua-12-trieu-dong-nguoi-lao-dong-thang-moi-tinh-vao-thu-nhap-chiu-thue-tncn-565-108017-article.html
- Tiền lương làm thêm giờ được miễn thuế: khoản nào miễn, khoản nào tính: https://luatvietnam.vn/thue-phi-le-phi/tien-luong-lam-them-gio-duoc-mien-thue-tncn-khoan-nao-duoc-mien-khoan-nao-van-phai-tinh-thue-565-112012-article.html
- Điểm mới Thông tư 87/2026/TT-BTC: https://luatvietnam.vn/thue-phi-le-phi/diem-moi-cua-thong-tu-87-2026-tt-btc-ve-thue-thu-nhap-ca-nhan-565-110114-article.html
- Mẫu 08/CK-TNCN: https://luatvietnam.vn/bieu-mau/mau-08-ck-tncn-mau-cam-ket-thue-tncn-moi-nhat-571-34450-article.html
- Mức đóng BHXH, BHYT, BHTN từ 2026: https://luatvietnam.vn/bao-hiem/tu-2026-muc-dong-bhxh-bhyt-bhtn-cua-nld-va-nsdld-duoc-tinh-nhu-the-nao-563-106906-article.html
- Người lao động nào không phải đóng BHXH bắt buộc: https://luatvietnam.vn/bao-hiem/nguoi-lao-dong-nao-khong-phai-dong-bhxh-bat-buoc-563-103597-article.html
- 10 điểm mới Luật Việc làm 2025: https://luatvietnam.vn/lao-dong-tien-luong/diem-moi-cua-luat-viec-lam-2025-562-102940-article.html
- Nghị định 161/2026/NĐ-CP (bản tiếng Anh): https://english.luatvietnam.vn/decree-no-161-2026-nd-cp-dated-may-15-2026-of-the-government-providing-for-the-base-salary-and-bonus-regime-for-cadres-civil-servants-public-emplo-434784-doc1.html
- Kinh phí công đoàn 2026: https://luatvietnam.vn/lao-dong-tien-luong/kinh-phi-cong-doan-562-109112-article.html
- Phí công đoàn tháng 7/2026: https://luatvietnam.vn/lao-dong-tien-luong/phi-cong-doan-thang-7-2026-han-dong-va-cach-dong-moi-nhat-562-110962-article.html
- Quyết định 61/QĐ-TLĐ giảm đoàn phí: https://luatvietnam.vn/tin-van-ban-moi/tu-01-7-2025-giam-muc-dong-doan-phi-cong-doan-xuong-con-05-tien-luong-186-103330-article.html
- Quy định làm thêm giờ theo BLLĐ 2019: https://luatvietnam.vn/lao-dong-tien-luong/quy-dinh-ve-lam-them-gio-moi-nhat-theo-bo-luat-lao-dong-2019-562-26925-article.html
- Văn bản hợp nhất 18/VBHN-VPQH 2026 Bộ luật Lao động: https://luatvietnam.vn/lao-dong/van-ban-hop-nhat-18-vbhn-vpqh-2026-hop-nhat-bo-luat-lao-dong-426612-d5.html

Thư viện Pháp luật (một số trang chặn truy cập tự động ngày tra cứu, dùng để đối chiếu tiêu đề):

- Nghị quyết 110/2025/UBTVQH15 nâng giảm trừ gia cảnh: https://thuvienphapluat.vn/chinh-sach-phap-luat-moi/vn/ho-tro-phap-luat/chinh-sach-moi/97939/nghi-quyet-110-2025-nang-muc-giam-tru-gia-canh-len-15-5-trieu-dong-thang-muc-luong-phai-dong-thue-tncn-2026
- Biểu thuế TNCN luỹ tiến 2026 (5 bậc): https://thuvienphapluat.vn/chinh-sach-phap-luat-moi/vn/ho-tro-phap-luat/chinh-sach-moi/100277/bieu-thue-tncn-luy-tien-2026-bieu-thue-5-bac
- Nghị định 253/2026/NĐ-CP: https://thuvienphapluat.vn/van-ban/Thue-Phi-Le-Phi/Nghi-dinh-253-2026-ND-CP-huong-dan-Luat-Thue-thu-nhap-ca-nhan-699193.aspx
- Thông tư 87/2026/TT-BTC: https://thuvienphapluat.vn/van-ban/Thue-Phi-Le-Phi/Thong-tu-87-2026-TT-BTC-huong-dan-Luat-Thue-thu-nhap-ca-nhan-Nghi-dinh-253-2026-ND-CP-713265.aspx
- Mức trần đóng BHXH, BHYT, BHTN từ 1/7/2026: https://thuvienphapluat.vn/chinh-sach-phap-luat-moi/vn/ho-tro-phap-luat/tu-van-phap-luat/113885/muc-tran-dong-bhxh-bhyt-bhtn-tu-1-7-2026
- Nghị định 161/2026/NĐ-CP lương cơ sở 2.530.000 đ: https://thuvienphapluat.vn/lao-dong-tien-luong/chinh-thuc-muc-luong-co-so-2530000-dongthang-co-hieu-luc-tu-01072026-theo-nghi-dinh-161-2026-ndcp-60004.html
- Quy định tiền lương làm thêm giờ, làm việc ban đêm 2026: https://thuvienphapluat.vn/chinh-sach-phap-luat-moi/vn/ho-tro-phap-luat/tu-van-phap-luat/105832/quy-dinh-ve-tien-luong-lam-them-gio-lam-viec-vao-ban-dem-voi-nguoi-lao-dong-nam-2026
- Khấu trừ lương không quá 30 %: https://thuvienphapluat.vn/lao-dong-tien-luong/muc-khau-tru-tien-luong-hang-thang-khong-duoc-qua-30-tien-luong-dung-khong-42357.html

Nguồn thứ cấp dùng để đối chiếu (không dùng làm căn cứ duy nhất):

- EY Việt Nam — Tin nhanh Luật Thuế TNCN 109/2025/QH15: https://www.ey.com/vi_vn/technical/tax/tax-and-law-updates/luat-thue-thu-nhap-ca-nhan-109-2025-qh15
- MISA SME — Nghị định 253 về thuế TNCN, 10 điểm mới: https://sme.misa.vn/349075/nghi-dinh-253-ve-thue-tncn/
- MISA meInvoice — Nghị định 253/2026: https://www.meinvoice.vn/tin-tuc/48401/nghi-dinh-253-nd-cp/
- eInvoice — 10 điểm mới Nghị định 253/2026: https://einvoice.vn/tin-tuc/10-diem-moi-noi-bat-cua-nghi-dinh-253-2026-nd-cp
- Lạc Việt — Tiền lương đóng BHXH 2026: https://lacviet.vn/tien-luong-dong-bhxh/
