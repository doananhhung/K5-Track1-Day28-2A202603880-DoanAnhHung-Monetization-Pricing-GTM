# Trạm 4 · Gặp khách ở đâu (ô 3)

Cách làm: [docs/06](../docs/06-tram-4-gap-khach-o-dau.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Pain moment

Đủ 3 phần. Đạt: "23h, lập trình viên vừa đẩy code, không ai review. Họ đang ở GitHub." Chưa đạt: "khi khách cần hỗ trợ".

| Phần | Của bạn |
|---|---|
| Mấy giờ | 20h30–22h30 các tối trong tuần và chiều/tối Thứ Bảy – Chủ Nhật (khung 18h–23h và cuối tuần chiếm 45% lượng tin nhắn = 1.350 cuộc/tháng) |
| Khách đang làm gì | Phụ huynh đi làm về vừa xem bài con xong, nhắn hỏi học phí, lịch khai giảng và đặt lịch học thử; tư vấn viên ca tối quá tải hoặc bỏ sót tin nhắn khiến sáng hôm sau chủ trung tâm thấy hàng chục tin chưa trả lời và khách đã nhắn sang nơi khác |
| Đang nhìn vào app, kênh nào | Phụ huynh nhắn trực tiếp trên Zalo OA và Facebook Messenger (Fanpage) của trung tâm; chủ trung tâm / trưởng tuyển sinh sáng hôm sau kiểm tra hộp thư Zalo OA, Meta Business Suite và bảng quản lý lịch học thử trên EduManager |

## Điểm nhúng

- Sản phẩm nằm ở: Tích hợp trực tiếp trên Zalo OA và Facebook Messenger (Fanpage) của trung tâm, kèm add-on đồng bộ hai chiều ngay trong giao diện phần mềm quản lý EduManager để tự lấy bảng học phí/lịch khai giảng và đẩy lịch học thử về hệ thống (không phải website riêng).

## Tiền nuôi kênh

Chép từ tab `channel`. Giữ nguyên chữ ở cột "Con số".

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Doanh thu một khách mỗi tháng | 11.550.000 đ | channel, B13 |
| Doanh thu một khách mỗi tháng (USD) | 444,2 USD | channel, B14 |
| Ngân sách CAC | 92.719.296 đ | channel, B16 |
| Chi phí thật để có một khách bằng người đi bán | 25.000.000 đ | channel, B6 |
| Ngân sách CAC ÷ chi phí thật (lần) | 3,7 lần | channel, B17 |
| Biên lãi gộp nếu chia doanh thu cho đối tác | 52,7% | channel, B18 |

- Kết luận vùng chết: Doanh thu 444,2 USD/tháng nằm trong vùng chết (50–1.000 USD/tháng): quá cao (~11,55 triệu/tháng) để chủ trung tâm tự quẹt thẻ mua online không cần demo, nhưng ở nửa dưới của vùng chết nên nếu startup tự xây đội ngũ đi bán lạnh từng trung tâm nhỏ lẻ thì chu kỳ chốt kéo dài sẽ dễ đẩy CAC thực vượt 25 triệu và cạn dòng tiền.

## Kênh 90 ngày

Đúng 1 kênh.

- Kênh: Partner-led
- Lý do bằng số: Doanh thu 444,2 USD/tháng rơi vào vùng chết (50–1.000 USD) nên đi qua đối tác đã sở hữu sẵn 1.200 trung tâm mục tiêu là đường ngắn nhất để vào đúng pain moment (đồng bộ trực tiếp bảng học phí và lịch học thử); dù chia 30% doanh thu cho đối tác (~3,465 triệu/tháng), biên lãi gộp sau chia vẫn đạt 52,7% (trên ngưỡng an toàn 50%) và tránh phải ứng trước 25.000.000đ/khách để tự tìm lead lạnh như kênh bán trực tiếp.
- Tên công ty đối tác: EduManager (phần mềm quản lý trung tâm tiếng Anh đang có 1.200 trung tâm sử dụng, theo Đề bài A).
- Đối tác được gì ngoài hoa hồng: (1) Bổ sung ngay tính năng trợ lý AI trực tin nhắn ca tối vào hệ sinh thái mà không tốn 6–12 tháng tự xây đội AI; (2) Tăng độ gắn bó (retention) của 1.200 trung tâm nhờ đồng bộ hai chiều bảng học phí, lịch khai giảng và lịch học thử; (3) Có thêm giá trị để nâng cấp trung tâm lên các gói phần mềm cao hơn.
- Nếu họ bỏ mình ngày mai, họ mất gì: (1) Mất ngay nguồn doanh thu định kỳ ~3,465 triệu/tháng mỗi trung tâm (nếu 100 trung tâm trong tập 1.200 sử dụng, EduManager mất ~346,5 triệu/tháng doanh thu thụ động gần như không tốn chi phí vận hành); (2) Các trung tâm đã bật trợ lý đồng bộ lịch học thử bị đứt luồng tuyển sinh ngoài giờ và khiếu nại; (3) Tốn thời gian và chi phí tự xây lại bộ eval, prompt caching và quy trình QA tiếng Việt cho ngành trung tâm ngoại ngữ.

## Kế hoạch 90 ngày

Ba chặng. Mỗi chặng có số và có người chịu trách nhiệm. Tháng 1 là học, chưa phải scale.

| Chặng | Mục tiêu bằng số | Người chịu trách nhiệm | Làm gì, thu dữ liệu hay chỉ số gì |
|---|---|---|---|
| Tháng 1 · học sâu với ít khách, làm tận tay | Triển khai thí điểm tận tay cho 3 trung tâm do EduManager giới thiệu (~9.000 cuộc hội thoại thử/tháng) | Founder (làm việc với chủ trung tâm và EduManager) + Kỹ sư sản phẩm | Cấu hình dữ liệu học phí, kết nối Zalo OA/fanpage và đọc 100% ca chuyển người trong 2 tuần đầu để đo thực tế: containment (mục tiêu ≥ 70%), lỗi bịa học phí (= 0%), tỷ lệ retry (đối chiếu mốc 8%) và số phụ huynh đến học thử thật. |
| Tháng 2–3 · nhân rộng qua kênh đã chọn | Ký 15 trung tâm trả phí qua EduManager (1,25% tệp 1.200 khách; ~173 triệu doanh thu gộp và ~121 triệu ròng/tháng sau chia 30%) | Trưởng Đối tác (Partner Lead) + Chuyên viên triển khai + QA vận hành | Tổ chức 2 hội thảo trực tuyến chung và gắn nút bật dùng thử 14 ngày ngay trong giao diện EduManager; theo dõi đèn báo sớm (Day 27): thời gian tới giá trị đầu tiên TTFV ≤ 7 ngày, containment tuần ≥ 65% (dừng tiếp nhận khách mới nếu tụt dưới ngưỡng sống còn 57,9%), biên sau chia đối tác ≥ 50%. |
| Tháng 4 trở đi · chỉ mở rộng sau khi thắng rõ một ngách | Đạt 50 trung tâm trả phí trong mạng lưới EduManager (~404 triệu doanh thu ròng/tháng) trước khi sang đối tác phần mềm thứ 2 hoặc nhóm trung tâm kỹ năng | Founder + Trưởng Tăng trưởng | Điều kiện mở rộng (đủ 3 cổng): (1) ≥ 15 trung tâm duy trì tỷ lệ giữ chân tháng ≥ 90% qua tháng thứ 3; (2) containment trung bình thực tế ≥ 70% và biên lãi gộp sau chia ≥ 52%; (3) quy trình kích hoạt chuẩn hóa ≤ 3 ngày không cần kỹ sư cài tay. |
