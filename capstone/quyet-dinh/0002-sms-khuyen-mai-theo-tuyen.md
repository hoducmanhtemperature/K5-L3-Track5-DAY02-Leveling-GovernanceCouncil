# 0002 · Dùng dữ liệu chuyến đi cho SMS khuyến mãi

- Hồ sơ: MKT-07 · Phần A
- Ngày họp: 2026-12-01
- Tầng: Owner
- Kết quả: Chấp thuận có điều kiện
- Quyết định: Chấp thuận có điều kiện việc dùng dữ liệu chuyến đi trong nội bộ để tạo phân khúc gửi SMS khuyến mãi theo tuyến lặp lại cho hành khách đã bật đồng ý nhận khuyến mãi, không xuất bảng dữ liệu thô.
- A (người ký, một chức danh): Trưởng khối Vận hành
- C: Chủ tịch hội đồng dữ liệu; Steward dữ liệu chuyến đi; DPO (nhân sự bảo vệ dữ liệu cá nhân); Trưởng Data Engineering
- I: Trưởng Marketing
- Căn cứ pháp lý: Luật Bảo vệ dữ liệu cá nhân số 91/2025/QH15: Điều 2 khoản 1 và khoản 6 (số điện thoại và lịch sử điểm đón/trả là dữ liệu cá nhân; phân khúc và gửi SMS là hoạt động xử lý dữ liệu cá nhân); Điều 9 khoản 2 (dùng dữ liệu cho mục đích mới là khuyến mãi chỉ có hiệu lực khi chủ thể đồng ý tự nguyện, biết rõ loại dữ liệu, mục đích, bên kiểm soát và quyền/nghĩa vụ — chỉ áp dụng trên khoảng 55% hành khách đã bật cờ đồng ý nhận khuyến mãi từ 3/2026); Điều 21 khoản 1 (CaseCo có khoảng 350 nhân sự và xử lý dữ liệu vị trí của số lượng lớn hành khách, không thuộc ngoại lệ Điều 38 khoản 2–3, nên bắt buộc lập, lưu trữ hồ sơ đánh giá tác động xử lý dữ liệu cá nhân DPIA và nộp 01 bản chính cho cơ quan chuyên trách trong 60 ngày kể từ ngày đầu tiên xử lý); Điều 31 khoản 1 và khoản 3 điểm b (điểm đón/trả và giờ đi lặp lại gắn với vị trí cá nhân có thể suy ra địa chỉ nhà và nơi làm việc; ứng dụng phải thông báo rõ mục đích sử dụng và cung cấp tùy chọn kiểm soát). Nghị định 356/2025/NĐ-CP (Điều 4): dữ liệu vị trí cá nhân xác định qua dịch vụ định vị thuộc danh mục dữ liệu cá nhân nhạy cảm; mức độ áp dụng cụ thể đối với tập thuộc tính lịch sử tuyến lặp lại (không trích xuất tọa độ thô) hiện chưa xác định bằng văn bản chính thức và do DPO xác nhận trong hồ sơ DPIA trước ngày triển khai.
- Ngày xem lại: 2027-03-15

## Vì sao ở tầng này

Đối chiếu bốn tín hiệu leo thang cho Phần A của hồ sơ MKT-07: (1) Không chạm hơn một owner vì chỉ dùng bảng dữ liệu chuyến đi thuộc một owner duy nhất là Trưởng khối Vận hành; (2) Dữ liệu không rời công ty vì Trưởng Data Engineering tạo phân khúc trực tiếp trong công cụ SMS nội bộ, không xuất bảng dữ liệu thô; (3) Có rủi ro pháp lý về mục đích sử dụng mới và dữ liệu vị trí nhưng kiểm soát được trong nội bộ bằng điều kiện lọc cứng cờ đồng ý và hồ sơ DPIA dưới sự tư vấn bắt buộc (C) của DPO, không chạm hành vi bị cấm; (4) Không cần ngân sách mới hay đổi ưu tiên vì triển khai kỹ thuật mất khoảng 3 ngày trên hạ tầng sẵn có. Theo quy chế dự thảo của CaseCo, dùng dữ liệu trong công ty do owner của mảng quyết và ký (Trưởng khối Vận hành là A), hội đồng cho ý kiến (C).

## Điều kiện

1. Trưởng Data Engineering tạo phân khúc trực tiếp trong công cụ SMS (không xuất file dữ liệu thô), lọc cứng chỉ lấy hành khách đã bật cờ "đồng ý nhận khuyến mãi" (có từ 3/2026) để tỷ lệ gửi SMS tới khách chưa đồng ý bằng 0%; hoàn thành và nghiệm thu kỹ thuật trước 2026-12-10.
2. Steward dữ liệu chuyến đi phối hợp Trưởng Data Engineering chuẩn hóa 7% số điện thoại sai định dạng về chuẩn E.164 (số không chuẩn hóa được thì gắn cờ loại trừ, không xóa bản ghi gốc), đưa tỷ lệ số sai định dạng trong tập phân khúc xuống dưới 1% trước 2026-12-12.
3. DPO hoàn tất văn bản xác nhận phân loại lịch sử tuyến lặp lại theo Điều 4 Nghị định 356/2025/NĐ-CP và lập hồ sơ đánh giá tác động xử lý dữ liệu cá nhân (DPIA) theo Điều 21 khoản 1 Luật 91/2025/QH15 trước ngày chạy chiến dịch 2026-12-15, đồng thời gửi 01 bản chính cho cơ quan chuyên trách trong vòng 60 ngày kể từ ngày đầu tiên xử lý (chậm nhất 2027-02-12).
4. Trưởng Marketing gắn cơ chế từ chối nhận tin (opt-out) có hiệu lực trong vòng 24 giờ và báo cáo số khiếu nại SMS quảng cáo hằng tuần cho Trưởng khối Vận hành; nếu số khiếu nại vượt ngưỡng 20 lượt mỗi tháng (giảm 50% so với mức 40 lượt tháng trước), Trưởng khối Vận hành dừng gửi trong vòng 24 giờ để rà soát trước ngày xem lại 2027-03-15.

## Bối cảnh

Trưởng Marketing đề xuất MKT-07 Phần A nhằm tăng 10% chuyến lặp lại trong quý I/2027 bằng cách gửi SMS khuyến mãi dựa trên điểm đón, điểm trả, giờ đi và số điện thoại. Trong phiên hội đồng giả lập (nhóm 1 thành viên đóng đủ 7 vai theo thẻ vai của CaseCo), Steward cảnh báo 7% SĐT sai định dạng, chỉ khoảng 55% hành khách bật cờ đồng ý nhận khuyến mãi từ 3/2026 và điểm đón/trả lặp lại có thể suy ra địa chỉ nhà và nơi làm việc; DPO nêu yêu cầu thông báo, đồng ý hợp lệ, DPIA theo Luật 91/2025/QH15 và rà soát Nghị định 356/2025/NĐ-CP; Data Engineering xác nhận tạo phân khúc trực tiếp trong công cụ SMS mất 3 ngày, không xuất bảng thô; Trưởng khối Vận hành nêu tháng trước có 40 khiếu nại spam nên chỉ chấp thuận có điều kiện chặt chẽ và ngưỡng dừng; Chủ tịch hội đồng tách Phần A về đúng tầng Owner cho Trưởng khối Vận hành ký (A).

**Bằng chứng:** Hồ sơ MKT-07; ghi chép phiên họp trong ngay-02/lab-hoi-dong.md
