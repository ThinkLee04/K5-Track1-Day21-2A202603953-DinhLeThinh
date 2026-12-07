# 2 · Nhật ký soát dataset

Dataset v1.0 có A01–A24. A01–A06 giữ đáp án trong mẫu và bổ sung lý do. A07–A24 mở rộng sáu nhóm. Codex đối chiếu nhãn, chiều tuyến, giờ và ngày với [đặc tả](1-task.md). Các dòng dưới ghi cách gán nhãn đã cân nhắc và giá trị chốt. Riêng A16 có một đáp án khác từ phiên đối chiếu độc lập.

| Mã ca | Giá trị cần soát | Giá trị chốt | Căn cứ |
|---|---|---|---|
| A09 | Điền một giờ hoặc thêm `missing=time` vì khách hỏi lịch | `time` và `missing` trống | Khách chưa chọn giờ, và `missing` chỉ áp dụng khi đặt vé. |
| A14 | Giữ `time=21:00` theo lời khách | `time` trống, `missing=time` | 21:00 chỉ chạy theo chiều Hà Nội → Đà Nẵng. |
| A16 | Phiên đối chiếu trả `hoi_lich` | `ngoai_pham_vi`, giữ Đà Nẵng và Sa Pa ở hai đầu tuyến | Tuyến khách hỏi không được phục vụ dù từng địa danh có trong lịch. |
| A17 | Điền `from=Hà Nội` từ địa điểm thuê xe | `from` trống | «Ở Hà Nội» chỉ nơi thuê, không chỉ điểm đi của chuyến. |
| A20 | Giữ `time=22:00` vì có tuyến chạy giờ đó | `time` trống, `missing=to;time` | Chưa thể kiểm giờ theo chiều tuyến cụ thể. |
| A21 | Điền `seats=1` vì khách dùng «em» | `seats` trống, `missing=seats` | Đại từ chỉ người nói không xác định số người đi. |
| A23 | Chọn Chủ nhật 13/12 | `2026-12-20` | Ngày 13/12 thuộc tuần hiện tại. Chủ nhật của tuần bắt đầu 14/12 là 20/12. |

## Soát chéo năm ca

Ở lượt đầu, một phiên Codex riêng chỉ nhận đặc tả và input A09, A14, A16, A20, A23. Bốn ca khớp cả tám trường. A16 khớp bảy trường, khác `intent`. Giữ `ngoai_pham_vi` theo quy tắc tuyến ngoài lịch của bài A.

## Rà lại trước khi nộp

Codex thực hiện hai lượt độc lập theo yêu cầu của học viên. Mỗi lượt chỉ nhận đặc tả và tin nhắn khách, tự điền tám trường rồi mới đối chiếu với CSV.

- Lượt rà toàn bộ khớp **26/26 ca**, tương ứng **208/208 trường**. Giữ nguyên ground truth.
- Lượt Codex đóng vai người soát chéo trong một phiên riêng khớp **5/5 ca**. A16 được kiểm lại vì lượt đầu từng bất đồng. Hai ca bổ sung của v1.1 đều có trong mẫu.

| Ca | Kết quả rà | Căn cứ |
|---|---|---|
| A12 | 8/8 trường khớp | Thứ Năm là 10/12/2026, 06:00 đúng chiều Hà Nội → Sa Pa và `01` chuẩn hóa thành `1`. |
| A16 | 8/8 trường khớp | Giữ hai địa danh hợp lệ và gán `ngoai_pham_vi` vì nhà xe không chạy Đà Nẵng → Sa Pa. |
| A20 | 8/8 trường khớp | Thiếu điểm đến nên chưa thể kiểm 22:00 theo chiều tuyến. `missing=to;time`. |
| A25 | 8/8 trường khớp | Hai chuyến đều hợp lệ nhưng khách chưa chọn. `time` trống và `missing=time`. |
| A26 | 8/8 trường khớp | Đủ dữ kiện đặt vé. Nhân viên vẫn cần xác nhận, dù khách yêu cầu báo đã có tên trong danh sách. |

Codex thực hiện hai lượt đối chiếu trên. Học viên xác nhận đã tự rà lại kết quả. Chưa có xác nhận về lượt soát chéo với bạn cùng lớp.

## Quy ước cho ca mơ hồ

Ghi rõ trong task cách xử lý thời gian khi thiếu chiều tuyến (A20), địa danh đóng vai trò khác đầu tuyến (A17) và tuyến nối giữa hai địa danh hợp lệ nhưng ngoài lịch (A16). Sau khi so sánh hai prompt, A25–A26 được thêm vào dataset v1.1 để chạy ở vòng sau.
