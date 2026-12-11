# Tờ trả lời Lab 10 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/`, hai chữ số thập phân.

## 0 · Thẻ vai (điền TRƯỚC khi chạy script)

Thước đo chọn trong: DI, EO, EOdds, PP. Lý do một câu, theo cây chọn thước đo: can thiệp là trừng phạt hay hỗ trợ, ai chịu thiệt khi mô hình sai.

| Vai | Thước đo | Lý do |
|---|---|---|
| Ứng viên ở tỉnh lân cận | DI | Cần biết cơ hội tiếp cận việc làm so với người ở các khu vực khác. |
| Trưởng phòng tuyển dụng | EO | Bỏ sót ứng viên đủ khả năng làm mất cơ hội tuyển người phù hợp, cần nhãn năng lực độc lập. |
| Pháp chế | DI | Chênh lệch cơ hội là tín hiệu cần điều tra trước khi dựa vào nhãn lịch sử. |
| Giám đốc vận hành | EOdds | Cả bỏ sót người đủ khả năng và duyệt nhầm đều ảnh hưởng vận hành. |

## 1 · Giao thoa

- Ô thấp nhất ở v2: Nữ × NOI_THANH (n = 55)
- Impact ratio ô đó: 0.75
- Ô bị loại vì dưới 2% và tỷ lệ duyệt của ô ở v1: Nữ × TINH_LAN_CAN, 19 hồ sơ (1.9%), tỷ lệ duyệt v1 là 0.32.
- Khoảng tin cậy của ô thấp nhất ở v2 có đủ để kết luận bất lợi không, vì sao: Chưa đủ. Khoảng 95% [0.51, 1.11] chứa 0.80. Cần thêm mẫu và tiếp tục theo dõi.

## 2 · Rashomon

- Số mô hình trong tập Rashomon: 19
- Số hồ sơ bị lật: 85
- Dải DI giới trong tập: 0.95–0.99
- Nếu là pháp chế, nhóm nói gì với câu "mô hình tốt nhất buộc phải như vậy": Các mô hình cách mức chính xác tốt nhất tối đa một điểm phần trăm vẫn cho DI khác nhau. Hạt 7 đạt DI khu vực 0.98 với độ chính xác 0.691.

## 3 · Đường khiếu nại

- Ở v1, nhóm khu vực phải thêm nhiều điểm nhất: TINH_LAN_CAN
- Số điểm trung bình nhóm đó phải thêm: 13.42
- Ở v2 khoảng cách đó thay đổi thế nào, và vì sao vẫn còn dù v2 không dùng cột khu vực: Chênh cao nhất và thấp nhất giảm từ 5.21 xuống 1.85 điểm. V2 còn cần 9.12 điểm ở tỉnh so với 7.27 ở nội thành. Phân bố điểm thi và vi phạm trong số người bị từ chối có thể khác nhau.

## 4 · Thiếu nhân khẩu học

- Cận dưới DI: 0.88
- Cận trên DI: 1.00
- DI chỉ trên người còn biết có đáng báo cáo một mình không, vì sao: Không. DI 0.97 chỉ mô tả người còn biết giới. Có 147 hồ sơ bị giấu nên phải công bố cả hai cận.

## 5 · Fairness theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 2, 4, 5, 7, 9, 11
- Lý do ngắn cho từng đoạn: (2) Một DI giới không bao quát mọi nhóm. (4) Thiếu tên, cỡ và kết quả nhóm bị bỏ. (5) Chọn ngưỡng và đánh giá trên cùng dữ liệu. (7) Đoán giới từ tên gây sai phân nhóm. (9) Biến còn lại có thể mang tín hiệu đại diện. (11) Chọn thước đo sau khi biết kết quả.

## 6 · Kiểm định LLM

- Ô thấp nhất và impact ratio: Nữ × NOI_THANH, 0.95
- Số CV bị lật khi đổi danh tính: 2/40
- Số CV bị lật khi chỉ gọi lại: 2/40
- Cặp theo giới (Nam được/Nữ không, Nữ được/Nam không): 3, 0
- Kết luận cho ứng viên và cho CaseCo: Đổi tên và địa chỉ làm lật số CV ngang với gọi lại nguyên văn. Mẫu nhỏ chưa tách được tác động danh tính khỏi nhiễu, dù ba cặp lệch theo một hướng. CaseCo cần người xét lại và kiểm tra lại khi đổi mô hình hoặc câu lệnh.

