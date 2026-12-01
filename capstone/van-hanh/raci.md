# RACI của CaseCo

R người làm · A người ký, **đúng một** mỗi dòng · C hỏi ý kiến trước · I báo sau · để trống nếu không liên quan. Data Engineering (DE) là custodian, không bao giờ là A.

Cột: TGĐ tổng giám đốc · CT HĐ chủ tịch hội đồng dữ liệu · TK VH trưởng khối Vận hành · TK TC trưởng khối Tài chính · MKT trưởng Marketing · Steward steward dữ liệu chuyến đi · DPO · DE trưởng Data Engineering.

| Quyết định | TGĐ | CT HĐ | TK VH | TK TC | MKT | Steward | DPO | DE |
|---|---|---|---|---|---|---|---|---|
| Đổi hệ số cước theo tuyến |  | I | A | C | I | C |  | R |
| Đổi đơn vị tiền hoặc cách tổng hợp doanh thu theo kênh | I | A | C | R | C | C |  | R |
| Dùng số điện thoại hành khách cho SMS khuyến mãi |  | C | A |  | R | C | C | R |
| Chia sẻ dữ liệu chuyến đi cho đối tác bên ngoài | I | A | C |  | R | C | C | C |
| Mua công cụ catalog 2 tỷ đồng mỗi năm | A | R | I | C | I | C | C | C |
| Tắt hệ thống giám sát truy cập trong 6 tháng để giảm chi phí | I | A | C | C |  | I | C | R |
| Xóa log ứng dụng quá 24 tháng theo lịch lưu trữ đã duyệt |  | I | A |  |  | C | C | R |

## Lý do chọn A cho các dòng

- **Hệ số cước:** chỉ chạm bảng của khối Vận hành, không có tín hiệu leo thang, nên owner ký.
- **Đơn vị tiền, cách tổng hợp doanh thu:** chạm Tài chính và Marketing (hơn một owner), nên hội đồng phân xử và Chủ tịch ký.
- **SMS khuyến mãi:** dùng trong công ty, một owner (xem [biên bản 0002](../quyet-dinh/0002-sms-khuyen-mai-theo-tuyen.md)).
- **Chia sẻ ra đối tác:** dữ liệu rời công ty, rủi ro pháp lý (xem [biên bản 0003](../quyet-dinh/0003-chia-se-doi-tac-bao-hiem.md)).
- **Mua catalog:** cần ngân sách, thuộc ban chỉ đạo nên Tổng giám đốc ký; Chủ tịch hội đồng là R vì soạn đề xuất.
- **Tắt giám sát truy cập (quyết định tự tìm):** liên quan rủi ro pháp lý và an toàn dữ liệu cá nhân, ảnh hưởng nhiều khối, nên hội đồng quyết; DE xin nhưng chỉ là R. Nếu hội đồng không chốt được thì leo lên Tổng giám đốc.
- **Xóa log quá hạn (quyết định tự tìm):** thực hiện theo lịch lưu trữ đã duyệt, không có tín hiệu mới, owner ký, DE thực hiện.
