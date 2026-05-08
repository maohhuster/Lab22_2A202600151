# Territorial Scope — HackFlow

**Date:** 08/05/2026
**Người soạn:** Duc Manh (Product Lead)

---

## Câu hỏi 1: User EU?

- Có user EU hiện tại: **0** (pre-launch)
- Kế hoạch mở rộng EU 12 tháng: **NO** (focus thị trường VN)
- **Kết luận:** EU AI Act áp dụng = **NO** (hiện tại)
- ⚠️ Lưu ý: Nếu có 1 organizer EU tham gia → EU AI Act trigger ngay; cần review lại file này

---

## Câu hỏi 2: Dữ liệu Việt Nam?

### Loại dữ liệu cá nhân đang xử lý:
1. **Tên, email, SĐT** — khi đăng ký tài khoản (mentor/mentee)
2. **Hành vi** — lịch sử matching, click, preference selection
3. **CV / Portfolio** — upload để extract Tier 1 profile (~60% auto-fill)
4. **Narrative text** — mô tả bản thân, kỳ vọng (Tier 3) → nhạy cảm vì chứa quan điểm cá nhân
5. **Kết quả matching** — ai được ghép với ai → dữ liệu hành vi + quan hệ xã hội

### Có chuyển dữ liệu ra nước ngoài:
| Vendor | Loại dữ liệu chuyển | Kết luận |
|--------|---------------------|---------|
| **OpenAI API** | Narrative text + CV excerpt (để embedding) | PHẢI có CTIA |
| **Supabase cloud US** | Toàn bộ profile user | PHẢI có CTIA |
| **Qdrant Cloud** (nếu dùng cloud) | Vector embeddings | PHẢI có CTIA |

### Kết luận:
- **PDPL áp dụng: YES** (chắc chắn — xử lý dữ liệu cá nhân người VN)
- **CTIA cần thiết: YES** (ít nhất 2 vendor nước ngoài: OpenAI + Supabase)
- **DPIA cần nộp trong 60 ngày** kể từ khi bắt đầu xử lý dữ liệu user thật

---

## Câu hỏi 3: Tầng rủi ro Luật AI VN (Điều 9 — 134/2025/QH15)?

- **Phân loại: TRUNG BÌNH**
- **Lập luận:** HackFlow là hệ thống AI matching ảnh hưởng đến cơ hội nghề nghiệp và học thuật của người dùng (mentor/mentee), có khả năng gây nhầm lẫn hoặc bất công nếu thuật toán có bias — gần tầng Cao, nhưng không thuộc y tế/hành pháp/tài chính nên xếp Trung bình. Nếu sau này mở rộng sang tuyển dụng doanh nghiệp → cần reclassify lên Cao.
- **Nghĩa vụ tương ứng:**
  - Phải dán nhãn rõ "đây là kết quả từ AI" trên mọi output matching
  - Thông báo Bộ KH&CN qua cổng AI quốc gia
  - Không bắt buộc đăng ký CSDL AI quốc gia (chỉ tầng Cao)

---

## 4 deadlines đã note vào Notion

- [x] **1/1/2026** — PDPL hiệu lực *(đã qua — cần tuân thủ ngay)*
- [x] **1/3/2026** — Luật AI VN hiệu lực *(đã qua — cần tuân thủ ngay)*
- [ ] **2/8/2026** — EU AI Act high-risk hiệu lực đầy đủ *(3 tháng nữa — monitor nếu có user EU)*
- [ ] **1/3/2027** — Hết ân hạn cho startup non-health/edu/finance *(10 tháng — deadline cứng)*
