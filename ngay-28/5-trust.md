# Trạm 5 · Vì sao họ tin (ô 4)

Cách làm: [docs/07](../docs/07-tram-5-vi-sao-ho-tin.md). Giữ nguyên các tiêu đề và cột đầu của bảng.

## Ba câu người duyệt mua luôn hỏi

Trả lời bằng văn bản, cụ thể cho sản phẩm của bạn. Không viết "AI của chúng tôi rất chính xác". Thành thật về khoảng trống được điểm cao hơn bịa nội dung.

### 1. AI có bịa không, nói sai với khách thì sao?

Trợ lý có thể sai nếu phụ huynh hỏi thông tin nằm ngoài bộ tài liệu đã duyệt (như chương trình học bổng đặc biệt hoặc lịch lớp đổi đột xuất). Để chặn rủi ro này, chúng tôi áp dụng ba lớp kiểm soát bằng văn bản: (1) AI chỉ trả lời dựa trên bảng học phí và lịch khai giảng do trung tâm phê duyệt, mọi câu hỏi ngoài phạm vi hoặc có độ tin cậy thấp sẽ tự động chuyển ngay cho tư vấn viên (hiện chiếm 30% tương đương 900 cuộc/tháng); (2) QA nội bộ đọc lại mẫu 5% tổng số cuộc hội thoại hàng tuần để phát hiện và sửa sớm lỗi prompt hoặc tài liệu; (3) Hợp đồng dịch vụ nêu rõ trợ lý không có thẩm quyền cam kết ưu đãi ngoài bảng giá niêm yết, kèm nút ngắt khẩn cấp (kill-switch) cho quản lý trung tâm dừng bot trong vòng 1 phút nếu phát hiện sai sót lặp lại.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Không. Toàn bộ dữ liệu hội thoại của trung tâm — gồm tin nhắn phụ huynh trên Zalo OA và fanpage, số điện thoại, độ tuổi và trình độ học viên, lịch học thử cũng như bảng học phí nội bộ — đều được xử lý qua API doanh nghiệp có điều khoản không dùng dữ liệu đầu vào để huấn luyện mô hình nền. Dữ liệu được lưu tách biệt theo từng trung tâm, tuân thủ Nghị định 13/2023/NĐ-CP về bảo vệ dữ liệu cá nhân và được cam kết bằng văn bản trong phụ lục xử lý dữ liệu (DPA); hệ thống chỉ sử dụng dữ liệu để phản hồi hội thoại, đồng bộ về EduManager và QA cải thiện riêng cho chính trung tâm đó khi có sự đồng ý.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Toàn bộ lịch sử tin nhắn, thông tin phụ huynh và danh sách lịch học thử luôn thuộc quyền sở hữu của trung tâm và được đồng bộ theo thời gian thực về Zalo OA, fanpage và hệ thống quản lý EduManager. Trung tâm có thể tự xuất toàn bộ dữ liệu định dạng CSV hoặc JSON bất kỳ lúc nào ngay trên bảng quản trị mà không cần chờ kỹ thuật. Nếu startup ngừng hoạt động, hợp đồng cam kết thông báo trước tối thiểu 30 ngày, hỗ trợ bàn giao trọn gói dữ liệu và xóa sạch toàn bộ bản sao trên máy chủ của startup kèm biên bản xác nhận trong vòng 30 ngày kể từ khi chấm dứt dịch vụ.

## Bộ bằng chứng

Cột "Trạng thái" ghi `Đã có` hoặc `Chưa có`. Đã có: ghi nội dung cụ thể. Chưa có: ghi người làm và deadline (dd/mm/yyyy). Không ô nào trống.

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Chưa có | Mới có mốc chạy thử ban đầu containment 70% (2.100/3.000 cuộc) và 30% chuyển người từ Đề bài A, chưa có bộ kiểm thử 100 kịch bản đo lỗi bịa học phí cho trung tâm tiếng Anh · Kỹ sư AI và QA vận hành · 25/12/2026 |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Chưa hoàn tất Harm Map ngành giáo dục, phụ lục DPA (Nghị định 13/2023/NĐ-CP) và điều khoản phân định trách nhiệm cùng quy trình kill-switch khi AI báo sai học phí · Founder và Cố vấn pháp chế · 28/12/2026 |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Chưa có | Chưa văn bản hóa lộ trình 4 mức tự động và luật tự động dừng hoặc chuyển toàn bộ về người nếu phát sinh lỗi báo sai học phí hoặc containment tụt dưới 57,9% · Product Manager / Founder · 28/12/2026 |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | File `3-cost-price.xlsx` tính đủ 4 lớp chi phí (3.823.392đ/tháng, 1.821đ/job hoàn thành), giá bán 5.500đ/cuộc, biên lãi gộp 66,9% (sau chia đối tác 52,7%), ngưỡng sống còn containment ≥ 57,9% so với eval 70% |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Chưa có | Chưa dựng bảng theo dõi đèn báo sớm hàng tuần riêng cho Trợ lý tư vấn buổi tối (TTFV ≤ 7 ngày, containment tuần, tỷ lệ retry so với 8%, lỗi QA 5%) · Kỹ sư sản phẩm và QA vận hành · 05/01/2027 |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Đã có | Mẫu báo cáo tháng 4 chỉ số gửi Chủ trung tâm (phác thảo bên dưới: cuộc hội thoại ngoài giờ trả lời dưới 1 phút, lịch học thử đặt qua trợ lý, chi phí so với lương ca tối, số ca chuyển tư vấn viên đúng hạn) |

## Báo cáo tháng gửi người giữ tiền

Phác thảo 3–4 con số, nói bằng ngôn ngữ của người giữ tiền (như BIVA: vé, tiền, xếp hạng so với nhân viên), không phải độ chính xác mô hình.

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Cuộc hội thoại ngoài giờ (18h–23h, cuối tuần) được trả lời trong dưới 1 phút | 1.350 cuộc (trong tổng 2.100 cuộc AI tự xử lý xong) | Cho thấy phụ huynh nhắn buổi tối không còn bị bỏ sót qua đêm rồi nhắn sang trung tâm khác |
| Số lịch học thử đặt thành công qua trợ lý | 180 lịch (tương ứng ~54 lượt đăng ký khóa ≈ 324 triệu học phí qua phễu) | Nối thẳng sang chỉ tiêu tuyển sinh đầu vào mà chủ trung tâm theo dõi hàng tháng |
| Chi phí dịch vụ so với quỹ lương 2 tư vấn viên ca tối | 11.550.000đ so với 18.000.000đ (tiết kiệm 6.450.000đ/tháng = 35,8%) | Nhìn thấy ngay hiệu quả tài chính bằng tiền thật trên bảng lương ca tối |
| Số ca khó chuyển tư vấn viên kèm tóm tắt ngữ cảnh và số vụ báo sai học phí | 900 ca chuyển (≥ 95% phản hồi đúng hạn) và 0 vụ báo sai học phí | Xác nhận đội tư vấn viên chỉ tập trung vào 30% ca giá trị cao mà vẫn kiểm soát được uy tín trung tâm |
