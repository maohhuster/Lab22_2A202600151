# Document Trail — HackFlow

**Date:** 08/05/2026
**Người soạn:** Duc Manh (Product Lead)

---

## Bảng đối chiếu 5 loại hồ sơ

| # | Loại hồ sơ | Status | Link/Path | Deadline build |
|---|-----------|--------|-----------|----------------|
| 1 | Nhật ký kiểm thử claim AI | ✗ CHƯA CÓ | — | **Tuần 1 (trước launch)** |
| 2 | Hồ sơ rà soát điều khoản vendor (OpenAI ToS, Supabase, Qdrant) | ✗ CHƯA CÓ | — | **Tuần 2** |
| 3 | Nhật ký giám sát giao dịch bất thường (abuse monitoring) | ✗ CHƯA CÓ | — | Tuần 3 |
| 4 | DPIA / CTIA đã nộp | ✗ CHƯA CÓ | — | **60 ngày sau launch** |
| 5 | Phê duyệt nội dung marketing (founder ký) | ✗ CHƯA CÓ | — | **Trước mỗi post/launch** |

---

## TOP 1 ưu tiên

**Loại:** #4 — DPIA / CTIA

**Lý do:** HackFlow đang dùng OpenAI API và Supabase US để xử lý dữ liệu cá nhân người Việt — đây là chuyển dữ liệu ra nước ngoài không có CTIA, vi phạm PDPL Điều 30 ngay từ ngày đầu có user thật; phạt có thể lên tới 10 lần doanh thu.

---

## Template build trong 1 tuần

**Người chịu trách nhiệm:** Duc Manh (Founder) + Duy Hiếu (infra)

**Tần suất cập nhật:** 1 lần khi setup + review mỗi khi đổi vendor hoặc luồng dữ liệu

### Sample CTIA — HackFlow × OpenAI API

```
CTIA — HackFlow × OpenAI API
Ngày: [DD/MM/YYYY]
Dữ liệu chuyển: Narrative profile text (Tier 3), CV excerpt (Tier 1)
Mục đích: Text embedding để tính semantic similarity trong matching
Biện pháp bảo vệ:
  - Data minimization: chỉ gửi text cần thiết, không gửi email/SĐT
  - OpenAI ZDR plan: data retention = 0 ngày
  - User đã đồng ý trong Privacy Policy điều X
Rủi ro còn lại: Không kiểm soát được model training nếu không dùng ZDR plan
Kết luận: Chấp nhận được SAU KHI bật ZDR plan
Người phê duyệt: Duc Manh — [ký tên + ngày]
```

### Sample Nhật ký kiểm thử claim AI

```
Claim: "Tăng hiệu quả matching X% so với ghép thủ công"
Ngày test: [DD/MM/YYYY]
Phương pháp: [A/B test / time-study / benchmark]
Sample size: [N organizer / N session]
Kết quả đo được: [con số thực tế]
Kết luận: Claim này có thể dùng / KHÔNG thể dùng
Người phê duyệt: Duc Manh — [ký tên + ngày]
```
