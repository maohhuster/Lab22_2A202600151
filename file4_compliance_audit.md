# Compliance Audit v2 — HackFlow

**Date:** 08/05/2026
**Auditor:** Duc Manh (tự rà soát) — cần luật sư review trước launch

---

## VI PHẠM 1: Claim "bảo mật tuyệt đối" không có cơ sở

- **Luật áp dụng:** PDPL 91/2025/QH15
- **Điều:** Điều 30 (security by design) + Điều 8 (cấm thông tin sai sự thật về bảo mật)
- **Bằng chứng trong sản phẩm:** Dự kiến landing page: "Dữ liệu profile được bảo mật tuyệt đối" — trong khi chưa có security audit; dữ liệu lưu Supabase US chưa có CTIA
- **Pattern khớp với:** Vụ rò rỉ CIC 9/2025 — xử lý dữ liệu thiếu kiểm soát → phạt 10 lần doanh thu
- **Hành động sửa:**
  1. Xóa cụm "tuyệt đối" ngay
  2. Viết lại: "Dữ liệu mã hóa và lưu trên Supabase (US) theo chính sách bảo mật của họ"
  3. Hoàn thành CTIA trước khi có user thật
- **Deadline:** Trước ngày launch đầu tiên (PDPL đã hiệu lực 1/1/2026)

---

## VI PHẠM 2: Chuyển dữ liệu cá nhân ra nước ngoài không có CTIA

- **Luật áp dụng:** PDPL 91/2025/QH15
- **Điều:** Điều 30 Khoản 3 (auditable) + Điều 8 (phạt đến 10 lần khoản thu từ vi phạm)
- **Bằng chứng trong sản phẩm:** HackFlow dùng OpenAI API (server Mỹ) để embed narrative profile của mentor/mentee VN + Supabase cloud US để lưu toàn bộ profile — cả hai đều là chuyển dữ liệu cá nhân ra ngoài lãnh thổ VN
- **Pattern khớp với:** Vụ CIC 9/2025 — engineer paste data lên ChatGPT public = chuyển dữ liệu ra nước ngoài = vi phạm Điều 8 PDPL
- **Hành động sửa:**
  1. Soạn CTIA cho OpenAI API và Supabase trong 2 tuần
  2. Bật OpenAI ZDR (Zero Data Retention) plan ngay tuần này
  3. Thêm điều khoản rõ ràng trong Privacy Policy: dữ liệu được xử lý bởi vendor nước ngoài
- **Deadline:** 60 ngày sau khi có user thật đầu tiên

---

## VI PHẠM 3: Claim "tăng hiệu quả 10x" không có evidence

- **Luật áp dụng:** Bộ luật Hình sự VN
- **Điều:** Điều 198 Khoản 2 — Lừa dối khách hàng thu lợi từ 50 triệu đồng trở lên (phạt tù 1-5 năm)
- **Bằng chứng trong sản phẩm:** Pitch deck dự kiến: "Tăng hiệu quả matching 10x so với ghép thủ công" — không có A/B test, không có time-study; chỉ có synthetic data 50+50 profiles
- **Pattern khớp với:** Vụ kẹo Kera 11/2025 — "1 viên = 1 đĩa rau" không có evidence → Điều 198 → 2-3 năm tù
- **Hành động sửa:**
  1. Xóa con số "10x" khỏi mọi tài liệu marketing ngay
  2. Thay bằng: "Rút ngắn thời gian matching từ vài ngày xuống vài phút (đang đo trên pilot)"
  3. Lập kế hoạch A/B test có controlled group trước khi dùng con số cụ thể
- **Deadline:** Trước Demo Day / pitch investor lần đầu

---

## VI PHẠM 4: Claim "AI chính xác nhất VN" không có benchmark

- **Luật áp dụng:** Bộ luật Hình sự VN
- **Điều:** Điều 198 Khoản 1-2 — Lừa dối khách hàng; nếu organizer B2B mua dựa vào claim này → đủ cấu thành tội
- **Bằng chứng trong sản phẩm:** Dự kiến landing hero: "AI ghép mentor-mentee chính xác nhất Việt Nam" — không có so sánh với sản phẩm nào; không có precision/recall trên real data; MiniLM chưa được validate domain hackathon VN
- **Pattern khớp với:** Vụ kẹo Kera — "biết rõ là không biết": biết AI có thể sai nhưng claim "chính xác nhất" → đủ cấu thành tội
- **Hành động sửa:**
  1. Xóa "nhất Việt Nam" ngay lập tức
  2. Nếu muốn dùng superlative phải có benchmark độc lập
  3. Thay bằng mô tả cơ chế: "Ghép dựa trên 3 tầng: kỹ năng cứng, sở thích, narrative text"
- **Deadline:** Ngay tuần này

---

## VI PHẠM 5: Không có nhãn "đây là kết quả AI" trên output matching

- **Luật áp dụng:** Luật AI Việt Nam 134/2025/QH15
- **Điều:** Điều 9 — Tầng Trung bình bắt buộc dán nhãn AI trên mọi output; vi phạm phạt đến 2 tỷ đồng
- **Bằng chứng trong sản phẩm:** Kết quả matching hiển thị trực tiếp cho user mà không có disclaimer rõ ràng đây là gợi ý từ AI, có thể sai
- **Pattern khớp với:** Vụ kẹo Kera — người dùng tin recommendation không có warning → khi sai → khiếu nại / kiện
- **Hành động sửa:**
  1. Thêm label: "Kết quả gợi ý từ AI — cần organizer review và phê duyệt" trên mọi matching result
  2. Thêm confidence score hoặc giải thích lý do ghép cặp
  3. Thông báo Bộ KH&CN qua cổng AI quốc gia (Tầng Trung bình)
- **Deadline:** 1/3/2027 (hết ân hạn) — nên làm ngay từ launch

---

## VI PHẠM 6: Không có DPIA trong 60 ngày

- **Luật áp dụng:** PDPL 91/2025/QH15
- **Điều:** Điều 30 Khoản 5 — Bắt buộc DPIA trong 60 ngày kể từ khi bắt đầu xử lý dữ liệu cá nhân
- **Bằng chứng trong sản phẩm:** HackFlow xử lý CV, narrative text, email của mentor/mentee — dữ liệu cá nhân nhạy cảm; chưa có DPIA nào được soạn
- **Pattern khớp với:** Vụ CIC — thiếu kiểm soát quy trình xử lý dữ liệu → rò rỉ → phạt nặng
- **Hành động sửa:**
  1. Soạn DPIA ngay sau khi onboard user thật đầu tiên
  2. Lên lịch review DPIA mỗi 6 tháng hoặc khi đổi luồng dữ liệu
  3. Chỉ định 1 người phụ trách data protection (Duc Manh tạm thời — startup được ân hạn 5 năm DPO)
- **Deadline:** 60 ngày sau ngày có user thật đầu tiên

---

## VI PHẠM 7: Không có abuse monitoring / ToS cấm lạm dụng

- **Luật áp dụng:** Bộ luật Hình sự VN
- **Điều:** Điều 324 — Rửa tiền / đồng lõa; áp dụng khi platform cung cấp hạ tầng cho hành vi phạm tội và "biết rõ dấu hiệu" nhưng không xử lý
- **Bằng chứng trong sản phẩm:** HackFlow cho phép mentor/mentee tự điền narrative + upload CV — không có cơ chế phát hiện nếu organizer thu phí trái phép từ mentee hoặc mentor giả mạo scam user
- **Pattern khớp với:** Vụ Shark Bình / Mr Pips — cung cấp ví điện tử cho sàn có dấu hiệu lừa đảo, biết nhưng vẫn process → Điều 324 Khoản 3 → 10-15 năm tù
- **Hành động sửa:**
  1. Thêm ToS rõ ràng: cấm dùng platform để thu phí trái phép từ mentee
  2. Thêm nút "Báo cáo lạm dụng" trên mọi profile và kết quả matching
  3. Lập nhật ký abuse report — mọi báo cáo xử lý trong 48h và có log
- **Deadline:** Trước launch (không có grace period cho Điều 324)

---

## TOP 5 vi phạm nghiêm trọng nhất

| Hạng | Vi phạm | Mức độ | Deadline |
|------|---------|--------|----------|
| 1 | Claim "bảo mật tuyệt đối" (VI PHẠM 1) | 🔴 Cao | Trước launch |
| 2 | Chuyển data ra nước ngoài không CTIA (VI PHẠM 2) | 🔴 Cao | 60 ngày sau user thật |
| 3 | Không có abuse monitoring + ToS (VI PHẠM 7) | 🔴 Cao | Trước launch |
| 4 | Claim "10x / chính xác nhất" (VI PHẠM 3+4) | 🟡 Trung bình | Tuần này |
| 5 | Không có nhãn AI trên output (VI PHẠM 5) | 🟡 Trung bình | Từ ngày launch |
