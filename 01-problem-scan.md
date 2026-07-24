
# 🔍 Phase 1 — SCAN: Tìm kiếm cơ hội (Cá nhân)

Dùng **4 Lenses** quét qua vận hành của các công ty thành viên Vingroup.

| # | Subsidiary | Lens | Mô tả ngắn bài toán |
|---|------------|------|---------------------|
| 1 | **Xanh SM** | Tốn thời gian | Xanh SM Tốn thời gian Điều phối xe thủ công gây tăng thời gian đón khách. |
| 2 | **Xanh SM** | Lặp lại | Xanh SM Lặp lại Điều phối sạc EV chưa tối ưu theo SOC và tải trạm. |
| 3 | **Xanh SM** | Lặp lại | Xanh SM Lặp lại Phân loại ticket CSKH thủ công. |
| 4 | **Xanh SM** | Pain từ người khác | Điều tra gian lận khác chuyến xe bằng cách xem log GPS thủ công. |
| 5 | **Xanh SM** | AI-upgrade  | Dự báo nhu cầu và phân bổ xe theo kinh nghiệm. |

---

# 🃏 Phase 2 — QUICK-ASSESS: 3 Quick Problem Cards (Cá nhân)

Chọn top 3 từ danh sách SCAN: **#2 (Xanh SM chưa tối ưu sạc), #4 (Xanh SM driver gian lân chuyến xe), #5 (Xanh SM nâng cấp phân bổ xe bằng AI).**

## Thẻ bài toán: Card #2 — Xanh SM Điều phối sạc EV

```text
┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #2                                       │
│                                                             │
│ Bài toán: Điều phối xe điện đến trạm sạc phù hợp dựa trên   │
│ mức pin (SOC) và tình trạng trạm sạc hiện tại.              │
│ Công ty thành viên: [x] Xanh SM (GSM)                       │
│                                                             │
│ Ai đang đau? Tài xế (chờ sạc), Điều phối viên (quá tải)     │
│                                                             │
│ Workflow thủ công hiện tại (5 bước):                        │
│   1. Tài xế báo mức pin qua ứng dụng/tổng đài               │
│   → 2. Điều phối viên kiểm tra vị trí xe                    │
│   → 3. Tra cứu thủ công trạm sạc còn trụ trống              │
│   → 4. Chọn trạm phù hợp và hướng dẫn tài xế                │
│   → 5. Theo dõi quá trình xe đến trạm sạc                   │
│                                                             │
│ Bước nào tốn nhất? Bước 3-4 (⏱ 10 phút/lượt)                │
│ AI có thể nhảy vào hỗ trợ ở bước nào? Bước 3-4              │
│ (Tự động phân tích SOC → Chọn trạm tối ưu → Draft hướng dẫn)│
│                                                             │
│ Đo thành công bằng gì (Metric có số)?                       │
│ Giảm thời gian điều phối sạc từ 12 phút → dưới 3 phút.     │
│                                                             │
│ Quick Architecture: [x] LLM Feature + Rule Engine           │
└─────────────────────────────────────────────────────────────┘



## Thẻ bài toán: Card #4 — Xanh SM Phát hiện gian lận chuyến xe

```text
┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #4                                       │
│                                                             │
│ Bài toán: Điều tra các chuyến xe có dấu hiệu gian lận dựa   │
│ trên dữ liệu GPS và lịch sử vận hành.                       │
│ Công ty thành viên: [x] Xanh SM (GSM)                       │
│                                                             │
│ Ai đang đau? Bộ phận Kiểm soát vận hành (Operation Control) │
│                                                             │
│ Workflow thủ công hiện tại (5 bước):                        │
│   1. Nhận cảnh báo từ hệ thống hoặc khiếu nại khách hàng    │
│   → 2. Mở lịch sử chuyến xe                                 │
│   → 3. Kiểm tra thủ công GPS và thời gian di chuyển         │
│   → 4. So sánh với quy định vận hành                        │
│   → 5. Lập báo cáo và chuyển cấp xử lý                      │
│                                                             │
│ Bước nào tốn nhất? Bước 3-4 (⏱ 20 phút/vụ việc)             │
│ AI có thể nhảy vào hỗ trợ ở bước nào? Bước 3-4              │
│ (Phân tích GPS → Phát hiện bất thường → Draft báo cáo)      │
│                                                             │
│ Đo thành công bằng gì (Metric có số)?                       │
│ Giảm thời gian điều tra từ 25 phút → dưới 8 phút.           │
│                                                             │
│ Quick Architecture: [x] ML Anomaly Detection + LLM Summary  │
└─────────────────────────────────────────────────────────────┘



## Thẻ bài toán: Card #5 — Xanh SM Dự báo nhu cầu và phân bổ xe

```text
┌─────────────────────────────────────────────────────────────┐
│ QUICK PROBLEM CARD #5                                       │
│                                                             │
│ Bài toán: Dự báo nhu cầu đặt xe theo khu vực để phân bổ     │
│ đội xe trước giờ cao điểm.                                  │
│ Công ty thành viên: [x] Xanh SM (GSM)                       │
│                                                             │
│ Ai đang đau? Điều phối viên, Quản lý vận hành               │
│                                                             │
│ Workflow thủ công hiện tại (5 bước):                        │
│   1. Theo dõi số lượng cuốc xe lịch sử                      │
│   → 2. Ước lượng khu vực đông khách theo kinh nghiệm        │
│   → 3. Điều chuyển xe thủ công                              │
│   → 4. Theo dõi tình trạng xe trong giờ cao điểm            │
│   → 5. Điều chỉnh lại khi thiếu hoặc dư xe                  │
│                                                             │
│ Bước nào tốn nhất? Bước 2-3 (⏱ 30 phút/ca trực)             │
│ AI có thể nhảy vào hỗ trợ ở bước nào? Bước 2-3              │
│ (Dự báo nhu cầu → Đề xuất phân bổ xe tối ưu)                │
│                                                             │
│ Đo thành công bằng gì (Metric có số)?                       │
│ Giảm xe chạy rỗng 15%, giảm ETA đón khách 10%.              │
│                                                             │
│ Quick Architecture: [x] Time-series Forecasting + LLM       │
└─────────────────────────────────────────────────────────────┘