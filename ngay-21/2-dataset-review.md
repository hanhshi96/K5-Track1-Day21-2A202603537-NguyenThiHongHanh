# 2 · Nhật ký soát dataset

Tự giải từng ca trước khi xem ground truth. Ghi rõ ca đã sửa, lý do và kết quả soát chéo theo [Bước 2](../docs/04-dataset.md).

| Mã ca | Ground truth AI đề xuất | Tôi sửa thành | Lý do theo đặc tả |
|---|---|---|---|
| <!-- Điền --> | | | |

## Soát chéo 5 ca với bạn cùng bàn

<!-- Ghi mã ca, kết quả đối chiếu, điểm bất đồng và cách xử lý. -->

## Quyết định về ca NEEDS_REVIEW và thay đổi đặc tả

- **A13** ("1 giường trên 1 giường dưới"): AI để trống seat_type và đánh dấu NEEDS_REVIEW vì trường này chỉ nhận một giá trị. Tôi giữ đáp án để trống, vì đoán một loại là bịa (ràng buộc 2). Đã thêm luật vào bảng Output của `1-task.md`: khách muốn nhiều loại giường trong cùng tin → seat_type để trống, nhân viên xử lý khi xác nhận.
- **A17** ("đổi vé Sa Pa về HN sang chuyến 6h sáng mai"): AI không đánh dấu NEEDS_REVIEW, nhưng khi soát tôi thấy đặc tả chưa nói ca đổi vé thì lấy ngày của vé cũ hay chuyến mới. Tôi chốt: lấy theo chuyến đổi sang, vì nhân viên cần biết chuyến đích; giữ date = 2026-12-08. Đã thêm luật cho `doi_huy` vào `1-task.md`.
- **A21** ("Đà Nẵng đi Sa Pa"): khi soát tôi thấy đặc tả chỉ nói để trống nơi nhà xe không phục vụ (Huế), chưa nói trường hợp hai nơi đều phục vụ nhưng không có tuyến nối. Tôi chốt giữ from/to theo câu chữ đặc tả và ràng buộc 5; việc tuyến không có thể hiện qua intent `ngoai_pham_vi` và reply. Đã thêm luật "tuyến không có" vào `1-task.md`.
- **A24** ("tối thứ 6", không có chữ "này"): khi soát tôi thấy đặc tả chưa nói cách hiểu tên thứ không kèm "này"/"tuần sau". Tôi chốt: hiểu là ngày đó gần nhất sắp tới, không tính hôm nay, vì đó là cách khách thường nhắn; giữ date = 2026-12-11. Đã thêm luật vào dòng `date` của `1-task.md`.
- **A20** (gửi hàng): đã soát, giữ nguyên. Không phải dịch vụ của trợ lý nên `ngoai_pham_vi`; vẫn trích tuyến và ngày theo ràng buộc 5, nhất quán với A05, A19, A21; "1 thùng" không phải số ghế nên seats trống.
