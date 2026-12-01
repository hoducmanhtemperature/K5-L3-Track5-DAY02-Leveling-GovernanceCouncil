# Chính sách sử dụng và chia sẻ dữ liệu chuyến đi

- **Tầng quy tắc:** Chính sách (trả lời: điều gì phải đúng, ai chịu trách nhiệm)
- **Soạn:** Hội đồng dữ liệu (Chủ tịch hội đồng dữ liệu chịu trách nhiệm trình)
- **Phê duyệt và ban hành (một người ký):** Tổng giám đốc (Ban chỉ đạo dữ liệu)
- **Thi hành:** Trưởng khối Vận hành (owner bảng chuyến đi), Steward dữ liệu chuyến đi, Trưởng Data Engineering (custodian, chỉ làm theo quyết định)
- **Giám sát:** DPO; Văn phòng governance giữ sổ quyết định và theo dõi thực hiện (không ký)
- **Căn cứ:** Luật 91/2025/QH15 (Điều 7 khoản 6, Điều 9 khoản 2, Điều 15 khoản 2 điểm b, Điều 21 khoản 1, Điều 31); Nghị định 356/2025/NĐ-CP (Điều 4)
- **Ngày hiệu lực:** 2027-01-01 · **Ngày rà soát:** 2027-07-01

## 1. Phạm vi

Áp dụng cho mọi dữ liệu chuyến đi có thể xác định một hành khách (tên, số điện thoại, điểm đón, điểm trả, giờ đi, lịch sử chuyến) và mọi nhân sự, đối tác tiếp cận dữ liệu này.

## 2. Điều phải đúng

1. **Một mục đích, một sự đồng ý.** Chỉ dùng dữ liệu cho mục đích hành khách đã được thông báo và đồng ý. Dùng cho mục đích mới (ví dụ SMS khuyến mãi) chỉ với hành khách đã bật cờ đồng ý tương ứng.
2. **Cấm mua bán.** Không bán, không nhận tiền trên đầu bản ghi để cung cấp dữ liệu cá nhân cho bất kỳ bên nào.
3. **Đưa dữ liệu ra ngoài công ty** chỉ khi có đồng ý riêng của hành khách cho bên nhận, hợp đồng bảo vệ dữ liệu, và quyết định của tầng Hội đồng dữ liệu.
4. **Dùng trong công ty** do owner của mảng quyết định và ký; hội đồng và DPO là C. Ưu tiên tạo phân khúc trong công cụ, không xuất bảng thô.
5. **Dữ liệu vị trí lặp lại** (điểm đón, điểm trả) coi là nhạy cảm cho đến khi DPO xác nhận bằng văn bản khác; phải có đánh giá tác động (DPIA) trước khi dùng cho mục đích mới.
6. Mọi quyết định theo chính sách này ghi biên bản có đúng một chức danh ký.

## 3. Trách nhiệm

| Việc | R (làm) | A (ký) |
|---|---|---|
| Duyệt dùng dữ liệu trong công ty | Steward, Marketing | Trưởng khối Vận hành |
| Duyệt chia sẻ ra ngoài | DPO, Pháp chế | Chủ tịch hội đồng dữ liệu |
| Lập DPIA | DPO | Chủ tịch hội đồng dữ liệu |
| Thực thi kỹ thuật | Trưởng Data Engineering | Trưởng khối Vận hành |
| Sửa đổi chính sách | Hội đồng dữ liệu | Tổng giám đốc |

## 4. Đo tuân thủ

| Chỉ số | Ngưỡng | Người đọc | Tần suất | Người hành động khi vượt ngưỡng |
|---|---|---|---|---|
| Tỷ lệ SMS gửi tới hành khách chưa đồng ý | 0% | DPO | Hằng tuần | Trưởng khối Vận hành dừng chiến dịch trong 24 giờ |
| Số bản ghi cá nhân xuất ra ngoài không có quyết định hội đồng | 0 | DPO | Hằng tháng | Chủ tịch hội đồng dữ liệu mở điều tra trong 5 ngày làm việc |
| Khiếu nại tin nhắn quảng cáo | Tối đa 20 lượt/tháng | Trưởng khối Vận hành | Hằng tuần | Trưởng Marketing tạm dừng gửi |
| Dự án dùng dữ liệu mới có DPIA trước khi chạy | 100% | Văn phòng governance | Mỗi hai tuần (họp hội đồng) | Chủ tịch hội đồng dữ liệu hoãn dự án |

## 5. Xử lý vi phạm và leo thang

Vi phạm chưa khắc phục sau 14 ngày hoặc cần ngân sách khắc phục được leo thang lên Ban chỉ đạo (Tổng giám đốc) trong kỳ họp quý gần nhất.
