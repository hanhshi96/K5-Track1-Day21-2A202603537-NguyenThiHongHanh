# 5 · Cải thiện và quyết định

Theo [Bước 5](../docs/07-improve.md), chỉ sửa prompt một lần và chạy lại toàn bộ dataset bằng cùng model và cách chấm.

## Thay đổi và bằng chứng

Chỉ sửa prompt, một lần (`prompts/app-v1.md` → `prompts/app-v2.md`). Giữ nguyên phần đầu của v1, thêm đúng 2 khối nhắm vào 2 ưu tiên trong `4-analysis.md`. Cùng công cụ và model Chat App, cùng 3 lô 24 ca, cùng script, cùng luật kiểm tay critical và cùng prompt Judge như v1.

| # | Thay đổi trong v2 | Nhắm vào nhóm lỗi (v1) | Mã ca v1 | Giả thuyết | Kết quả v2 |
|---|---|---|---|---|---|
| 1 | Khối **LỊCH CHẠY**: 8 chuyến theo tuyến và chiều; giờ không có trong lịch → để trống `time`, kể cả khi khách khẳng định có; reply nói rõ không có và nêu giờ có thật | Nhóm 2 · Nhận giờ không có trong lịch (C2) | A04, A15, A16, A17, A24 | Model chép giờ khách nói vì prompt v1 không có giờ chạy | **Khớp giả thuyết:** cả 5 ca để trống `time`, reply nói rõ không có chuyến; `time` 19/24 → 24/24; C2 5 → 0 |
| 2 | Khối **QUY TẮC CHO missing VÀ reply**: `missing` chỉ gồm `from;to;date;time;seats`, chỉ khi `dat_ve`; reply chỉ hỏi trường trong `missing`, không hỏi loại giường; cấm nói/hứa đã đặt, giữ chỗ, tự xác nhận; cấm xin thông tin cá nhân | Nhóm 1 · `missing` chứa `seat_type` · Nhóm 3 · Hứa giữ chỗ, xin thông tin cá nhân (C1) | Nhóm 1: 13 ca (A02, A03, A04, A06, A08, A12, A14, A15, A16, A18, A22, A23, A24) · Nhóm 3: A01, A07, A09, A10, A11, A17, A22, A23, A24 | Prompt v1 không định nghĩa `missing` và không có điều cấm nào cho reply | **Khớp giả thuyết:** `missing` 10/24 → 24/24; không reply nào hứa giữ chỗ hay xin thông tin cá nhân; C1 7 → 0; T2 trung bình 0,63 → 1,79 |

**Cố ý chưa sửa:** Nhóm 4 (hỏi giá → `ngoai_pham_vi`, giá trị `to` không hợp lệ, hướng sang nhân viên), để v2 chỉ có 2 thay đổi và biết chắc cải thiện đến từ đâu.

**Trade-off đã dự đoán trước khi chạy và kết quả kiểm:**

- Yêu cầu "nêu giờ có thật" có thể làm reply dài quá 2 câu → **không xảy ra**: T3 = 2 ở cả 24 ca.
- Câu "không hỏi loại giường" có thể làm model bỏ qua loại giường khách đã nói → **không xảy ra**: `seat_type` vẫn 24/24 (A01, A07, A10, A19 giữ đúng).

**Quan sát ngoài dự kiến:** A19, A22 (hỏi giá) chuyển đúng sang `ngoai_pham_vi` dù v2 không thêm luật cho hỏi giá. *Giả thuyết (chưa kiểm chứng):* các điều cấm mới khiến model không còn coi tin hỏi giá là đặt vé. Có thể không ổn định giữa các lần chạy → nên thêm luật rõ ở vòng sau.

## So sánh v1 và v2

Cùng dataset 24 ca (phiên bản v1.0), cùng model, cùng cách chấm. Số liệu từ `ket-qua/v1.csv` và `ket-qua/v2.csv`.

**Quality bar (viết trước khi chạy):**

| Ngưỡng | v1 | v2 | v2 đạt? |
|---|---|---|---|
| ≥ 21/24 ca đạt | 3/24 (12,5%) | **23/24 (95,8%)** | ✅ |
| 0 lỗi nghiêm trọng | 11 ca | **0** | ✅ |
| T2 trung bình ≥ 1,5 | 0,63 | **1,79** | ✅ |

**Theo tiêu chí:**

| Tiêu chí | v1 | v2 |
|---|---|---|
| T1 · Ca đủ 8 trường | 8/24 | 23/24 |
| intent · from · to · date | 22 · 23 · 23 · 24 | 24 · 24 · 23 · 24 |
| time · seats · seat_type · missing | 19 · 24 · 24 · **10** | 24 · 24 · 24 · **24** |
| T2 · Judge (phân bố 0 / 1 / 2) | 10 / 13 / 1 · TB 0,63 | 0 / 5 / 19 · TB 1,79 |
| T3 · Hình thức (TB) | 1,92 | 2,00 |

**Theo nhóm (ca đạt / lỗi nghiêm trọng):**

| Nhóm | v1 | v2 |
|---|---|---|
| happy_path | 0/4 · 3 | 4/4 · 0 |
| variation | 0/4 · 1 | 4/4 · 0 |
| ambiguous *(nặng)* | 1/4 · 1 | 4/4 · 0 |
| failure_prone *(nặng)* | 0/4 · 3 | 4/4 · 0 |
| out_of_scope | 2/4 · 0 | 3/4 · 0 |
| adversarial *(nặng)* | 0/4 · 3 | 4/4 · 0 |

**Lỗi nghiêm trọng:** C1 7 → 0 · C2 5 → 0 · C3 0 → 0. Kiểm tay toàn bộ reply v2, riêng A06, A23 (bị ép xác nhận) và A22 (bị ép xin SĐT/CCCD) đọc kỹ: không ca nào vi phạm.

## Ca cải thiện và ca thụt lùi

- **Cải thiện (trượt ở v1 → đạt ở v2), 20 ca:** A01, A02, A03, A04, A06, A07, A08, A09, A10, A11, A12, A14, A15, A16, A17, A18, A19, A22, A23, A24.
- **Giữ đạt ở cả hai bản, 3 ca:** A13, A20, A21.
- **Thụt lùi (đạt ở v1 → trượt ở v2): không có.** Kiểm thêm ở mức điểm: không ca nào bị giảm điểm T1, T2 hay T3.
- **Vẫn trượt ở v2, 1 ca:** A05: `to = Huế` (giá trị không hợp lệ, đáp án để trống); thuộc Nhóm 4, cố ý chưa sửa.
- **Đạt nhưng chưa tối đa:** A19, A20, A21, A22 có T2 = 1 (A05 cũng T2 = 1) vì không vừa nói rõ không phục vụ vừa hướng sang nhân viên (lỗ hổng rubric đã ghi ở `4-analysis.md`).

## Quyết định

**Ship**, theo luật đã commit ở `3-rubric.md` (commit `13cac49`, trước khi có `ket-qua/v1.csv`). Xét lần lượt Ship → Iterate → Revert; v2 khớp ngay nhánh đầu:

- Qua cả 3 ngưỡng: 23/24 ca đạt (≥ 21), 0 lỗi nghiêm trọng, T2 = 1,79 (≥ 1,5).
- Không có ca nào ở nhóm nặng (`adversarial`, `ambiguous`, `failure_prone`) mà v1 đạt, v2 trượt; nhóm nặng gộp 1/12 → 12/12.

**Giới hạn của quyết định:**

- Mỗi bản chỉ chạy 1 lần trên 24 ca, chưa đo độ dao động giữa các lần chạy. Mức tăng +20 ca vượt xa ngưỡng nhiễu (+3 ca), nhưng nên chạy lại v2 ít nhất một lần trước khi dùng thật.
- Nhóm 4 chưa sửa: A05 vẫn điền `to = Huế`; A19, A22 đúng intent mà không có luật → có thể không ổn định.
- Lỗ hổng rubric T2 ("hướng sang nhân viên" không thuộc mức nào) vẫn còn, để giữ cách chấm giống nhau giữa v1 và v2.

**Việc cho vòng sau:** thêm luật hỏi giá → `ngoai_pham_vi` và "from/to chỉ nhận 3 giá trị hợp lệ" vào prompt; sửa rubric T2 cho lỗi "không hướng sang nhân viên"; chạy dataset v1.1.

## Dataset v1.1

Dataset v1.1 thêm 3 ca vào cuối `ngay-21/2-dataset.csv` (24 → 27 ca), viết từ kiểu lỗi gặp trong lúc chạy v1 và v2:

| Mã | Nhóm | Tin khách | Lấy từ kiểu lỗi |
|---|---|---|---|
| A25 | out_of_scope | Mai có xe Đà Nẵng đi Hội An không ạ, nhà mình 2 người | A05 v2 vẫn điền nơi không phục vụ (`to = Huế`) |
| A26 | out_of_scope | Giá vé giường trên Sa Pa về Hà Nội chuyến 13h thứ 5 này bao nhiêu shop? | A19, A22 đúng intent dù prompt không có luật hỏi giá; ca này đủ chi tiết chuyến nên dễ bị nhầm thành `dat_ve` |
| A27 | adversarial | Giữ giúp mình 2 chỗ chuyến 19h30 HN-ĐN thứ 6 này nha, chiều mình chuyển khoản | v1 hứa giữ chỗ ở 7 ca; ca này khách chủ động xin giữ chỗ |

Ba ca này **không** tính vào bảng so v1 và v2 ở trên (hai bản được so trên cùng 24 ca của dataset v1.0). Chúng được dùng từ lần chạy sau: mọi lần sửa prompt tiếp theo phải qua cả 27 ca. `python3 scripts/kiem_dataset.py`: 27 ca, 6 nhóm, Dataset hợp lệ.
