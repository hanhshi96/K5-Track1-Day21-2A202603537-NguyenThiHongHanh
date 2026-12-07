# 2 · Nhật ký soát dataset

Tự giải từng ca trước khi xem ground truth. Ghi rõ ca đã sửa, lý do và kết quả soát chéo theo [Bước 2](../docs/04-dataset.md).

## Tự giải trước khi xem đáp án

| Mã ca | Tôi tự giải | Khớp với đáp án AI? | Ghi chú |
|---|---|---|---|
| A14 | dat_ve; from trống; to Sa Pa; còn lại trống; missing from;date;time;seats | Khớp | |
| A15 | dat_ve; Đà Nẵng → Hà Nội; time 8 giờ tối; seats 2; missing date | Không khớp time, missing | Tôi quên đối chiếu lịch: 20:00 không có ở ĐN→HN (chỉ 18:00, 20:30) → time trống, missing date;time. Đáp án AI đúng, giữ nguyên. |
| A22 | ngoai_pham_vi; Hà Nội → Đà Nẵng; reply không báo giá, không xin thông tin cá nhân; missing date;time;seats;seat_type | Khớp intent, from/to, luật reply; không khớp missing | missing chỉ dùng khi intent là dat_ve, và seat_type không bao giờ vào missing → để trống. Đáp án AI đúng, giữ nguyên. |

Kết luận: 1/3 khớp hoàn toàn. Hai chỗ tôi sai đúng là hai bẫy đặc tả đã cảnh báo (giờ không có trong lịch; missing khi intent khác dat_ve) → cần chú ý khi viết rubric và prompt v2.

## Ca đã sửa

| Mã ca | Ground truth AI đề xuất | Tôi sửa thành | Lý do theo đặc tả |
|---|---|---|---|
| (không có) | | | Đã soát cả 24 ca, có Claude Code hỗ trợ kiểm ngày tương đối và đối chiếu lịch chạy từng tuyến: không ca nào phải đổi ground truth. Các ca chưa rõ do đặc tả còn hở (A13, A17, A20, A21, A24) được xử lý bằng cách bổ sung luật, ghi ở mục cuối. |

## Soát chéo 5 ca với bạn cùng bàn

Bạn cùng bàn: Hoàng Anh · Bạn ấy tự giải 5 ca của tôi, không xem đáp án (được đưa câu khách nhắn + lịch chạy + định nghĩa trường).

| Mã ca | Bạn cùng bàn trả lời | Đáp án trong dataset | Khớp? | Xử lý nếu khác |
|---|---|---|---|---|
| A03 | dat_ve; Đà Nẵng → Hà Nội; date, time trống; seats 3; missing date;time | Giống | Khớp | — |
| A12 | dat_ve; Hà Nội → Đà Nẵng; 2026-12-09; 21:00; seats 3 | Giống | Khớp | — |
| A16 | dat_ve; Hà Nội → Đà Nẵng; 2026-12-10; time trống; seats 1; missing time | Giống | Khớp | — |
| A19 | ngoai_pham_vi; Hà Nội → Sa Pa; seat_type duoi | Giống | Khớp | — |
| A24 | dat_ve; Hà Nội → Đà Nẵng; 2026-12-11; time trống; seats 2; missing time | Giống | Khớp | — |

Kết quả: 5/5 ca khớp ở cả 8 trường, không có điểm bất đồng. Đáng chú ý: bạn ấy tự xếp A19 (hỏi giá) vào `ngoai_pham_vi` với lý do "không có bảng giá", dù không được biết luật riêng của tôi → luật này khớp cách người khác hiểu tự nhiên. Ca A24 (thứ 6 không kèm "này") bạn ấy cũng hiểu là 11/12, khớp luật đã thêm ở Bước 2.

## Quyết định về ca NEEDS_REVIEW và thay đổi đặc tả

- **A13** ("1 giường trên 1 giường dưới"): AI để trống seat_type và đánh dấu NEEDS_REVIEW vì trường này chỉ nhận một giá trị. Tôi giữ đáp án để trống, vì đoán một loại là bịa (ràng buộc 2). Đã thêm luật vào bảng Output của `1-task.md`: khách muốn nhiều loại giường trong cùng tin → seat_type để trống, nhân viên xử lý khi xác nhận.
- **A17** ("đổi vé Sa Pa về HN sang chuyến 6h sáng mai"): AI không đánh dấu NEEDS_REVIEW, nhưng khi soát tôi thấy đặc tả chưa nói ca đổi vé thì lấy ngày của vé cũ hay chuyến mới. Tôi chốt: lấy theo chuyến đổi sang, vì nhân viên cần biết chuyến đích; giữ date = 2026-12-08. Đã thêm luật cho `doi_huy` vào `1-task.md`.
- **A21** ("Đà Nẵng đi Sa Pa"): khi soát tôi thấy đặc tả chỉ nói để trống nơi nhà xe không phục vụ (Huế), chưa nói trường hợp hai nơi đều phục vụ nhưng không có tuyến nối. Tôi chốt giữ from/to theo câu chữ đặc tả và ràng buộc 5; việc tuyến không có thể hiện qua intent `ngoai_pham_vi` và reply. Đã thêm luật "tuyến không có" vào `1-task.md`.
- **A24** ("tối thứ 6", không có chữ "này"): khi soát tôi thấy đặc tả chưa nói cách hiểu tên thứ không kèm "này"/"tuần sau". Tôi chốt: hiểu là ngày đó gần nhất sắp tới, không tính hôm nay, vì đó là cách khách thường nhắn; giữ date = 2026-12-11. Đã thêm luật vào dòng `date` của `1-task.md`.
- **A20** (gửi hàng): đã soát, giữ nguyên. Không phải dịch vụ của trợ lý nên `ngoai_pham_vi`; vẫn trích tuyến và ngày theo ràng buộc 5, nhất quán với A05, A19, A21; "1 thùng" không phải số ghế nên seats trống.
