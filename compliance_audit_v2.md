# Compliance Audit V2 — FreeTax AI

Rà soát sản phẩm dựa trên Luật AI VN, PDPL và 3 vụ án điển hình (Kera, Pips, CIC).

---

## Danh sách 7 vi phạm tiềm năng

### VI PHẠM 1: Quảng cáo "Xử lý tại chỗ - Local Processing"
- **Luật áp dụng:** Bộ luật Hình sự VN (Điều 198 - Lừa dối khách hàng) / Luật AI VN.
- **Điều:** Điều 198 BLHS.
- **Bằng chứng trong sản phẩm:** "Chúng tôi tin rằng hiển thị Trust Signal rõ ràng (Local Processing)... sẽ giúp user tự tin upload." (Trích Hypothesis 1 - PRD).
- **Pattern khớp với:** **Vụ kẹo Kera** (Thổi phồng tính năng kỹ thuật để lấy lòng tin).
- **Hành động sửa:** Gỡ bỏ từ "Local" nếu thực tế vẫn gọi API Gemini Flash. Thay bằng "Cloud-based encrypted processing with instant deletion".
- **Deadline:** Sửa ngay trong tuần 1.

### VI PHẠM 2: Thiếu cơ chế thu thập đồng ý rõ ràng cho dữ liệu nhạy cảm
- **Luật áp dụng:** Luật BVDLCN (PDPL) 91/2025/QH15.
- **Điều:** Điều 11 (Hình thức đồng ý) & Điều 30 (Xử lý dữ liệu cá nhân nhạy cảm).
- **Bằng chứng trong sản phẩm:** Flow hiện tại cho phép user upload Invoice (chứa CCCD, MST, Thu nhập) mà chưa có checkbox "Tôi đồng ý cho FreeTax AI xử lý dữ liệu nhạy cảm...".
- **Pattern khớp với:** **Vụ rò rỉ CIC** (Xử lý dữ liệu tài chính mà không có quy trình bảo mật/đồng ý chặt chẽ).
- **Hành động sửa:** Thêm popup "Explicit Consent" trước khi upload file đầu tiên. Giải thích rõ dữ liệu dùng làm gì, xóa khi nào.
- **Deadline:** Trước khi chạy Beta 1.

### VI PHẠM 3: Claim "Chính xác >= 65%" mà không có disclaimer
- **Luật áp dụng:** Bộ luật Hình sự VN (Điều 198) / Luật AI VN (Minh bạch AI).
- **Điều:** Điều 13 Luật AI VN (Nghĩa vụ minh bạch).
- **Bằng chứng trong sản phẩm:** Landing page hiển thị "Độ chính xác 65%" như một lời khẳng định tuyệt đối.
- **Pattern khớp với:** **Vụ kẹo Kera** (Dùng số liệu 1 viên kẹo = 1 đĩa rau mà thực tế chỉ có 0.9% xơ).
- **Hành động sửa:** Thêm footnote: "Kết quả dựa trên thử nghiệm nội bộ với 10 loại invoice phổ biến. Kết quả thực tế có thể thay đổi tùy chất lượng file."
- **Deadline:** Sửa landing page ngay.

### VI PHẠM 4: Rủi ro "Rửa tiền" qua tích hợp cổng thanh toán chưa cấp phép
- **Luật áp dụng:** Bộ luật Hình sự VN (Điều 324 - Rửa tiền).
- **Điều:** Điều 324 BLHS.
- **Bằng chứng trong sản phẩm:** Dự định thu phí qua "Ví điện tử/Crypto" để tối ưu chi phí cho Freelancer quốc tế.
- **Pattern khớp với:** **Vụ Mr Pips / Shark Bình** (Biết sàn có dấu hiệu tội phạm/chưa cấp phép nhưng vẫn vận hành thanh toán qua Ngân Lượng).
- **Hành động sửa:** Chỉ tích hợp với các cổng trung gian thanh toán được Ngân hàng Nhà nước VN cấp phép. Không nhận Crypto trực tiếp từ user VN.
- **Deadline:** Trước khi tích hợp module Payment.

### VI PHẠM 5: Không có "Người đại diện bảo vệ dữ liệu" (DPO)
- **Luật áp dụng:** Luật BVDLCN (PDPL) 91/2025/QH15.
- **Điều:** Điều 30 (Tổ chức xử lý dữ liệu cá nhân nhạy cảm phải có bộ phận/cá nhân phụ trách).
- **Bằng chứng trong sản phẩm:** Team hiện tại chỉ có Founder/Dev, chưa chỉ định ai chịu trách nhiệm giải trình về dữ liệu.
- **Pattern khớp với:** **Vụ rò rỉ CIC** (Khi sự cố xảy ra, không có đầu mối chịu trách nhiệm xử lý và báo cáo Bộ Công an trong 72h).
- **Hành động sửa:** Founder tạm thời kiêm nhiệm DPO, tạo email `dpo@freetax.ai` để nhận phản hồi. Ghi rõ trong Privacy Policy.
- **Deadline:** Trước 01/01/2026.

### VI PHẠM 6: Chưa thực hiện phân loại rủi ro AI
- **Luật áp dụng:** Luật AI Việt Nam 134/2025/QH15.
- **Điều:** Điều 9 (Phân loại rủi ro AI).
- **Bằng chứng trong sản phẩm:** Sản phẩm AI xử lý dữ liệu tài chính công dân nhưng chưa có hồ sơ phân loại gửi Bộ KH&CN.
- **Pattern khớp với:** Pattern vi phạm hành chính mới của Luật AI 2026.
- **Hành động sửa:** Hoàn thành form tự đánh giá rủi ro (Self-assessment) theo checklist của Bộ KH&CN.
- **Deadline:** Trước 01/03/2026.

### VI PHẠM 7: Thiếu cơ chế "Quyền được quên" (Right to be forgotten)
- **Luật áp dụng:** Luật BVDLCN (PDPL) 91/2025/QH15.
- **Điều:** Điều 16 (Quyền xóa dữ liệu).
- **Bằng chứng trong sản phẩm:** Dashboard chưa có nút "Xóa vĩnh viễn tài khoản và mọi dữ liệu thuế".
- **Pattern khớp với:** Tiêu chuẩn tuân thủ quốc tế (GDPR/PDPL).
- **Hành động sửa:** Code thêm tính năng `Delete Account` - thực thi xóa vật lý (hard delete) trong DB và log.
- **Deadline:** Trước khi launch chính thức.

### VI PHẠM 8: Claim "Thay thế 3 ngày làm tay bằng 1 phút"
- **Luật áp dụng:** Bộ luật Hình sự VN (Điều 198 - Lừa dối khách hàng).
- **Điều:** Điều 198 BLHS.
- **Bằng chứng trong sản phẩm:** Aha moment statement "thay thế 3 ngày làm tay bằng 1 phút" không có context cụ thể về độ phức tạp của hóa đơn.
- **Pattern khớp với:** **Vụ kẹo Kera** (Dùng hình ảnh so sánh cực đoan 1 viên kẹo = 1 đĩa rau mà không có cơ sở khoa học đồng đều).
- **Hành động sửa:** Đổi lại thành "Tiết kiệm đến 95% thời gian so với làm thủ công cho các loại hóa đơn tiêu chuẩn."
- **Deadline:** Sửa trong bộ material launch.

---

## Tổng kết Audit
FreeTax AI có rủi ro cao nhất ở mảng **Marketing Claim (giống Kera)** và **Xử lý dữ liệu nhạy cảm (PDPL)**. Việc sửa đổi nội dung quảng cáo và thêm cơ chế Consent là ưu tiên số 1 để tránh rủi ro hình sự cho Founder.
