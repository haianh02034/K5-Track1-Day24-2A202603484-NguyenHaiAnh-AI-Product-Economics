# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

Đề xuất **Thử nghiệm nhỏ** (5 văn phòng kế toán trong 3 tháng) cho sản phẩm **SổSạch**, giá **1.990.000 đ/tháng** (gồm 1.000 hoá đơn) + **2.200 đ/hoá đơn vượt hạn mức**, vì kịch bản cơ sở đạt **NPV 24 tháng +935,5 triệu đồng**, biên gộp **68,8%**, **LTV ÷ CAC = 10,1** và hoàn vốn CAC sau **3,3 tháng**, nhưng kịch bản xấu hết tiền ở **tháng 7** và văn phòng lớn đang trả **107,4%** lương một nhân viên nhập liệu nên cần kiểm chứng khả năng giữ chân trước khi mở rộng.


## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 704 đ | Sheet 1, B24 |
| Biên lợi nhuận gộp | 68,8% | Sheet 4, C7 |
| LTV ÷ CAC | 10,1 | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 2,6 | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 3,3 | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 8,0 | Sheet 4, D12 |
| NPV 24 tháng | 935,5 triệu | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | -5.001,5 triệu | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | 7 | Sheet 5, D47 |

## Slide 3 · Rủi ro

- **Biến nguy hiểm nhất (Sheet 5, B66):** **Doanh thu bình quân giảm** (nếu giảm 20%, NPV rơi từ `+935,5 triệu` xuống `-1.965,1 triệu` và hết tiền ở tháng 8). Nguyên nhân dễ xảy ra: nhóm văn phòng lớn (chiếm **64,9%** doanh thu) đang trả **8.590.000 đ/tháng** (= **107,4%** lương nhân viên nhập liệu 8.000.000 đ), nên họ có động lực bỏ đi nếu không thấy tiết kiệm rõ rệt; nếu nhóm này rời bỏ, NPV giảm xuống `-3.827,4 triệu` và hết tiền ở tháng 7.
- **Mức cảnh báo theo dõi:** Doanh thu bình quân/khách không dưới **3.713.926 đ/tháng** (cách mức hiện tại -6,5%), biên lợi nhuận gộp không dưới **62,3%**, tỷ lệ cần người kiểm tra ≤ **20%**.
- **Luật xử lý (Sheet 7, câu 4):** **NẾU** doanh thu bình quân/khách giảm dưới 3.713.926 đ/tháng (hoặc tỷ lệ rời bỏ của văn phòng lớn vượt 5%/tháng) **TRONG** 2 tháng liên tiếp **THÌ** giảm phí vượt hạn mức cho gói >2.000 hoá đơn xuống 1.800 đ/hoá đơn và chuyển xử lý theo lô (batch) giảm 50% chi phí token; **KHÔNG THÌ** giữ nguyên gói hiện tại và mở rộng kênh bán trực tiếp.


## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->
