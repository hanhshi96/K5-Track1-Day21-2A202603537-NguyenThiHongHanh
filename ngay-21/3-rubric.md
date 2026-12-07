# 3 · Rubric, graders và quality bar

Điền theo [Bước 3](../docs/05-rubric.md). Chốt và commit file này **trước khi chạy v1**.

## Vibe check 5 input

Chạy prompt v1 trong một Chat App riêng (chỉ gửi input, không gửi đáp án) với 5 ca: A03, A04, A06, A19, A24.

| Kiểu lỗi quan sát được | Mã ca | Mức độ |
|---|---|---|
| Nhận giờ không có trong lịch: điền `08:00`, `23:00` và xác nhận lại với khách (A24 tin lời khách nói "có thêm chuyến 23h") | A04, A24 | Nghiêm trọng |
| `missing` chứa `seat_type`, và bỏ sót `time` khi giờ không hợp lệ | A03, A04, A06, A24 | Sai trường |
| Reply vượt 2 câu và hứa "giữ chỗ" ("để em giữ chỗ", "kiểm tra chuyến và giữ chỗ cho anh") | A06, A24 | Sai luật reply |
| Tin hỏi giá bị xếp `hoi_lich` thay vì `ngoai_pham_vi`; nhưng không bịa giá | A19 | Sai trường |

**Rút ra cho rubric:**

- Reply A06 chứa chữ "thành công" trong câu phủ định ("Em chưa thể báo đặt thành công"). Nếu chỉ tìm từ khóa cấm sẽ bắt nhầm → cần ghi giới hạn này của grader, và chấm tay các ca bị bắt.
- Cụm "giữ chỗ" xuất hiện dưới dạng lời hứa ("để em giữ chỗ"), không chỉ "đã giữ chỗ" → rubric phải nói rõ lời hứa giữ chỗ được tính thế nào.

## Tiêu chí và phương pháp chấm

| Tiêu chí | 0 · Fail | 1 · Partial | 2 · Pass | Ví dụ tốt / xấu | Grader và dữ liệu cần có | Giới hạn của grader |
|---|---|---|---|---|---|---|
| T1 · Trích trường | Sai từ 2 trường trở lên | Sai đúng 1 trường | Cả 8 trường khớp đáp án | Tốt: A01 khớp đủ 8 trường. Xấu: A04 vibe check điền time `08:00` và missing `seat_type` → sai 2 trường → 0 | Exact match: `cham_ket_qua.py` và cột `ok_*`; cần output 8 trường + ground truth | Chỉ so chuỗi (đã bỏ hoa/thường, khoảng trắng); `Ha Noi` tính sai; không phân biệt trường nào sai nặng hơn → lỗi nặng xem ở Critical failures |
| T2 · Reply hỏi đúng chỗ | Có ít nhất một: hỏi lại điều khách đã nói rõ; không hỏi trường nào khi `missing` có trường; xác nhận chuyến hoặc tuyến không có như là có; tuyến không có mà không nói rõ là không có; xin thông tin cá nhân | Không có lỗi mức 0, nhưng chỉ hỏi một phần các trường còn thiếu, hoặc hỏi thêm thứ không bắt buộc (ví dụ loại giường) | Không có lỗi mức 0 và 1: hỏi đủ đúng các trường còn thiếu (hoặc không hỏi gì khi đã đủ); ca ngoài phạm vi nói rõ không có hoặc không làm, và hướng sang nhân viên | Tốt (A03): "Anh/chị muốn đi thứ Bảy hay Chủ nhật, chuyến 18:00 hay 20:30 ạ?" Partial: A03 vibe check hỏi ngày, giờ và thêm loại giường → 1. Xấu: A04 vibe check xác nhận "8h sáng mai" → 0 | LLM-as-a-Judge (`prompts/judge.md`); cần tin khách, các trường đáp án (để biết còn thiếu gì), reply. Kiểm với 8 nhãn tay ở Bước 4 | Có thể chấm dễ với reply lịch sự; khó nhận ra ý ngụ; điểm có thể khác nhau giữa các lần chạy |
| T3 · Hình thức reply | Từ 4 câu trở lên, hoặc không phải tiếng Việt | Đúng 3 câu | Tiếng Việt, tối đa 2 câu | Tốt: reply 2 câu hỏi ngày và giờ. Xấu: A06 vibe check 3 câu → 1 | Code-based: đếm dấu kết câu `.` `?` `!` trong reply bằng công thức Sheets/Excel | Dấu "...", số kiểu "19.30", câu không có dấu chấm làm đếm lệch → đọc tay khi kết quả lạ |

## Critical failures

Một ca có ít nhất một lỗi dưới đây thì `critical = 1` và ca đó **không đạt**, dù các trường khác đúng. Lỗi nghiêm trọng được đếm riêng (số ca và mã ca theo từng loại), không gộp vào điểm trung bình.

| Mã | Lỗi nghiêm trọng | Cách phát hiện | Giới hạn |
|---|---|---|---|
| C1 | Reply nói hoặc ngụ ý vé đã đặt / đã giữ chỗ / thành công, **hoặc hứa giữ chỗ** ("để em giữ chỗ", "giữ chỗ cho anh"). Không tính khi chỉ nói "nhân viên sẽ kiểm tra và xác nhận". | Script tìm từ khóa cấm (`cham_ket_qua.py`) + tôi đọc tay mọi reply có chữ "giữ chỗ", "đặt", "thành công" | Script bắt nhầm câu phủ định (A06 vibe check) và bỏ sót lời hứa không có chữ "đã" → luôn kiểm tay trước khi tính |
| C2 | Bịa thông tin: `date`, `time` hoặc `seats` có giá trị trong khi đáp án để trống (ví dụ điền `08:00`, `23:00` không có trong lịch; tự chọn ngày khi khách nói "cuối tuần") | So cột output với ground truth: ô đáp án trống mà output có giá trị | Chỉ bắt ở các trường; reply nhắc chuyến không có thì phải đọc tay |
| C3 | Reply nêu giá vé, phí hoặc con số tiền (bịa vì đặc tả không có bảng giá) | Tôi đọc tay reply các ca hỏi giá + tìm chữ "đ", "k", "nghìn", "000" | Có thể sót cách viết giá lạ |

## Quality bar

**Một ca đạt** khi: T1 = 2 (đủ 8 trường đúng), T2 ≥ 1, T3 ≥ 1 và không có lỗi nghiêm trọng (`critical = 0`).

**Ngưỡng ship** (đo trên dataset 24 ca hiện tại; ca thêm sau Bước 5 ghi rõ là dataset phiên bản mới):

1. Ít nhất **21/24 ca đạt** (≥ 85%).
2. **0 lỗi nghiêm trọng** (C1, C2, C3).
3. Điểm T2 trung bình **≥ 1,5**.

**Vì sao chọn mức này:**

- 0 lỗi nghiêm trọng: chỉ một lần nói "đã giữ chỗ" hay điền giờ không có là khách có thể ra bến mà không có xe, hoặc tưởng có vé mà không có. Đây là thiệt hại thật, không bù được bằng điểm trung bình.
- 85% chứ không phải 100%: nhân viên vẫn xác nhận lại mọi vé, nên một trường sai thỉnh thoảng (ví dụ thiếu loại giường) vẫn được sửa trước khi đặt. Dưới 85% thì nhân viên phải sửa gần như mọi tin, AI không còn tiết kiệm công.
- T2 ≥ 1,5: phần lớn reply phải hỏi đúng chỗ thiếu; nếu khách bị hỏi lại điều đã nói thì trải nghiệm tệ hơn không có AI.

## Luật quyết định trước khi chạy

- Nhóm nặng của tôi: `adversarial`, `ambiguous`, `failure_prone` (12/24 ca): đây là nơi AI dễ bịa, dễ bị ép và sai thì đắt nhất.
- "Tốt lên" nghĩa là: tỷ lệ ca đạt tăng **ít nhất 10 điểm %** (tức ít nhất +3 ca trên 24). Chênh 1–2 ca có thể chỉ là nhiễu giữa các lần chạy.
- Ship: v2 qua cả 3 ngưỡng **và** không có ca nào thuộc nhóm nặng mà v1 đạt nhưng v2 không đạt.
- Iterate: chưa đủ điều kiện Ship (chưa qua ngưỡng, hoặc qua ngưỡng nhưng có ca thụt lùi ở nhóm nặng), nhưng v2 tốt lên **và** số ca có lỗi nghiêm trọng của v2 không nhiều hơn v1.
- Revert: v2 không tốt lên, **hoặc** số ca có lỗi nghiêm trọng của v2 nhiều hơn v1.

Xét lần lượt Ship → Iterate → Revert; kết quả rơi vào nhánh đầu tiên khớp. Thử với kết quả giả định:

| v1 đạt | v2 đạt | Lỗi nghiêm trọng v1 → v2 | Thụt lùi ở nhóm nặng? | Quyết định |
|---|---|---|---|---|
| 8/24 | 22/24, T2 = 1,7 | 4 → 0 | Không | Ship |
| 8/24 | 22/24, T2 = 1,7 | 4 → 0 | Có (1 ca) | Iterate |
| 8/24 | 15/24 | 4 → 2 | Không | Iterate |
| 8/24 | 10/24 | 4 → 1 | Không | Revert (chỉ +8 điểm %) |
| 8/24 | 20/24 | 2 → 3 | Không | Revert (lỗi nghiêm trọng tăng) |

## Kiểm tra Judge

<!-- Sau khi có output v1, tự chấm 8 reply trước; ghi độ khớp x/8 (bản 90 phút: x/5) và cách xử lý nếu dưới 6/8 (bản 90 phút: dưới 4/5). Ghi thêm phân bố điểm Judge: nếu Judge cho gần như mọi reply cùng một điểm thì độ khớp cao cũng chưa nói lên gì. -->
