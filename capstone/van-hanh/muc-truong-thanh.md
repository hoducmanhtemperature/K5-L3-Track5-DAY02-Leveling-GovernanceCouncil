# Mức trưởng thành governance của CaseCo · Nhóm 1

> Tự chấm theo [handout 07](../../docs/handouts/07-tu-cham-capstone.md). Điểm 1–5. Mọi điểm từ 2 trở lên phải có bằng chứng là **đường dẫn tới một file trong repo** ("cho tôi xem"); không có file thì là 1.

| Chiều | Điểm (1–5) | Bằng chứng (đường dẫn file) | Bước tiếp theo |
|---|---|---|---|
| Vai trò | 2 | `ngay-02/lab-hoi-dong.md` (bảng phân vai 7 vai và bảng RACI cho 5 quyết định cố định, mỗi dòng đúng 1 A, DE không là A) | Lập danh mục owner, steward, custodian đầy đủ cho toàn bộ các bảng dữ liệu cốt lõi của CaseCo trong `capstone/van-hanh/raci.md`. |
| Cơ quan và quyết định | 2 | `capstone/quyet-dinh/0002-sms-khuyen-mai-theo-tuyen.md`, `capstone/quyet-dinh/0003-chia-se-doi-tac-bao-hiem.md` (2 biên bản tách đúng tầng, đúng 1 chức danh ký, có điều kiện kiểm tra được và ngày xem lại) | Ban hành sơ đồ governance chính thức (4 tầng, nhịp họp, 4 tín hiệu leo thang và mô hình vận hành liên bang) trong `capstone/van-hanh/so-do-governance.md`. |
| Chính sách và tiêu chuẩn | 1 | Chưa có văn bản chính sách hoặc tiêu chuẩn nào được viết và phê duyệt trong `capstone/chinh-sach/`. | Viết và phê duyệt 1 chính sách sử dụng dữ liệu chuyến đi cùng 1 tiêu chuẩn định dạng/đồng ý (E.164, opt-in) trong `capstone/chinh-sach/`. |
| Metadata và glossary | 1 | Chưa có danh mục tài sản dữ liệu (catalog) hoặc từ điển thuật ngữ thống nhất trong repo. | Xây dựng danh mục bảng dữ liệu cốt lõi kèm owner và thống nhất định nghĩa "chuyến hoàn thành", "doanh thu" ở Ngày 3. |
| Chất lượng dữ liệu | 1 | Chưa có bộ quy tắc chất lượng và báo cáo đo lường định kỳ (mới ghi nhận riêng lẻ 7% SĐT sai định dạng trong biên bản 0002). | Ban hành bộ quy tắc chất lượng cho bảng dữ liệu chuyến đi (ngưỡng SĐT sai định dạng < 1%, thiếu điểm đón <= 0,5%/ngày) kèm lịch steward báo cáo hằng tuần. |
| Bảo vệ dữ liệu cá nhân | 2 | `capstone/quyet-dinh/0002-sms-khuyen-mai-theo-tuyen.md`, `capstone/quyet-dinh/0003-chia-se-doi-tac-bao-hiem.md` (DPO đã tham gia tư vấn C và đối chiếu Luật 91/2025/QH15, Nghị định 356/2025/NĐ-CP cho từng quyết định) | DPO hoàn tất hồ sơ DPIA theo Điều 21 Luật 91/2025/QH15, xác nhận bằng văn bản phân loại dữ liệu vị trí theo Điều 4 Nghị định 356/2025/NĐ-CP và ban hành quy trình xử lý yêu cầu xóa dữ liệu. |

Chiều nhóm muốn nâng trước khi hết khóa, và vì sao: Chính sách và tiêu chuẩn (từ mức 1 lên mức 3), vì hiện tại CaseCo mới xử lý từng đề xuất đơn lẻ qua biên bản; nếu chưa ban hành chính sách sử dụng dữ liệu chuyến đi và tiêu chuẩn chất lượng/đồng ý có chỉ số đo tuân thủ thì mọi đề xuất mới sẽ lặp lại tranh cãi và rủi ro vi phạm Luật 91/2025/QH15.
