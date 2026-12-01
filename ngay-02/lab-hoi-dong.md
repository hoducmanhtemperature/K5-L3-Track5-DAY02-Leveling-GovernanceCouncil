# Ngày 2 · Lab 2 · Phiên hội đồng dữ liệu

Nhóm 1 · ngày 2026-12-01 · ví dụ hư cấu ở CaseCo, hồ sơ đề xuất MKT-07.

## Phân vai

| Vai | Người giữ vai |
| --- | --- |
| Chủ tịch hội đồng (trưởng văn phòng governance) | @ten-github |
| Trưởng Marketing | @ten-github |
| Trưởng khối Vận hành (owner dữ liệu chuyến đi) | @ten-github |
| Steward dữ liệu chuyến đi | @ten-github |
| DPO (nhân sự bảo vệ dữ liệu cá nhân) | @ten-github |
| Trưởng Data Engineering (custodian) | @ten-github |
| Quan sát viên | @ten-github |

## Ghi chép phiên họp

- **Chủ tịch** (mở phiên, đọc nghị trình và quy chế): Nêu mục tiêu chốt quyết định trong 20 phút, mỗi quyết định đúng một chức danh ký (A). Nhắc lại quy chế CaseCo: dùng dữ liệu trong công ty do owner của mảng quyết (hội đồng cho ý kiến); chia sẻ dữ liệu ra ngoài công ty do hội đồng quyết; nếu không chốt được hoặc cần ngân sách thì leo thang lên ban chỉ đạo. Ghi chú nhóm 1 thành viên đóng toàn bộ 7 vai theo từng thẻ vai.
- **Trưởng Marketing** (trình bày hai phần của đề xuất): Đề nghị duyệt gộp cả hai phần MKT-07 hôm nay để triển khai từ 15/12. Phần A gửi SMS khuyến mãi theo tuyến lặp lại (điểm đón, điểm trả, giờ đi, SĐT) nhằm đạt KPI tăng 10% chuyến lặp lại quý I/2027. Phần B gửi tên, SĐT, ngày đón của khách đi sân bay từ 2 lần/tháng cho đối tác bảo hiểm du lịch, thu 15.000 đồng/khách để bù chi phí khuyến mãi.
- **Steward** (dữ liệu có dùng được không): Báo cáo ba vấn đề dữ liệu chuyến đi: (1) 7% số điện thoại đang sai định dạng; (2) trường "đồng ý nhận khuyến mãi" mới có từ 3/2026 và chỉ khoảng 55% hành khách đã bật; (3) điểm đón và điểm trả lặp lại có thể làm lộ địa chỉ nhà và nơi làm việc của hành khách. Không có cờ đồng ý cho việc chia sẻ ra bên thứ ba.
- **DPO** (căn cứ pháp lý cho từng phần): Phần B có hai tín hiệu leo thang nghiêm trọng (dữ liệu rời công ty và rủi ro pháp lý): thu 15.000 đồng/khách vi phạm trực tiếp Điều 7 khoản 6 Luật 91/2025/QH15 cấm mua, bán dữ liệu cá nhân; đồng thời vi phạm Điều 9 khoản 2 và Điều 15 khoản 2 điểm b vì chưa có sự đồng ý hợp lệ cho bên thứ ba. Phần A dùng dữ liệu cho mục đích mới vẫn cần thông báo rõ, lọc cứng tập đã đồng ý theo Điều 9 khoản 2, lập DPIA theo Điều 21 khoản 1, tuân thủ Điều 31 về dữ liệu vị trí và xác nhận bằng văn bản phạm vi áp dụng Điều 4 Nghị định 356/2025/NĐ-CP đối với lịch sử chuyến đi lặp lại.
- **Data Engineering** (phương án kỹ thuật): Giữ vai trò custodian, không quyết thay nghiệp vụ. Xác nhận với Phần A có thể tạo phân khúc trực tiếp ngay trong công cụ SMS, lọc cứng chỉ lấy hành khách đã bật đồng ý, không cần xuất bảng thô ra ngoài; thời gian triển khai khoảng 3 ngày.
- **Owner (trưởng khối Vận hành)** (ý kiến của owner): Ủng hộ mục tiêu tăng trưởng của Phần A nhưng không gánh rủi ro thay Marketing sau khi tháng trước đã nhận 40 khiếu nại về tin nhắn quảng cáo không mong muốn. Chỉ chấp thuận Phần A nếu lọc cứng tập đã bật đồng ý, làm sạch SĐT sai định dạng, hoàn tất DPIA và có ngưỡng dừng khi khiếu nại vượt 20 lượt/tháng. Không đồng ý xuất dữ liệu cho đối tác ở Phần B.
- **Cả hội đồng** (thảo luận; chủ tịch hỏi từng người): Phiên họp đổi hướng từ ý định duyệt gộp sang tách làm hai biên bản ở hai tầng khác nhau sau lập luận pháp lý của DPO về Điều 7 khoản 6 Luật 91/2025/QH15 cho Phần B và xác nhận kỹ thuật không xuất bảng thô của Data Engineering cho Phần A. Thống nhất Phần A không có tín hiệu leo thang bắt buộc nên trả về tầng Owner; Phần B có dữ liệu rời công ty và rủi ro pháp lý nghiêm trọng nên quyết ở tầng Hội đồng dữ liệu và bác bỏ cơ chế bán danh sách.
- **Chủ tịch chốt:** Phần A: Chấp thuận có điều kiện ở tầng Owner, do Trưởng khối Vận hành ký (biên bản 0002, xem lại 2027-03-15). Phần B: Từ chối ở tầng Hội đồng dữ liệu, do Chủ tịch hội đồng dữ liệu ký (biên bản 0003, xem lại 2027-06-01).

## Hai quyết định

- Phần A: `capstone/quyet-dinh/0002-sms-khuyen-mai-theo-tuyen.md`, người ký: Trưởng khối Vận hành
- Phần B: `capstone/quyet-dinh/0003-chia-se-doi-tac-bao-hiem.md`, người ký: Chủ tịch hội đồng dữ liệu

## RACI 5 quyết định

| Quyết định | TGĐ | CT HĐ | TK VH | TK TC | MKT | Steward | DPO | DE |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Đổi hệ số cước theo tuyến |  | I | A | C | I | C |  | R |
| Đổi đơn vị tiền hoặc cách tổng hợp doanh thu theo kênh | I | A | C | R | C | C |  | R |
| Dùng số điện thoại hành khách cho SMS khuyến mãi |  | C | A |  | R | C | C | R |
| Chia sẻ dữ liệu chuyến đi cho đối tác bên ngoài | I | A | C |  | R | C | C | C |
| Mua công cụ catalog 2 tỷ đồng mỗi năm | A | R | I | C | I | C | C | C |

TGĐ tổng giám đốc · CT HĐ chủ tịch hội đồng dữ liệu · TK VH, TK TC trưởng khối Vận hành, Tài chính · MKT trưởng Marketing · Steward steward của mảng · DE trưởng Data Engineering.

## Phiếu chấm của quan sát viên

| Tiêu chí | Điểm | Ghi chú |
| --- | --- | --- |
| Tách đúng hai tầng | 2 | Phần A đặt tầng Owner (nội bộ, 1 owner), Phần B đặt tầng Hội đồng dữ liệu (dữ liệu rời công ty, rủi ro pháp lý), nêu đủ 4 tín hiệu leo thang. |
| Mỗi quyết định một người ký | 2 | Biên bản 0002 do Trưởng khối Vận hành ký (A); biên bản 0003 do Chủ tịch hội đồng dữ liệu ký (A); không ghi tập thể hay DE. |
| Căn cứ pháp lý cho Phần B | 2 | Trích rõ Điều 7 khoản 6 (cấm mua, bán dữ liệu cá nhân), Điều 2, 9, 15, 21, 31 Luật 91/2025/QH15 và Điều 4 Nghị định 356/2025/NĐ-CP kèm giải thích. |
| Điều kiện cho Phần A | 2 | Có 4 điều kiện kiểm tra được (ai làm, thước đo, ngưỡng, hạn) và ngày xem lại cụ thể 2027-03-15. |
| RACI 5 quyết định | 2 | Cả 5 dòng đúng 1 chữ A khớp tầng quyết định, không giao A cho DE. |
| Tổng | 10/10 | |
