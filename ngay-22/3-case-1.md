# 3 · Case study 1 — Uber ATG: tai nạn xe thử nghiệm tự lái tại Tempe

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Uber Advanced Technologies Group (ATG); hệ thống lái tự động thử nghiệm (ADS) trên xe Volvo XC90 đã cải biến [1]. |
| 2. Thời gian, địa điểm / bối cảnh | 18/03/2018, N. Mill Avenue, Tempe, Arizona, Mỹ; thử nghiệm trên đường công cộng, có nhân viên dự phòng tại ghế lái [1]. |
| 3. AI được dùng để làm gì | Nhận biết môi trường, dự đoán chuyển động và điều khiển xe trong chế độ tự động [1]. |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Xe đâm người đi bộ. NTSB xác định nguyên nhân có khả năng là nhân viên bị điện thoại làm phân tâm, không giám sát đường và ADS; các yếu tố góp phần gồm quản lý rủi ro và giám sát vận hành yếu [1]. Phân tích dưới đây xem xét các lớp bảo vệ của hệ thống, không coi đây là lỗi AI đơn lẻ. |
| 5. Số liệu có nguồn | **1 người đi bộ tử vong** trong sự cố [1]. ADS phát hiện đối tượng **5,6 giây trước va chạm**, nhưng không phân loại đúng người đi bộ hoặc dự đoán đúng đường đi [1]. Vận tốc lúc va chạm **39 mph**; nhân viên bắt đầu đánh lái **0,02 giây trước va chạm** [1]. Đây là dữ liệu của sự kiện này, không phải tỷ lệ lỗi của đội xe. |
| 6. Nguồn | **[1]** *Collision Between Vehicle Controlled by Developmental Automated Driving System and Pedestrian* · National Transportation Safety Board (NTSB) · hồ sơ HWY18MH010; trang không ghi ngày đăng, **truy cập 08/12/2026** · [Hồ sơ điều tra và tóm tắt kết luận](https://www.ntsb.gov/investigations/pages/HWY18MH010.aspx).<br>**[2]** *Collision Between Vehicle Controlled by Developmental Automated Driving System and Pedestrian, Tempe, Arizona, March 18, 2018* · NTSB, báo cáo **NTSB/HAR-19/03** · thông qua **19/11/2019**, tái phát hành sửa tiêu đề **26/06/2020** · [Báo cáo cuối, đặc biệt trang in v–vii](https://www.ntsb.gov/investigations/AccidentReports/Reports/HAR1903.pdf). |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** ADS không xử lý đúng đối tượng; can thiệp của nhân viên không kịp [1]. NTSB kết luận việc tắt cảnh báo va chạm và phanh tự động gốc của Volvo làm mất lớp an toàn dự phòng [2].<br>**Nhận định của tôi:** người giám sát cần được hỗ trợ bằng cơ chế theo dõi sự chú ý và dự phòng an toàn; sự hiện diện của con người chưa đủ chứng minh human review hiệu quả.<br>**Chưa có bằng chứng:** dữ liệu ở đây không cho phép tính xác suất hoặc tần suất lặp lại cùng cơ chế lỗi; không xác định được một mô hình ML hay tập dữ liệu huấn luyện cụ thể là nguyên nhân gốc. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Người đi bộ vào đường đi của xe đang do ADS điều khiển; cơ chế tránh/giảm nhẹ va chạm không bảo vệ được người đó trước khi nhân viên tiếp quản [1]. |
| 2. Stakeholder bị ảnh hưởng | Người đi bộ không sử dụng sản phẩm; người thân; nhân viên giám sát; Uber ATG; người tham gia giao thông khác. |
| 3. Failure mode | **Tin AI quá mức (Over reliance).** Áp dụng khung của bài vào hiện tượng mất cảnh giác khi giám sát tự động hóa: NTSB nêu automation complacency và giám sát nhân viên không hiệu quả [2]. Đây là cách phân loại phân tích, không khẳng định nhân viên đã phát biểu rằng họ tin AI tuyệt đối. |
| 4. Layer bắt đầu lỗi | **Safety system — ánh xạ phân tích có căn cứ:** thiết kế phanh và việc bỏ lớp dự phòng được NTSB nêu là yếu tố tăng rủi ro [2]. **Model — chỉ là giả thuyết** về phần nhận biết/dự đoán; chưa đủ dữ liệu quy nguyên nhân cho model cụ thể. Các nhãn layer là cách áp dụng system map của bài, không phải tên kiến trúc do hãng công bố. |
| 5. Harm xảy ra là gì? | **Người đi bộ:** tử vong, đã xảy ra [1]. **Người thân:** nguy cơ tổn hại tinh thần và mất hỗ trợ; nguồn không định lượng. **Nhân viên:** nguy cơ chịu tổn hại tâm lý/trách nhiệm nghề nghiệp; không suy ra chấn thương thể chất. **Uber ATG:** nguy cơ tổn thất pháp lý và uy tín. **Người đi đường khác:** nguy cơ va chạm nếu cùng điểm yếu tái diễn; không tính họ là nạn nhân đã được xác nhận. |
| 6. Harm lens | **Injury:** tổn hại thể chất/tính mạng là lens chính. Tổn hại tinh thần với người thân và nhân viên là nguy cơ suy luận, không phải hậu quả đã được nguồn đo lường. |
| 7. Severity | **Nghiêm trọng:** có tử vong được xác nhận [1]. Mức này mô tả hậu quả trong sự kiện, không phải xác suất của hệ thống. |
| 8. Scale | **1 người tử vong được xác nhận trong sự kiện** [1]. Chưa định lượng tác động gián tiếp hoặc phạm vi toàn đội xe. |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Severity và Scale dựa vào hậu quả xác nhận ở Brief Case mục 5 [1]. Để tính Probability cần số lần gặp tình huống tương tự và số lần thất bại; để tính Frequency cần số lần lặp lại cùng cơ chế trong khoảng quan sát xác định. Các số thời gian phản ứng của một sự cố không cung cấp các mẫu số đó. Báo cáo có bàn về các va chạm khác, nhưng không thể coi tất cả là cùng lỗi đâm người đi bộ [2]. |
