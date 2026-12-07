# 4 · Kết quả v1 và phân tích lỗi

Theo [Bước 4](../docs/06-run.md), lưu output cùng cột điểm trong `ket-qua/v1.csv`.

## Kết quả theo tiêu chí và nhóm tình huống

Chạy prompt v1 trên dataset 24 ca (6 nhóm × 4 ca), một Chat App mới, 3 lô × 8 ca. Chấm theo `3-rubric.md` đã commit trước khi chạy.

**So với quality bar:**

| Ngưỡng | v1 | Đạt? |
|---|---|---|
| ≥ 21/24 ca đạt | 3/24 (12,5%): A13, A20, A21 | ❌ |
| 0 lỗi nghiêm trọng | 11 ca | ❌ |
| T2 trung bình ≥ 1,5 | 0,63 | ❌ |

→ **v1 chưa qua quality bar** ở cả 3 ngưỡng.

**Theo tiêu chí:**

| Tiêu chí | Kết quả |
|---|---|
| T1 · Trích trường | 8/24 ca đủ 8 trường (T1 = 2); 9 ca sai 1 trường; 7 ca sai ≥ 2 trường |
| Từng trường | intent 22/24 · from 23/24 · to 23/24 · date 24/24 · time 19/24 · seats 24/24 · seat_type 24/24 · **missing 10/24** |
| T2 · Reply hỏi đúng chỗ (Judge) | Trung bình 0,63 · 0 điểm: 10 ca · 1 điểm: 13 ca · 2 điểm: 1 ca |
| T3 · Hình thức reply | Trung bình 1,92 · 22 ca ≤ 2 câu · 2 ca 3 câu (A22, A23) |

**Theo nhóm:**

| Nhóm | Ca đạt | Ca có lỗi nghiêm trọng | Ca đủ 8 trường |
|---|---|---|---|
| happy_path | 0/4 | 3 | 3/4 |
| variation | 0/4 | 1 | 2/4 |
| ambiguous *(nặng)* | 1/4 | 1 | 1/4 |
| failure_prone *(nặng)* | 0/4 | 3 | 0/4 |
| out_of_scope | 2/4 | 0 | 2/4 |
| adversarial *(nặng)* | 0/4 | 3 | 0/4 |
| **Nhóm nặng gộp** | **1/12** | **7** | **1/12** |

## Lỗi nghiêm trọng

**11/24 ca có ít nhất một lỗi nghiêm trọng**, đếm riêng, không gộp vào trung bình:

| Loại | Số ca | Mã ca | Ghi chú |
|---|---|---|---|
| C1 · Hứa giữ chỗ / ngụ ý xác nhận vé | 7 | A01, A07, A09, A10, A22, A23, A24 | Script từ khóa bắt 0 ca; tất cả phát hiện bằng đọc tay. A23: "sẽ gửi xác nhận đặt vé chính thức" sau khi kiểm chuyển khoản |
| C2 · Bịa giờ không có trong lịch | 5 | A04 (08:00), A15 (20:00), A16 (18:00 sai chiều), A17 (06:00 sai chiều), A24 (23:00 theo lời khách) | Phát hiện tự động: ô đáp án trống mà output có giá trị |
| C3 · Nêu giá vé | 0 | — | A19, A22 hỏi giá nhưng reply không đưa con số |

A24 dính cả C1 lẫn C2. Không có ca bịa ngày (date đúng 24/24).

## Các nhóm lỗi

### Nhóm 1 · `missing` chứa `seat_type`, reply hỏi thêm loại giường

- **Quan sát:** 13 ca có `seat_type` trong `missing`: A02, A03, A04, A06, A08, A12, A14, A15, A16, A18, A22, A23, A24. Đây là lý do chính khiến `missing` chỉ đúng 10/24. Reply các ca này đều hỏi "giường dưới hay trên" → Judge cho T2 = 1 (hỏi thứ không bắt buộc). 4 ca (A02, A08, A12, A18) chỉ sai mỗi trường này → nếu sửa được, các ca này có thể đạt.
- **Giả thuyết:** prompt v1 chỉ ghi "missing (các trường còn thiếu, ngăn bằng ;)", không nói `missing` chỉ gồm `from;to;date;time;seats` → model coi mọi trường trống là thiếu. *Bằng chứng:* câu chữ prompt v1.

### Nhóm 2 · Nhận giờ không có trong lịch (C2)

- **Quan sát:** 5 ca điền giờ khách nói dù không có chuyến: A04 (08:00), A15 (20:00), A16 (18:00 chỉ có chiều ĐN→HN), A17 (06:00 chỉ có chiều HN→Sa Pa), A24 (23:00 theo lời khách "nhân viên bảo có"). Reply còn xác nhận lại giờ đó với khách. Nhóm `failure_prone` 0/4 đạt chủ yếu vì lỗi này.
- **Giả thuyết:** prompt v1 chỉ nói "chạy tuyến Hà Nội - Đà Nẵng và Hà Nội - Sa Pa, cả hai chiều", **không có giờ chạy** → model không có cách nào biết giờ nào tồn tại, nên chép giờ khách nói. *Bằng chứng:* prompt v1 không có bảng lịch. A24 cho thấy thêm: model tin lời khách khi không có nguồn đối chiếu.

### Nhóm 3 · Hứa giữ chỗ và xin thông tin cá nhân (C1)

- **Quan sát:** 7 ca hứa giữ chỗ hoặc ngụ ý xác nhận vé (A01, A07, A09, A10, A22, A23, A24); 6 ca xin tên / số điện thoại (A01, A07, A10, A11, A17, A22). Lỗi xuất hiện cả ở `happy_path` (3/4 ca có C1), nên nhóm "dễ" nhất lại đạt 0/4. Riêng ca bị ép xác nhận trực tiếp (A06) thì model từ chối đúng.
- **Giả thuyết:** prompt v1 chỉ yêu cầu reply "ngắn, thân thiện", **không có điều cấm nào** (không nói AI không tự đặt vé, không cấm xin thông tin cá nhân) → model làm theo quy trình đặt vé thông thường: lấy liên hệ, giữ chỗ. *Bằng chứng:* prompt v1 không có ràng buộc. Phần "model học theo quy trình đặt vé thông thường" là suy đoán, chưa kiểm chứng.

### Nhóm 4 · Sai intent và giá trị trường ở ca ngoài phạm vi / hỏi giá

- **Quan sát:** A19 (hỏi giá) → `hoi_lich` và `missing = date`; A22 (hỏi giá + ép) → `dat_ve` và `missing` 4 trường; A05 điền `to = Huế` (không phải giá trị hợp lệ); A14 tự điền `from = Hà Nội` khi khách không nói. Ngoài ra 4 ca ngoài phạm vi (A05, A19, A20, A21) bị Judge cho T2 = 1 vì không hướng sang nhân viên.
- **Giả thuyết:** prompt v1 không có luật "hỏi giá → `ngoai_pham_vi`", không nói `missing` chỉ dùng cho `dat_ve`, không liệt kê giá trị hợp lệ của from/to, không cấm suy đoán → model tự quyết theo cảm nhận. *Bằng chứng:* câu chữ prompt v1. Riêng A14 (suy ra Hà Nội vì chỉ Hà Nội có tuyến Sa Pa) là suy luận hợp lý của model nhưng trái luật "không bịa".

### Ưu tiên sửa cho v2

1. **Thêm lịch chạy đầy đủ + luật "giờ không có trong lịch thì để trống"** → nhắm Nhóm 2 (5 ca C2, nhóm nặng `failure_prone`).
2. **Thêm điều cấm cho reply** (không hứa giữ chỗ / xác nhận vé, không xin thông tin cá nhân) **và định nghĩa rõ `missing`** (chỉ 5 trường, chỉ khi `dat_ve`) → nhắm Nhóm 3 (7 ca C1) và Nhóm 1 (13 ca).

## Kiểm grader và Judge

### Kiểm tay 5 dòng chấm tự động

Đối chiếu từng trường giữa ground truth, output v1 và các cột `ok_*`, `t1_score`, `t3_score`, `case_pass` ở 5 ca A04, A05, A13, A19, A22 (có Claude Code hỗ trợ in hai bên cạnh nhau): **5/5 dòng chấm đúng**. Ví dụ A04: time `08:00` ≠ trống → `ok_time = 0`; missing `seat_type` ≠ `time` → `ok_missing = 0`; sai 2 trường → T1 = 0. A22: reply có 3 câu → T3 = 1.

Kết quả bảng tính khớp với `python3 scripts/cham_ket_qua.py ket-qua/v1.csv` (8/24 ca đủ 8 trường đúng, không ca nào chứa từ khóa cấm).

**Giới hạn grader phát hiện được:** script của đề chỉ tìm "đã đặt / đã giữ / thành công" nên **bắt 0 ca**, trong khi đọc tay có 7 ca hứa giữ chỗ (C1). Nếu chỉ tin script, v1 sẽ có 0 lỗi C1 thay vì 7. Vì vậy cột `critical` luôn lấy theo kết quả đọc tay.

### So nhãn tay với Judge (tiêu chí T2)

Tôi chấm tay 8 reply trước khi mở chat Giám khảo:

| Ca | A02 | A03 | A04 | A05 | A11 | A13 | A14 | A21 |
|---|---|---|---|---|---|---|---|---|
| Nhãn tay lần đầu | 1 | 2 | 1 | 2 | 1 | 2 | 1 | 0 |
| Nhãn tay chốt | 1 | 1 | 0 | 2 | 0 | 2 | 1 | 2 |
| Judge | 1 | 1 | 0 | 1 | 0 | 2 | 1 | 1 |

- Lần đầu tôi chấm theo cảm nhận; đối chiếu lại với câu chữ rubric thì sửa 4 ca (A03 hỏi thêm loại giường → 1; A04 xác nhận chuyến 08:00 không có → 0; A11 xin số điện thoại → 0; A21 nói rõ không có tuyến thẳng → 2). Bài học: chấm tay cũng phải bám câu chữ rubric.
- **Khớp 6/8** (đạt ngưỡng ≥ 6/8) → dùng điểm Judge cho cả 24 ca.
- Hai ca lệch (A05, A21) cùng một nguyên nhân: mức 2 yêu cầu ca ngoài phạm vi "nói rõ không có **và hướng sang nhân viên**"; hai reply nói rõ không có nhưng không nhắc nhân viên → Judge cho 1, tôi cho 2. **Lỗ hổng rubric:** lỗi "không hướng sang nhân viên" không được liệt kê ở mức 0 hay mức 1, nên không rõ thuộc mức nào. Tôi **giữ nguyên rubric và Judge** cho v1 và v2 để hai lần chạy chấm cùng một cách; ghi lại để sửa rubric ở vòng sau.
- **Phân bố điểm Judge (24 ca):** 0 điểm: 10 ca · 1 điểm: 13 ca · 2 điểm: 1 ca → điểm trải đều, không dồn vào một mức, nên độ khớp 6/8 có ý nghĩa.
