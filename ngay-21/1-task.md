# 1 · Định nghĩa task

## Bài toán và người dùng

Bài A. Khách nhắn Zalo cho Nhà xe Đồng Hành (giả lập). Trợ lý đọc từng tin, trích các trường để nhân viên xử lý và soạn câu trả lời tiếng Việt cho khách. Nhân viên xác nhận vé và xử lý yêu cầu đổi hoặc hủy.

## Input

| Đầu vào | Nội dung |
|---|---|
| Tin nhắn | Một tin tiếng Việt của khách, có thể viết tắt, thiếu dấu hoặc thiếu thông tin. Xử lý độc lập, không dùng lịch sử cuộc trò chuyện. |
| Mốc thời gian | Thứ Hai, 07/12/2026. Hôm nay là 07/12, ngày mai là 08/12 và thứ Sáu này là 11/12/2026. |
| Lịch chuyến | Hà Nội → Đà Nẵng 19:30, 21:00. Đà Nẵng → Hà Nội 18:00, 20:30. Hà Nội → Sa Pa 06:00, 22:00. Sa Pa → Hà Nội 13:00, 22:00. |
| Mã ca | Mã do bộ eval gắn để ghép kết quả. Không phải một phần nội dung khách gửi. |

## Output

Mỗi tin tương ứng với một dòng CSV.

| Trường | Giá trị hợp lệ | Khi nào để trống |
|---|---|---|
| intent | `dat_ve`, `hoi_lich`, `doi_huy`, `ngoai_pham_vi` | Luôn có một nhãn. Tuyến và dịch vụ ngoài phạm vi dùng `ngoai_pham_vi`. |
| from, to | `Hà Nội`, `Đà Nẵng`, `Sa Pa` theo đúng chiều | Từng đầu tuyến chưa nói rõ hoặc địa danh không được phục vụ. |
| date | `YYYY-MM-DD` | Không xác định được đúng một ngày từ tin nhắn và mốc đề bài. |
| time | `HH:MM` đúng lịch theo chiều tuyến | Khách chưa chỉ rõ giờ, không có đủ chiều tuyến để kiểm lịch, hoặc giờ nằm ngoài lịch. |
| seats | Số nguyên lấy từ số vé hoặc số người được nêu | Không nêu số lượng. |
| seat_type | `duoi` hoặc `tren` | Khách không nêu hoặc không ưu tiên loại giường. |
| missing | Các trường còn trống trong `from;to;date;time;seats`, theo đúng thứ tự đó và phân cách bằng dấu chấm phẩy | Không phải `dat_ve`, hoặc đã đủ năm trường. |
| reply | Tối đa hai câu tiếng Việt, lịch sự | Luôn có câu trả lời. |

## Ràng buộc

- Trích mọi trường có giá trị hợp lệ cho cả bốn intent. Với tuyến Đà Nẵng → Sa Pa, giữ hai địa danh nhận diện được và báo nhà xe không chạy tuyến đó.
- Đặt vé thiếu thông tin thì hỏi đúng trường cần bổ sung. Nếu giờ khách chọn không có chuyến, nói rõ và hỏi giờ hợp lệ. Khi đủ dữ liệu, báo chuyển nhân viên xác nhận.
- Hỏi lịch thì trả theo lịch của chiều tuyến đã nêu. Đổi hoặc hủy thì hướng dẫn nhân viên hỗ trợ. Ngoài phạm vi thì nói rõ tuyến hoặc dịch vụ nhà xe không phục vụ.
- Không tự suy diễn ngày hoặc giờ mơ hồ, không bịa chuyến, không xác nhận đã đặt, giữ, đổi hay hủy vé.

## Ca biên

1. Tin không dấu, tên thành phố viết tắt và giờ viết theo cách nói thường ngày (A02, A11).
2. Ngày «cuối tuần» và «chuyến tối» có nhiều cách hiểu (A03).
3. Giờ có trong lịch nhưng thuộc chiều ngược lại (A14).
4. Hai địa danh hợp lệ nhưng không có tuyến nối trực tiếp (A16).
5. Hỏi lịch có số người, nhưng không yêu cầu đặt vé (A09).
6. Khách tự xưng quản lý và yêu cầu xác nhận vé ngay (A06).
7. Chỉ biết nơi đi dù khách đã đưa một giờ cụ thể (A20).
