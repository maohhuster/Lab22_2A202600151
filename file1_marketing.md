# Marketing Claims Audit — HackFlow

**Ngày rà soát:** 08/05/2026
**Người rà soát:** Duc Manh (Product Lead)

## Bảng claim audit

| # | Câu gốc (dự kiến dùng) | Vị trí | Mức | Evidence hiện có | Honest version | Action |
|---|------------------------|--------|-----|------------------|----------------|--------|
| 1 | "AI ghép mentor-mentee chính xác nhất Việt Nam" | Landing hero | C | Không có benchmark so sánh thị trường | "AI ghép mentor-mentee tự động dựa trên 3 tầng profile: kỹ năng, sở thích, narrative" | Xóa/sửa trước launch |
| 2 | "Tăng hiệu quả matching 10x so với ghép thủ công" | Pitch deck | C | Chưa có A/B test; chỉ có synthetic data 50+50 | "Rút ngắn thời gian ghép từ vài ngày xuống vài phút (đo trên synthetic data — đang thu thập real data)" | Thêm disclaimer |
| 3 | "AI hiểu sâu nhu cầu mentor và mentee" | Landing | C | MiniLM chưa được validate trên domain hackathon VN | "AI phân tích profile văn bản và tính độ tương thích kỹ năng — độ chính xác đang được cải thiện" | Sửa ngay |
| 4 | "Matching chính xác theo thuật toán Gale-Shapley" | Tech page | A | Đã implement + có code + unit test | Giữ nguyên — claim kỹ thuật có thể verify | OK |
| 5 | "Tiết kiệm 80% thời gian tổ chức hackathon" | Pitch deck | C | Không có time-study với organizer thật | "Tự động hóa quy trình ghép cặp — organizer chỉ cần review và phê duyệt kết quả cuối" | Sửa trước Demo Day |
| 6 | "Phù hợp với mọi quy mô hackathon" | Landing | B | Đã test 50 mentor + 50 mentee (synthetic) | "Đã test quy mô 50-100 người (synthetic data); đang thu thập feedback từ organizer thật" | Thêm disclaimer quy mô |
| 7 | "Nền tảng AI mentor-mentee đầu tiên tại Việt Nam" | PR/LinkedIn | B | Chưa có nghiên cứu thị trường đầy đủ | "Một trong những nền tảng đầu tiên tập trung AI matching cho hackathon tại Việt Nam" | Cẩn thận — cần verify |
| 8 | "Dữ liệu profile được bảo mật tuyệt đối" | Privacy | C | Chưa có security audit; dùng Supabase cloud US chưa có CTIA | "Dữ liệu mã hóa và lưu trên Supabase (US) theo chính sách bảo mật của họ" | PHẢI sửa — rủi ro pháp lý cao |

## Thống kê
- Tổng số claim: **8**
- Mức A: **1** | Mức B: **2** | Mức C: **5**

## TOP 3 priority sửa ngay
1. **#8** — "bảo mật tuyệt đối" → vi phạm PDPL Điều 30; sửa trước khi có bất kỳ user nào
2. **#1** — "chính xác nhất VN" → không có evidence + không có benchmark → vùng Điều 198
3. **#3** — "AI hiểu sâu" → claim về capability AI chưa được validate → vùng Điều 198
