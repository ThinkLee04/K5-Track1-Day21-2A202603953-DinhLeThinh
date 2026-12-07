# Nhật ký hỗ trợ AI

Tôi đã kiểm tra toàn bộ phần việc Codex thực hiện trong bài lab, từ đặc tả và nhãn dữ liệu đến prompt, cách chấm, kết quả hai phiên bản và quyết định theo rubric.

| Việc | AI làm gì? | Học viên làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Dataset và ground truth | Codex dùng lại sáu ca đề bài, tạo thêm 18 ca và bổ sung A25–A26 sau so sánh. | Tôi rà lại các ca, nhãn kỳ vọng và lý do giữ hoặc sửa nhãn. | Lượt soát bổ sung của Codex khớp 26/26 ca. Lượt đối chiếu độc lập năm ca khớp 5/5. A16 giữ `ngoai_pham_vi` vì nhà xe không chạy tuyến đó. |
| Rubric và ngưỡng | Codex viết rubric, chạy thử năm input, chốt ngưỡng và tạo commit. | Tôi kiểm tra tiêu chí, ngưỡng chất lượng và luật Ship, Iterate, Revert. | Commit `4a6ae72` lưu rubric trước lần chạy đầy đủ v1 và trước commit kết quả. |
| Chạy App | Codex CLI `gpt-6.2-sol` chạy App qua các phiên riêng. App nhận prompt, mã ca, input và định dạng CSV. | Tôi kiểm tra cách tách phiên, việc dùng cùng model và hai file kết quả. | Cả hai bản có đủ A01–A24. Codex chạy lại một lô v1 vì A16 thiếu cột CSV. |
| Chấm reply và exact match | Phiên Judge riêng chấm reply. Python đối chiếu trường. Codex rà critical và chấm tham chiếu. | Tôi rà lại cách chấm, kết quả đối chiếu với Judge và cách đếm lỗi nghiêm trọng. | Hai lượt tham chiếu của Codex lần lượt khớp 7/8 và 8/8. Báo cáo ghi kết quả theo từng mã ca. |
| Đổi prompt và quyết định | Codex viết v2 từ lỗi v1, tổng hợp so sánh, áp dụng luật đã commit và cập nhật README. | Tôi kiểm tra lỗi nào dẫn đến mỗi thay đổi trong prompt và đối chiếu quyết định với ngưỡng đã chốt. | Tỷ lệ ca đạt tăng từ 9/24 lên 24/24. Cả hai bản có 0 critical và không có ca đạt ở v1 chuyển thành trượt ở v2. |
