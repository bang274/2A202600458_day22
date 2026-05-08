# Marketing Claims Audit — FreeTax AI

## 1. Bảng rà soát 10 Claims

| STT | Claim trích từ PRD/Landing Page | Mức độ | Bằng chứng / Rủi ro | Honest Version (Dành cho Mức C) |
|-----|-----------------------------------|---------|----------------------|-----------------------------------|
| 1 | "Thay thế 3 ngày làm tay bằng 1 phút" | **C** | **Rủi ro:** Điều 198 BLHS (Lừa dối khách hàng). Không phải invoice nào cũng xử lý được trong 1 phút (file lỗi, multi-currency). | "Tiết kiệm đến 95% thời gian so với làm thủ công cho các loại hóa đơn tiêu chuẩn." |
| 2 | "Chính xác >= 65% ngay lần đầu" | **B** | Đã có kết quả pilot 48-giờ trên 10 mẫu thực tế. Cần log lại kết quả này để làm bằng chứng. | -- |
| 3 | "Dữ liệu được xóa ngay sau phiên làm việc" | **B** | Script `cleanup.sh` chạy tự động sau khi user đóng socket connection hoặc sau 30p inactivity. | -- |
| 4 | "Xử lý dữ liệu tại chỗ (Local Processing)" | **C** | **Rủi ro:** Điều 198. Thực tế Gemini Flash API yêu cầu gửi data lên cloud. Claim "Local" là sai sự thật kỹ thuật. | "Dữ liệu được mã hóa đầu cuối và xử lý trên hạ tầng bảo mật cao, xóa ngay sau khi dùng." |
| 5 | "Cảnh báo sớm khi sắp vượt ngưỡng thuế" | **A** | Logic toán học dựa trên dữ liệu thu nhập lũy kế user cung cấp. | -- |
| 6 | "Tạo file XML khai thuế chuẩn HTKK" | **B** | Đã verify output với phần mềm HTKK v5.x của Tổng cục Thuế. | -- |
| 7 | "Chi phí rẻ nhất thị trường" | **C** | **Rủi ro:** Quảng cáo so sánh/thổi phồng. Chưa có khảo sát giá toàn bộ đối thủ (nếu có). | "Giải pháp tối ưu chi phí cho freelancer với mức phí chỉ từ 2,000đ/tài liệu." |
| 8 | "Cập nhật ngay khi có thông tư mới" | **B** | Quy trình update prompt/logic định kỳ hàng quý bởi team chuyên gia. | -- |
| 9 | "AI không chắc chắn — vui lòng xác nhận lại" | **A** | Feature Fallback UX đã hiển thị rõ ràng cho user. (Tính minh bạch cao). | -- |
| 10 | "Bảo mật tuyệt đối dữ liệu thu nhập" | **C** | **Rủi ro:** Không có gì là "tuyệt đối". Vi phạm PDPL nếu xảy ra rò rỉ mà claim như vậy. | "Cam kết bảo vệ dữ liệu theo tiêu chuẩn PDPL và mã hóa chuẩn công nghiệp." |

## 2. Cam kết của Founder
- **Hành động ngay:** Sửa 4 câu Mức C trên Landing Page và Pitch Deck.
- **Quy trình:** Mọi claim marketing mới phải được đối chiếu với kết quả benchmark kỹ thuật trước khi publish.
- **Lưu trữ:** Giữ file `benchmark_results.json` làm bằng chứng cho claim "65% độ chính xác".
