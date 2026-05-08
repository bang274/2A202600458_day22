# Document Trail — FreeTax AI

## 1. Đối chiếu 5 loại hồ sơ bảo vệ Founder

| # | Loại hồ sơ | Mục đích | Cập nhật khi | Trạng thái FreeTax AI |
|---|-----------|----------|--------------|------------------------|
| 1 | Nhật ký kiểm thử claim AI | Chống Điều 198 (Kera) | Mỗi feature mới + hằng quý | Đã có bản draft từ kết quả pilot |
| 2 | Hồ sơ rà soát điều khoản vendor | Chống vendor risk | Hằng quý + khi vendor đổi | Cần rà soát hợp đồng Gemini API |
| 3 | Nhật ký giám sát giao dịch bất thường | Chống Điều 324 (Pips) | Hằng tuần | Sẽ xây dựng khi thêm module Payment |
| 4 | DPIA / CTIA đã nộp | Tuân thủ PDPL Điều 30 | 1 lần + khi đổi luồng dữ liệu | Đang lên cấu trúc DPIA |
| 5 | Hồ sơ tự phân loại rủi ro AI | Tuân thủ Luật AI VN Điều 9 | Trước launch + khi đổi scope | Chưa làm |

## 2. TOP 1: Hồ sơ quan trọng nhất
**Tên:** `AI_Accuracy_Benchmark_Log.xlsx`
- **Tại sao:** Đây là "lá chắn" chống lại Điều 198 (Lừa dối khách hàng). Nếu bị kiện "quảng cáo láo" về độ chính xác 65%, file này chứng minh Founder đã thực hiện kiểm thử thực tế và không có ý định gian dối.
- **Nội dung:** Ngày test, 10 Invoice mẫu, Kết quả AI, Kết quả Human đối chứng, Tỷ lệ sai số.

## 3. Template Phê duyệt Marketing (Founder Sign-off)

```markdown
# PHIẾU PHÊ DUYỆT NỘI DUNG QUẢNG CÁO
Ngày: [Ngày]
Chiến dịch: [Tên campaign]

Nội dung claim: "[Ví dụ: Chính xác 100%]"
Đối soát kỹ thuật: 
- Có bằng chứng benchmark không? [Có/Không]
- Nếu có, kết quả thực tế là bao nhiêu? [Ví dụ: 65%]
- Mức độ rủi ro (A/B/C): [C]

HÀNH ĐỘNG: 
[ ] Giữ nguyên
[X] Sửa thành: "Chính xác vượt trội dựa trên thực nghiệm..."

CHỮ KÝ FOUNDER: ____________________
(Ký để xác nhận đã rà soát tính trung thực theo Điều 198 BLHS)
```
