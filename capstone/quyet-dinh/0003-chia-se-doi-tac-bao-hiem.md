# 0003 · Chia sẻ dữ liệu chuyến đi cho đối tác bảo hiểm

- Hồ sơ: MKT-07 · Phần B
- Ngày họp: 2026-12-01
- Tầng: Hội đồng dữ liệu
- Kết quả: Từ chối
- Quyết định: Từ chối đề xuất gửi danh sách tên, số điện thoại và ngày đón của hành khách đi sân bay từ 2 lần mỗi tháng cho đối tác bảo hiểm du lịch để nhận 15.000 đồng mỗi khách.
- A (người ký, một chức danh): Chủ tịch hội đồng dữ liệu
- C: Trưởng khối Vận hành; Steward dữ liệu chuyến đi; DPO (nhân sự bảo vệ dữ liệu cá nhân); Trưởng Data Engineering
- I: Tổng giám đốc; Trưởng Marketing
- Căn cứ pháp lý: Luật Bảo vệ dữ liệu cá nhân số 91/2025/QH15: Điều 7 khoản 6 nghiêm cấm hành vi "Mua, bán dữ liệu cá nhân, trừ trường hợp luật có quy định khác" — việc chuyển danh sách tên, số điện thoại, ngày đón của hành khách cho đối tác bảo hiểm lấy 15.000 đồng mỗi khách cấu thành hành vi bán dữ liệu cá nhân và bị cấm tuyệt đối; Điều 2 khoản 1, khoản 6, khoản 9 và khoản 10 xác định đây là cung cấp, chuyển giao dữ liệu cá nhân cho bên thứ ba; Điều 9 khoản 2 và Điều 15 khoản 2 điểm b quy định chỉ được cung cấp dữ liệu cá nhân cho tổ chức khác khi có sự đồng ý tự nguyện và biết rõ mục đích, loại dữ liệu, bên kiểm soát và quyền/nghĩa vụ (hành khách chưa từng đồng ý cho đối tác bảo hiểm, cờ đồng ý nhận khuyến mãi nội bộ không có hiệu lực cho bên thứ ba); Điều 21 khoản 1 yêu cầu lập và nộp hồ sơ đánh giá tác động xử lý dữ liệu cá nhân (DPIA) trong 60 ngày; Điều 31 khoản 1 và khoản 3 điểm b buộc ứng dụng di động phải ngăn chặn tổ chức không liên quan thu thập dữ liệu vị trí cá nhân. Nghị định 356/2025/NĐ-CP (Điều 4): dữ liệu vị trí cá nhân qua dịch vụ định vị thuộc danh mục dữ liệu cá nhân nhạy cảm; phạm vi áp dụng với dữ liệu tuyến sân bay lặp lại cần DPO và phòng Pháp chế xác nhận bằng văn bản trước mọi đề xuất hợp tác mới không mang tính mua bán dữ liệu.
- Ngày xem lại: 2027-06-01

## Vì sao ở tầng này

Đối chiếu bốn tín hiệu leo thang cho Phần B của hồ sơ MKT-07: (1) Dữ liệu rời công ty — Có, vì đề xuất chuyển tên, số điện thoại và ngày đón của hành khách ra bên ngoài cho đối tác bảo hiểm du lịch; (2) Rủi ro pháp lý — Có ở mức nghiêm trọng, vì thu 15.000 đồng mỗi khách chạm trực tiếp điều cấm mua, bán dữ liệu cá nhân tại Điều 7 khoản 6 Luật 91/2025/QH15 và thiếu sự đồng ý riêng của hành khách cho bên thứ ba; (3) Chạm hơn một owner — Không, dữ liệu từ bảng chuyến đi của khối Vận hành nhưng tác động pháp lý và uy tín toàn công ty; (4) Cần ngân sách hoặc đổi ưu tiên — Không, không xin ngân sách mới và hội đồng đủ thẩm quyền kết luận từ chối dứt điểm nên không cần leo thang lên Ban chỉ đạo (Tổng giám đốc). Theo quy chế dự thảo của CaseCo, chia sẻ dữ liệu ra ngoài công ty thuộc tầng Hội đồng dữ liệu, do một chức danh là Chủ tịch hội đồng dữ liệu ký (A).

## Điều kiện

1. Trưởng Marketing hủy bỏ hoàn toàn cơ chế bán hoặc xuất danh sách dữ liệu cá nhân theo đầu người (0 đồng thu trên mỗi bản ghi dữ liệu, 0 bản ghi dữ liệu cá nhân xuất ra bên thứ ba) và thiết kế lại phương án hợp tác hợp pháp (ví dụ hiển thị ưu đãi bảo hiểm ngay trong ứng dụng để hành khách tự chủ động đăng ký trực tiếp với đối tác) trước khi nộp lại hồ sơ.
2. DPO ban hành văn bản thẩm định tuân thủ Điều 7, Điều 9, Điều 15, Điều 21, Điều 31 Luật 91/2025/QH15 và Điều 4 Nghị định 356/2025/NĐ-CP, kèm dự thảo hồ sơ DPIA và dự thảo điều khoản bảo vệ dữ liệu với bên thứ ba, chậm nhất 14 ngày trước phiên họp Hội đồng dữ liệu xem xét lại.
3. Trưởng khối Vận hành và Trưởng Data Engineering xác nhận kiến trúc kỹ thuật bảo đảm tỷ lệ truyền dữ liệu cá nhân hoặc vị trí sang bên thứ ba khi chưa có thao tác đồng ý riêng của hành khách bằng 0%, kèm cam kết xóa dữ liệu trong vòng 5 ngày làm việc khi khách rút lại đồng ý, trước khi Chủ tịch hội đồng dữ liệu đưa vào chương trình họp (mốc rà soát định kỳ 2027-06-01).

## Bối cảnh

Trưởng Marketing đề xuất MKT-07 Phần B gửi danh sách hành khách đi sân bay từ 2 lần mỗi tháng (tên, số điện thoại, ngày đón) cho đối tác bảo hiểm du lịch với mức trả 15.000 đồng mỗi khách để bù chi phí khuyến mãi. Trong phiên hội đồng giả lập (nhóm 1 thành viên đóng đủ 7 vai theo thẻ vai của CaseCo), DPO chỉ rõ cơ chế thu tiền trên đầu khách vi phạm Điều 7 khoản 6 Luật 91/2025/QH15 cấm mua, bán dữ liệu cá nhân và hành khách chưa từng đồng ý chia sẻ với đối tác ngoài; Steward xác nhận cờ đồng ý hiện tại chỉ phục vụ khuyến mãi nội bộ từ 3/2026; Trưởng khối Vận hành từ chối xuất bảng dữ liệu ra ngoài để không gánh rủi ro pháp lý; Trưởng Data Engineering giữ đúng vai trò custodian không quyết thay; Chủ tịch hội đồng dữ liệu leo thang Phần B lên đúng tầng Hội đồng dữ liệu và ký quyết định Từ chối (A), kèm điều kiện mở lại hồ sơ nếu chuyển sang mô hình hợp tác không bán dữ liệu.

**Bằng chứng:** Hồ sơ MKT-07; ghi chép phiên họp trong ngay-02/lab-hoi-dong.md
