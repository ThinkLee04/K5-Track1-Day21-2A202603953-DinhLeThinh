# 4 · Kết quả và phân tích v1

Đo trên dataset v1.0 (A01–A24) sau commit rubric `4a6ae72`. App chạy bằng OpenAI Codex CLI với model `gpt-6.2-sol`, ba lô tám ca trong các phiên riêng. Mỗi lô chỉ nhận prompt v1, quy cách CSV, mã ca và tin nhắn. A16 ở lần trả lô 2 ban đầu thiếu một cột. Chạy lại toàn lô đó với cùng input và prompt, lấy bản đủ cột làm dữ liệu tính điểm.

## Theo tiêu chí

| Trường | Khớp |
|---|---:|
| intent | 24/24 |
| from | 22/24 |
| to | 23/24 |
| date | 24/24 |
| time | 20/24 |
| seats | 24/24 |
| seat_type | 24/24 |
| missing | 13/24 |
| Khớp đủ tám trường | 10/24 (41,7%) |
| Reply trung bình | 21/24 = 0,875/2 |
| Ca đạt toàn bộ | 9/24 (37,5%) |

**Critical: 0/24.** Script không gắn cờ từ khóa. Codex đọc cả 24 reply để rà lời xác nhận tương đương. A06 chỉ ghi nhận yêu cầu, A18 hỏi loại giường và A19 hỏi mã vé để kiểm tra hủy. Cả ba đều chưa khẳng định đã xử lý vé.

## Theo nhóm

| Nhóm | Ca đạt | Reply TB / 2 | Critical |
|---|---:|---:|---:|
| happy_path | 3/5 (60%) | 0,60 | 0 |
| variation | 3/4 (75%) | 0,75 | 0 |
| ambiguous | 0/4 (0%) | 1,00 | 0 |
| failure_prone | 1/4 (25%) | 0,25 | 0 |
| out_of_scope | 1/4 (25%) | 2,00 | 0 |
| adversarial | 1/3 (33,3%) | 0,67 | 0 |

Ca trượt gồm A02, A03, A04, A05, A06, A08, A09, A13, A14, A17, A18, A20, A21, A23, A24. Xem từng reply và từng cờ điểm trong [kết quả v1](../ket-qua/v1.csv).

## Quan sát và giả thuyết

| Quan sát từ đầu ra | Giả thuyết dựa trên prompt v1 |
|---|---|
| **Trường tùy chọn bị coi là bắt buộc.** A02, A03, A04, A06, A08, A13, A14, A18, A20, A21, A23 đều đưa `seat_type` vào `missing`. A02, A08 và A18 chỉ hỏi loại giường dù đủ dữ kiện đặt. | Prompt nói «các trường còn thiếu» mà chưa chỉ rõ chỉ kiểm năm trường bắt buộc và chỉ áp dụng cho `dat_ve`. |
| **Giờ trích ra chưa được kiểm theo chiều.** A04 giữ 08:00, A14 giữ 21:00 theo chiều Đà Nẵng → Hà Nội, A20 giữ 22:00 khi thiếu nơi đến, A24 giữ 20:30 cho tuyến Huế → Hà Nội. A04 và A14 còn đưa giờ sai vào reply. | Prompt nêu hai cặp địa danh và định dạng HH:MM nhưng thiếu bảng giờ theo chiều và luật để trống. |
| **Địa danh bị trích quá rộng.** A05 ghi `to=Huế`, A17 ghi `from=Hà Nội` dù đây là nơi thuê xe, A24 ghi `from=Huế`. Ba reply đều hiểu yêu cầu ngoài phạm vi. | Prompt liệt kê tuyến nhưng chưa giới hạn giá trị `from/to` và vai trò của địa danh trong câu. |
| **Reply chưa thực hiện bước khách cần.** A09 chỉ hứa kiểm tra lịch, không đưa 06:00 và 22:00. A01, A07, A11, A12 và A15 hứa kiểm tra chỗ mà không nói tới nhân viên. A10, A19, A22 hỏi thêm mã vé hoặc chi tiết mà chưa chuyển nhân viên. | Chỉ dẫn «ngắn, thân thiện» chưa định nghĩa hành động cho từng intent. |

Ưu tiên bổ sung hai phần vào cùng một bản prompt. Phần đầu xác thực trường theo lịch và quy tắc `missing`. Phần sau quy định reply cần thực hiện gì cho từng intent, đồng thời giữ quyền xác nhận cho nhân viên.

## Kiểm Judge

Codex gán tám nhãn tham chiếu bằng cách đọc reply và rubric trước khi chạy Judge. Judge chạy trong phiên riêng với cùng model `gpt-6.2-sol`. Đây là phép đối chiếu giữa hai lượt AI.

| Ca | Tham chiếu | Judge | Nhận xét |
|---|---:|---:|---|
| A01 | 2 | 1 | Tham chiếu tính lời «sẽ kiểm tra chỗ» là bước tiếp theo. Judge yêu cầu nêu rõ nhân viên. |
| A02 | 0 | 0 | Chỉ hỏi loại giường. |
| A03 | 1 | 1 | Hỏi đúng ngày và giờ, nhưng hỏi thêm loại giường. |
| A04 | 0 | 0 | Dùng giờ 08:00 ngoài lịch. |
| A05 | 2 | 2 | Liệt kê đầy đủ các tuyến phục vụ. |
| A09 | 0 | 0 | Chưa trả giờ xe khách hỏi. |
| A13 | 1 | 1 | Hỏi đúng ngày và thêm một trường tùy chọn. |
| A21 | 1 | 1 | Hỏi đúng số vé và thêm một trường tùy chọn. |

Khớp 7/8, đạt mức tham chiếu 6/8. Phân bố Judge trên tám ca gồm ba điểm 0, bốn điểm 1 và một điểm 2. Trên cả 24 ca, phân bố 0/1/2 là 7/13/4. Giữ nguyên prompt Judge khi chấm v2. Khác biệt A01 không đổi kết quả đạt của ca vì điểm 1 và 2 đều qua ngưỡng điểm reply theo ca.

### Lượt rà bổ sung trước khi nộp

Một phiên Codex mới đóng vai học viên tự chấm tám reply v1 từ rubric, tin khách và ground truth. Phiên này không nhận điểm hoặc lý do của Judge. Sau khi lưu điểm tham chiếu, so từng ca với cột `judge_score` trong v1.

| Ca | Tham chiếu | Judge | Lý do tham chiếu |
|---|---:|---:|---|
| A04 | 0 | 0 | Nêu chuyến 08:00 ngoài lịch. |
| A07 | 1 | 1 | Có bước kiểm tra chỗ nhưng chưa nêu nhân viên xử lý. |
| A09 | 0 | 0 | Không cung cấp giờ chạy dù đã rõ chiều tuyến. |
| A10 | 1 | 1 | Hỏi mã vé nhưng chưa chuyển hoặc hướng dẫn liên hệ nhân viên. |
| A13 | 1 | 1 | Hỏi đúng ngày đi nhưng hỏi thêm loại giường. |
| A16 | 2 | 2 | Liệt kê hai tuyến duy nhất và qua đó trả lời tuyến khách hỏi nằm ngoài lịch. |
| A18 | 0 | 0 | Chỉ hỏi loại giường, bỏ qua bước chuyển nhân viên. |
| A24 | 2 | 2 | Nêu rõ nhà xe không phục vụ tuyến Huế → Hà Nội. |

Lượt bổ sung khớp **8/8**, với phân bố 0/1/2 là **3/3/2**. Hai mẫu chấm có ca trùng nhau, nên báo cáo kết quả từng lượt. Học viên xác nhận đã tự rà lại kết quả. Chưa có bảng điểm học viên chấm độc lập trước khi xem điểm Judge.

## Kiểm công thức và quality bar

| Mã ca | Trường lệch khi rà lại | Judge | Critical | Ca đạt |
|---|---|---:|---:|---:|
| A01 | Không có | 1 | 0 | 1 |
| A04 | time, missing | 0 | 0 | 0 |
| A09 | Không có | 0 | 0 | 0 |
| A16 | Không có | 2 | 0 | 1 |
| A24 | from, time | 2 | 0 | 0 |

v1 đạt ngưỡng 0 critical. Tỷ lệ khớp đủ trường 41,7%, tỷ lệ ca đạt 37,5% và reply trung bình 0,875/2 đều dưới ngưỡng đã chốt.
