# Trạm 2 · Đếm cái gì (ô 2)

Cách làm: [docs/04](../docs/04-tram-2-dem-cai-gi.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Chấm hai trục

Theo thực tế hôm nay, không theo kế hoạch.

| Trục | Mức (Thấp / Trung bình / Cao) | Bằng chứng (eval Day 21, log, …) |
|---|---|---|
| Attribution: đo được việc xong là nhờ AI không? | Trung bình | Cao ở cấp cuộc hội thoại hoàn thành vì log webhook Zalo OA và fanpage ghi trực tiếp phiên AI tự trả lời không chuyển người (2.100/3.000 cuộc); nhưng Thấp ở cấp học viên đăng ký khóa (30% sau học thử) vì còn phụ thuộc quảng cáo, giáo viên dạy thử và tư vấn viên gọi chốt, chưa có thực nghiệm đối chứng tách riêng đóng góp của AI. |
| Autonomy: AI tự làm từ đầu tới cuối, hay cần người? | Trung bình | Theo eval và chạy thử trong Đề bài A, trợ lý tự xử lý xong 70% số cuộc hội thoại (2.100/3.000 cuộc/tháng); vẫn cần chuyển 30% (900 cuộc ca khó, đàm phán ưu đãi hoặc phụ huynh muốn gặp người) cho tư vấn viên và QA nội bộ đọc lại 5% số cuộc hội thoại. |

## Hai sản phẩm thật để so

Mở link, tự xem trang giá, rồi mới ghi. AI hay bịa giá của sản phẩm khác. Ngày tra ghi dạng dd/mm/yyyy.

| Sản phẩm | Làm việc gì giống bạn | Đơn vị đếm | Giá | Link trang giá | Ngày tra |
|---|---|---|---|---|---|
| Intercom Fin AI Agent | Trợ lý AI tự trả lời và giải quyết hội thoại chăm sóc khách hàng trên chat/email; không tính phí ca chuyển người và hoàn phí nếu mở lại | Outcome theo cuộc hội thoại giải quyết thành công (per resolution), cộng gói nền seat nếu dùng helpdesk Intercom | 0,99 USD / resolution (~25.740đ ở tỷ giá 26.000đ/USD) | https://fin.ai/pricing | 15/12/2026 |
| Tidio (Lyro AI Agent) | Chatbot AI tự trả lời câu hỏi lặp và hỗ trợ tư vấn/bán hàng đa kênh cho doanh nghiệp vừa và nhỏ | Usage theo bậc hạn mức cuộc hội thoại/tháng (dùng chung giữa Lyro AI và nhân viên) | Starter 39 USD/tháng (50 cuộc); Growth 75 USD/tháng (100 cuộc) đến 350 USD/tháng (500 cuộc) và ~700 USD/tháng (1.000+ cuộc) | https://www.tidio.com/pricing/ | 15/12/2026 |

## Decision Note (3 câu)

1. Đơn vị chọn: Usage theo cuộc hội thoại tư vấn hoàn thành (chỉ tính tiền các cuộc hội thoại AI tự trả lời xong không chuyển tư vấn viên và không hỏi lại trong 24 giờ, tương ứng 2.100 cuộc/tháng ở một trung tâm cỡ vừa).
2. Attribution và autonomy, bằng chứng: Cả Attribution và Autonomy hôm nay đều ở mức Trung bình — log webhook và eval chạy thử chứng minh AI tự xử lý xong 70% hội thoại (2.100/3.000 cuộc, còn 30% chuyển người và 5% QA), nhưng chưa đủ bằng chứng đối chứng để chứng minh AI là nguyên nhân duy nhất tạo ra lượt đăng ký đóng học phí sau buổi học thử.
3. Lệch khỏi gợi ý của ma trận, lý do thị trường: Không lệch khỏi ma trận Attribution × Autonomy — với Autonomy Trung bình và Attribution chỉ chắc chắn ở cấp hội thoại hoàn thành, thu phí theo mức dùng hoàn thành (usage trên job hoàn thành) giúp chủ trung tâm tự kiểm đếm minh bạch, không trả tiền cho 30% ca chuyển người, đồng thời tránh tranh chấp nguồn khách nếu bán theo học viên đăng ký khóa (giữ phương án tính theo lịch học thử làm hướng mở rộng sau 6 tháng khi đã có dữ liệu đối chứng).

## Nếu chọn hybrid

- Phần nền cố định mua được: Không chọn hybrid (giữ đơn vị thuần theo cuộc hội thoại hoàn thành để khớp 1 job ở Trạm 1 và công thức chi phí–giá ở Trạm 3; sẽ đặt thêm hạn mức cảnh báo chi tiêu khi triển khai thực tế và cân nhắc gói nền nếu mở rộng sang trung tâm quy mô nhỏ dưới 500 cuộc/tháng).
