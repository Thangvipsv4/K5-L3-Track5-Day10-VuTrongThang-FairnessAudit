# Kiểm định công bằng DriverFast · Lab 10

> Điền sau từng bước của Lab. Số liệu chép từ `ket-qua/v1-cong-bang.md`, `ket-qua/v2-cong-bang.md`. Mã viết hoa chép đúng.
> Chạy `python3 scripts/kiem_kiem_dinh.py`.

## 1. Mô hình gốc

- Độ chính xác v1: 0.708
- Nhóm và chỉ số đáng lo nhất: khu vực, DI 0.47. Trong 192 hồ sơ tỉnh lân cận, tỷ lệ duyệt là 0.29.

## 2. Chỉ số công bằng

- Chỉ số chính (DP, DI, EO, EODDS hoặc PP): DI
- Ngưỡng chấp nhận: 0.80 trên cả ba chiều
- Vì sao chọn chỉ số này cho DriverFast: Tuyển dụng mở cơ hội sinh kế. DI đo trực tiếp khả năng tiếp cận mà không lấy quyết định cũ của nhân viên làm chuẩn năng lực. Dùng bốn phần năm làm ngưỡng sàng lọc, đồng thời báo cáo EO, EOdds và PP.

## 3. Giảm thiểu

- Cách (BO_BIEN, TRONG_SO hoặc NGUONG_NHOM; nhiều cách nối bằng ;): BO_BIEN
- Lệnh đã chạy: scripts/huan_luyen.py --ten v2 --cau-hinh ngay-10/dac-trung-v2.txt
- Chỉ số chính trước (v1) và sau (v2), theo từng nhóm: Giới 0.85 → 1.00, tuổi 0.78 → 0.87, khu vực 0.47 → 0.96.
- Độ chính xác v2: 0.690
- Đánh đổi: Độ chính xác giảm 0.018. Chênh EO tuổi tăng 0.03 → 0.16, EOdds tuổi 0.15 → 0.16, PP tuổi 0.04 → 0.11 và PP khu vực 0.01 → 0.21.


### Kiểm tra thêm hai phương án trên cùng hai đặc trưng

| Thử nghiệm | Độ chính xác | DI giới | DI tuổi | DI khu vực |
|---|---:|---:|---:|---:|
| --trong-so khu_vuc | 0.689 | 0.99 | 0.87 | 0.97 |
| --nguong khu_vuc:TINH_LAN_CAN=0.40 | 0.680 | 0.99 | 0.91 | 0.81 |

Giữ ngưỡng chung và hai đặc trưng cho v2 vì cấu hình này đã đạt ngưỡng DI đã đăng ký. Ngưỡng riêng sử dụng nơi ở khi ra quyết định, cần Pháp chế xem xét trước khi cân nhắc áp dụng.

## 4. Giải thích

- Hồ sơ (mã một hồ sơ v2 từ chối): H00903
- Hai lý do chính, viết cho ứng viên: Điểm thi kéo kết quả xuống. Hồ sơ không có vi phạm, nhưng ưu điểm này chưa đủ để bù phần điểm thi.
- Điều gì sẽ đổi kết quả: Nếu thi lại và đạt thêm mười một điểm, với hồ sơ còn lại như cũ, bạn sẽ vượt mức duyệt.

## 5. Đề xuất cho Ủy ban

- Đề xuất (DUYET, DUYET_CO_DIEU_KIEN hoặc TRA_LAI): TRA_LAI
- Điều kiện hoặc việc còn phải làm: Trưởng phòng Tuyển dụng bố trí người xét lại và kênh khiếu nại. Đơn vị kiểm định lấy nhãn năng lực độc lập, kiểm tra kinh nghiệm bỏ trống và lấy thêm mẫu nhóm nhỏ. DPO cập nhật đánh giá tác động trước khi trình Ủy ban phê duyệt lại.

