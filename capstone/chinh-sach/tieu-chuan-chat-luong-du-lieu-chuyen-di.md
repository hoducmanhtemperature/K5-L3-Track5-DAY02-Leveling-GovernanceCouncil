# Tiêu chuẩn chất lượng và định dạng dữ liệu chuyến đi

- **Tầng quy tắc:** Tiêu chuẩn (cụ thể, đo được)
- **Phê duyệt (một người ký):** Chủ tịch hội đồng dữ liệu
- **Thi hành:** Steward dữ liệu chuyến đi (định nghĩa, kiểm tra), Trưởng Data Engineering (cài đặt kiểm tra tự động)
- **Owner:** Trưởng khối Vận hành
- **Thuộc chính sách:** [chinh-sach-su-dung-du-lieu-chuyen-di.md](chinh-sach-su-dung-du-lieu-chuyen-di.md)
- **Ngày hiệu lực:** 2027-01-01 · **Ngày rà soát:** 2027-07-01

## 1. Quy tắc

| Mã | Trường | Quy tắc | Ngưỡng đạt |
|---|---|---|---|
| CL-01 | Số điện thoại | Lưu theo E.164 (ví dụ +84901234567) | Sai định dạng dưới 1% tổng bản ghi |
| CL-02 | Cờ đồng ý nhận khuyến mãi | Giá trị chỉ là có / không; không để trống với bản ghi sau 3/2026 | Trống 0% |
| CL-03 | Điểm đón | Không thiếu trong bản ghi chuyến hoàn thành | Thiếu tối đa 0,5% mỗi ngày |
| CL-04 | Giá cước | Lớn hơn hoặc bằng 0 | Vi phạm 0 bản ghi |
| CL-05 | Ngày giờ | UTC+7, định dạng ISO 8601 | Sai định dạng 0% |

## 2. Xử lý khi không đạt

1. Bản ghi sai định dạng được gắn cờ loại trừ, không xóa bản ghi gốc.
2. Trưởng Data Engineering sao lưu trước khi sửa hàng loạt, khôi phục được trong 7 ngày.
3. Số không chuẩn hóa được không đưa vào tập gửi SMS hay bất kỳ phân khúc nào.

## 3. Đo tuân thủ

| Chỉ số | Người đọc | Tần suất | Người hành động khi vượt ngưỡng |
|---|---|---|---|
| Tỷ lệ vi phạm CL-01 đến CL-05 | Steward | Hằng ngày (báo cáo tự động), tổng hợp hằng tuần | Steward mở ticket; quá 5 ngày làm việc chưa xử lý thì báo Trưởng khối Vận hành |
| Báo cáo chất lượng trình hội đồng | Chủ tịch hội đồng dữ liệu | Mỗi hai tuần | Chủ tịch hội đồng dữ liệu giao việc có hạn cho Steward hoặc Data Engineering |

## 4. Ngoại lệ

Mọi ngoại lệ cần Steward đề nghị, Trưởng khối Vận hành đồng ý bằng văn bản và Chủ tịch hội đồng dữ liệu ký, có hạn tối đa 90 ngày.
