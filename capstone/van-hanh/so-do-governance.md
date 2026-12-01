# Sơ đồ governance của CaseCo

Dựa trên [hồ sơ CaseCo](../../docs/handouts/01-ho-so-caseco.md) và [handout 04](../../docs/handouts/04-tang-quyet-dinh-va-leo-thang.md). Ví dụ hư cấu.

## 1. Bốn tầng ra quyết định

```mermaid
flowchart TD
    BCD["Ban chỉ đạo dữ liệu<br/>Ký: Tổng giám đốc · hằng quý"]
    HD["Hội đồng dữ liệu<br/>Ký: Chủ tịch hội đồng · 2 tuần một lần"]
    OW["Owner<br/>Ký: chức danh nghiệp vụ giữ bảng · khi có việc"]
    ST["Steward<br/>Ký: steward của bảng · hằng tuần"]
    ST -->|"có tín hiệu leo thang"| OW
    OW -->|"có tín hiệu leo thang"| HD
    HD -->|"không chốt được, cần ngân sách"| BCD
```

| Tầng | Thành phần | Người ký (một chức danh) | Ký những gì | Nhịp họp |
|---|---|---|---|---|
| Steward | Steward của từng bảng | Steward của bảng | Định nghĩa, quy tắc chất lượng trong khuôn khổ tiêu chuẩn đã duyệt | Hằng tuần |
| Owner | Trưởng khối giữ bảng (ví dụ Trưởng khối Vận hành với bảng chuyến đi) | Chức danh nghiệp vụ giữ bảng | Ai được dùng dữ liệu của mình, cho việc gì | Khi có việc |
| Hội đồng dữ liệu | Chủ tịch (Trưởng văn phòng governance), các owner, DPO, Trưởng Data Engineering, steward liên quan | Chủ tịch hội đồng dữ liệu | Chính sách, chia sẻ ra ngoài, phân xử giữa các owner | 2 tuần một lần |
| Ban chỉ đạo | Ban điều hành (kiêm ban chỉ đạo dữ liệu) | Tổng giám đốc | Ưu tiên, ngân sách, tranh chấp còn lại | Hằng quý |

**Văn phòng governance** (2 người) soạn chương trình họp, giữ sổ quyết định, theo dõi thực hiện; không phải một tầng ký. **Data Engineering** là custodian, làm theo quyết định và không ký. **DPO** tư vấn và giám sát (thường là C).

## 2. Bốn tín hiệu leo thang

Một quyết định lên tầng trên khi có ít nhất một tín hiệu; không có tín hiệu nào thì tầng dưới quyết và ghi sổ.

1. Chạm hơn một owner.
2. Dữ liệu rời công ty.
3. Rủi ro pháp lý (ví dụ Luật 91/2025/QH15).
4. Cần ngân sách hoặc đổi ưu tiên.

Ví dụ trong repo: biên bản [0002](../quyet-dinh/0002-sms-khuyen-mai-theo-tuyen.md) không có tín hiệu bắt buộc nên ở tầng Owner; biên bản [0003](../quyet-dinh/0003-chia-se-doi-tac-bao-hiem.md) có dữ liệu rời công ty và rủi ro pháp lý nên lên tầng Hội đồng.

## 3. Mô hình vận hành chọn: Liên bang

Trung tâm (Hội đồng dữ liệu cùng Văn phòng governance) đặt chính sách, tiêu chuẩn và công cụ; owner và steward ngồi ở các khối và quyết định trong khuôn khổ đó.

**Lý do từ hồ sơ:**
- CaseCo có khoảng 350 nhân sự và 4 khối, mỗi khối có nhu cầu riêng (Marketing cần SMS, Vận hành giữ bảng chuyến đi, Tài chính cần định nghĩa doanh thu), nên mô hình tập trung dễ nghẽn: văn phòng chỉ có 2 người.
- Chưa có catalog, chính sách hay sổ quyết định, nên phi tập trung sẽ làm mỗi khối một định nghĩa (ví dụ "doanh thu" của Tài chính và Marketing).
- Data mesh tốn kém và đòi hỏi các khối đã sẵn sàng; hiện chưa có nền tảng dùng chung.
- Quy chế dự thảo đã tách sẵn: hội đồng giữ chia sẻ ra ngoài và chính sách, owner giữ quyết định dùng trong khối.

**Ranh giới trung tâm và khối (phải viết ra):**

| Trung tâm làm | Khối làm |
|---|---|
| Chính sách, tiêu chuẩn, catalog, sổ quyết định | Định nghĩa và chất lượng của bảng mình |
| Chia sẻ ra ngoài, phân xử giữa owner | Duyệt dùng nội bộ trong khối |
| Đánh giá tác động dữ liệu cá nhân (DPO) | Thi hành và báo cáo chỉ số tuân thủ |

**Rủi ro cần canh:** văn phòng governance tự ký (trượt sang tập trung) hoặc hội đồng nghẽn vì đưa việc lên cao không cần thiết.

## 4. Ghi chú đọc DMBOK2 (chương Data Governance)

Nguồn: tóm tắt chương 3 DAMA-DMBOK2 từ các trang tổng hợp công khai (chưa đối chiếu bản sách gốc; nên mở sách kiểm lại trước khi trích chính thức).

**DMBOK2 nói gì (liên quan đến CaseCo):**
- Governance do **nghiệp vụ dẫn dắt**, IT hỗ trợ; quyền quyết định phải rõ và minh bạch.
- Data Governance Council là cơ quan cao nhất về dữ liệu của doanh nghiệp: đặt định hướng, duyệt chính sách, ưu tiên và phân bổ nguồn lực, xử lý leo thang liên khối. Thường do một lãnh đạo cấp cao (như Chief Data Officer) chủ trì và người chủ trì nên ổn định, không luân phiên.
- Ba mô hình vận hành: tập trung (nhất quán nhưng nghẽn), phi tập trung (nhanh nhưng mỗi nơi một kiểu), **liên bang** (trung tâm đặt chuẩn, khối thi hành). Sách khuyến nghị liên bang.

**Điểm CaseCo của nhóm đang làm khác sách, và vì sao:**
CaseCo chọn liên bang giống sách, nhưng khác ở người chủ trì hội đồng: chủ tịch là **Trưởng văn phòng governance**, không phải lãnh đạo cấp cao như CDO. CaseCo chưa có CDO; Tổng giám đốc ở Ban chỉ đạo họp hằng quý nên không thể chủ trì phiên 2 tuần một lần. Cách này giữ được người chủ trì ổn định, nhưng làm hội đồng thiếu quyền lực nếu owner các khối không nghe theo. Vì vậy quy chế phải ghi rõ chủ tịch ký chính sách và chia sẻ ra ngoài, còn tranh chấp hội đồng không chốt được thì leo lên Tổng giám đốc.
