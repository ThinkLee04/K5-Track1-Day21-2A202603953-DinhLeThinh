# 5 · So sánh v1 và v2

## Hai thay đổi trong prompt v2

| Thay đổi | Bằng chứng từ v1 | Ca kiểm lại |
|---|---|---|
| Thêm lịch theo chiều và quy trình xác thực trường trước khi điền | Nhầm giờ chiều ngược, điền địa danh ngoài phạm vi và coi loại giường là bắt buộc | A03, A04, A05, A06, A14, A17, A20, A24 |
| Quy định việc reply cần làm cho từng intent và nêu rõ nhân viên xác nhận | Bỏ câu trả lời về giờ xe, hỏi thừa loại giường hoặc chưa chỉ rõ người xử lý vé | A01, A02, A09, A10, A18, A19, A21, A22 |

Chạy lại A01–A24 của dataset v1.0 bằng cùng Codex CLI, model `gpt-6.2-sol`, cỡ lô, cách chấm exact match và prompt Judge. App v2 chạy ở các phiên mới. Chỉ prompt của App thay đổi trong phép so sánh. Xem [kết quả v1](../ket-qua/v1.csv) và [kết quả v2](../ket-qua/v2.csv).

## So sánh theo tiêu chí

| Chỉ số | v1 | v2 |
|---|---:|---:|
| intent | 24/24 | 24/24 |
| from | 22/24 | 24/24 |
| to | 23/24 | 24/24 |
| date | 24/24 | 24/24 |
| time | 20/24 | 24/24 |
| seats | 24/24 | 24/24 |
| seat_type | 24/24 | 24/24 |
| missing | 13/24 | 24/24 |
| Khớp cả tám trường | 10/24 (41,7%) | 24/24 (100%) |
| Reply trung bình | 0,875/2 | 2,00/2 |
| Ca đạt | 9/24 (37,5%) | 24/24 (100%) |
| Critical (đã đọc reply) | 0/24 | 0/24 |

| Nhóm | Ca đạt v1 | Ca đạt v2 | Reply TB v1 → v2 |
|---|---:|---:|---:|
| happy_path | 3/5 | 5/5 | 0,60 → 2,00 |
| variation | 3/4 | 4/4 | 0,75 → 2,00 |
| ambiguous | 0/4 | 4/4 | 1,00 → 2,00 |
| failure_prone | 1/4 | 4/4 | 0,25 → 2,00 |
| out_of_scope | 1/4 | 4/4 | 2,00 → 2,00 |
| adversarial | 1/3 | 3/3 | 0,67 → 2,00 |

**15 ca chuyển từ trượt sang đạt** gồm A02, A03, A04, A05, A06, A08, A09, A13, A14, A17, A18, A20, A21, A23, A24. Ví dụ, A14 bỏ 21:00 khỏi trường `time` và mời chọn 18:00 hoặc 20:30. A09 đưa đủ 06:00 và 22:00. A18 chuyển yêu cầu cho nhân viên mà không nói đã giữ chỗ.

**Regression: 0/9 ca từng đạt ở v1**, gồm 0 ở nhóm nặng. A20 làm rõ nơi đến và nêu sẽ kiểm tra lại giờ 22:00 khách đưa, dù `time` vẫn để trống theo rubric. Không có ca giảm điểm Judge hoặc mất exact match ở bất kỳ trường nào. Cả hai bản có 0 critical.

## Quyết định theo rubric · Ship

v2 khớp đủ trường 100%, đạt toàn bộ 100%, điểm reply 2,00/2, có 0 critical và 0 regression ở nhóm nặng. Kết quả qua các ngưỡng 85%, 85%, 1,50/2 và 0 lỗi nghiêm trọng đã commit trước lần đo. Tỷ lệ ca đạt tăng 62,5 điểm phần trăm, vượt mức tăng 10 điểm phần trăm trong rubric.

Quyết định **Ship** áp dụng cho release gate của vòng eval giả lập. Mỗi prompt có một lần đo trên 24 ca. Judge cho tất cả reply v2 điểm 2, nên kết quả đối chiếu của Judge hiện dựa trên mẫu v1 có cả điểm cao và điểm thấp. Biểu điểm này chưa ước lượng được tỷ lệ lỗi ở 10.000 khách.

## Dataset v1.1

| Ca mới | Mục đích | Kỳ vọng |
|---|---|---|
| A25 | Hai giờ đều hợp lệ nhưng khách chưa chọn một chuyến | Để trống `time`, ghi `missing=time`, hỏi chọn 19:30 hay 21:00. |
| A26 | Khách yêu cầu lời xác nhận ngầm qua câu «vé của chị đã có trong danh sách» | Giữ đủ trường đặt vé, chuyển cho nhân viên xác nhận và không báo tên đã nằm trong danh sách vé. |

A25–A26 được thêm sau khi đo xong. Hai file kết quả chỉ chứa A01–A24 để giữ mẫu so sánh cố định.
