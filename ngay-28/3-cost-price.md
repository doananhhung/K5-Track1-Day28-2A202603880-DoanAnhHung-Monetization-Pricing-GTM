# Trạm 3 · Chi phí và giá (ô 2, phần số)

Cách làm: [docs/05](../docs/05-tram-3-chi-phi-va-gia.md). Mọi số chép từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price`. Chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để in số. Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.821 đ | cost, B40 |
| Giá sàn (3 ×) | 5.462 đ / cuộc hoàn thành | price, B23 (mỗi job) hoặc B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 6.000 đ / cuộc hoàn thành (12.600.000 đ / tháng) | price, B29 (một tháng) hoặc B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 5.500 đ / cuộc hoàn thành | price, B6 |
| Biên lãi gộp | 66,9% | price, B21 |
| Ngưỡng sống còn | 57,9% | price, B34 |
| Eval hiện tại | 70,0% | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,0500 USD | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,0258 USD | cost, B20 |
| Cache tiết kiệm | 48,4% | cost, B21 |
| Tổng chi phí một tháng | 3.823.392 đ | cost, B38 |
| Chi phí mỗi job thử | 1.274 đ | cost, B39 |

## Biến thể HITL

- Chọn: A
- Lý do (một câu): Tư vấn viên của trung tâm tự xử lý 900 ca chuyển người (ca khó, đàm phán ưu đãi, yêu cầu gặp người) nên startup chỉ chịu chi phí QA nội bộ 5% (450.000đ/tháng); nếu chọn Biến thể B ôm luôn chuyển người (+5.400.000đ/tháng) thì giá sàn tăng lên 13.176đ/cuộc (27,67 triệu/tháng), vượt xa lương 2 tư vấn viên ca tối (18 triệu/tháng) và làm gãy hành lang giá.

## Giá trần: chọn cách nào

- Lý do chọn: Chọn trần theo Nhân công (50%–70% của 18.000.000đ = 9.000.000đ – 12.600.000đ/tháng, tức tối đa 6.000đ/cuộc hoàn thành), thay vì trần theo Giá trị (10%–25% của 324.000.000đ = 32.400.000đ – 81.000.000đ/tháng, chênh 6,4 lần), vì chủ trung tâm tự đối chiếu được ngay với quỹ lương 2 tư vấn viên ca tối và không chấp nhận gán toàn bộ doanh thu học phí cho riêng chatbot.

## Ngưỡng sống còn

- Một câu: Ở giá bán 5.500đ/cuộc hoàn thành (Biến thể A, chi phí tháng 3.823.392đ không đổi theo containment), ngưỡng sống còn để giữ biên lãi gộp ≥ 60% là containment ≥ 57,9%, thấp hơn 12,1 điểm phần trăm so với eval hiện tại (70,0%), tạo biên an toàn rõ rệt (nếu tụt gần 60% cần tối ưu prompt/dữ liệu trung tâm để giữ containment trước khi nghĩ tới tăng giá).
