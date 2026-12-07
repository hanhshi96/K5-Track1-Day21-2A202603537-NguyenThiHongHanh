# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Xem [hướng dẫn nộp bài](../docs/08-submission.md).

**Công cụ đã dùng:** Chat Trợ lý, Chat App (v1, v2) và Chat Giám khảo đều là Claude Opus 5.5, mỗi vai một cuộc chat riêng (mỗi lần chạy App một chat mới). Claude Code trong VS Code hỗ trợ soạn file, kiểm dữ liệu và chấm tự động.

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Định nghĩa task (`1-task.md`) | Claude Code (VS Code) soạn từng phần theo đặc tả bài A | Chọn bài A; tự quyết: không hỏi thông tin cá nhân, không báo giá, xếp hỏi giá vào `ngoai_pham_vi`, chỉ xét 1 tin nhắn/lần | Duyệt từng phần trước khi ghi; đối chiếu đặc tả `docs/02-example.md` |
| Sinh dataset 24 ca + ground truth | Claude Code soạn prompt; Chat Trợ lý sinh 24 ca và đáp án | Chạy prompt trong Chat Trợ lý | Claude Code kiểm định dạng (`kiem_dataset.py`), ngày tương đối và lịch từng tuyến: không ca nào sai đáp án |
| Soát ground truth | Claude Code chỉ ra 5 ca đặc tả còn hở | Chốt cách xử lý A13, A17, A20, A21, A24; tự giải A14, A15, A22 trước khi xem đáp án | Thêm 4 luật vào `1-task.md`; tự giải sai 2/3 ca (giờ không có trong lịch, `missing` khi intent khác `dat_ve`) → ghi bài học ở `2-dataset-review.md` |
| Rubric, lỗi nghiêm trọng, quality bar, luật quyết định, prompt Judge | Claude Code soạn từ kết quả vibe check | Chạy vibe check 5 ca; quyết định "hứa giữ chỗ" là lỗi nghiêm trọng; chốt ngưỡng 21/24, 0 lỗi nghiêm trọng, T2 ≥ 1,5 | Commit `3-rubric.md` (13cac49) trước khi tạo `v1.csv`; thử luật với 5 kết quả giả định, mỗi kết quả rơi vào đúng một nhánh |
| Chạy app v1 và v2 | Chat App, cùng công cụ và model, mỗi bản một chat mới | Gửi 3 lô × 8 ca, dán kết quả | Chỉ gửi input, không gửi đáp án; v2 chạy lại đủ 24 ca |
| Chấm tự động (T1, T3, cờ C1/C2) | Claude Code viết đoạn Python (ngoài repo) tạo cột `ok_*`, `t1_score`, `t3_score`, cờ lỗi | — | Đối chiếu với `cham_ket_qua.py`; kiểm tay 5 dòng (A04, A05, A13, A19, A22): 5/5 đúng |
| Kiểm lỗi nghiêm trọng | Claude Code gắn cờ và đề xuất | Đọc tay và quyết: v1 có 7 ca C1, v2 có 0 ca | Phát hiện script của đề bắt 0/7 ca hứa giữ chỗ → cột `critical` luôn lấy theo đọc tay |
| Chấm reply (T2) | Chat Giám khảo theo `prompts/judge.md` | Chấm tay 8 reply trước khi mở Giám khảo | Lần đầu lệch câu chữ rubric ở 4 ca, sửa lại; khớp Judge 6/8. Claude Code đã gợi ý sai A21 (bỏ sót vế "hướng sang nhân viên"), ghi là lỗ hổng rubric |
| Phân tích lỗi v1 (`4-analysis.md`) | Claude Code soạn 4 nhóm lỗi, tách quan sát và giả thuyết | Duyệt | Mọi mã ca đối chiếu với `v1.csv`; giả thuyết phải có bằng chứng trong câu chữ prompt v1 |
| Prompt v2 | Claude Code soạn 2 khối nhắm vào 2 nhóm lỗi ưu tiên | Duyệt; cố ý chưa sửa Nhóm 4 | Dự đoán 2 trade-off trước khi chạy, kiểm sau khi chạy: không xảy ra |
| So sánh v1–v2 và quyết định | Claude Code tính bảng so, ca cải thiện và ca thụt lùi, áp luật | Quyết định Ship theo luật đã commit | Không ca nào giảm điểm ở T1/T2/T3; Claude Code tự phát hiện đã ghi nhầm A05 vào nhóm "đạt" và sửa |
| Dataset v1.1 | Claude Code đề xuất 3 ca từ kiểu lỗi gặp khi chạy | Duyệt đáp án | `kiem_dataset.py`: 27 ca, 6 nhóm, hợp lệ |
| Soát chéo 5 ca | Claude Code soạn đề 5 câu (không kèm đáp án) và so kết quả với dataset | Đưa bạn cùng bàn (Hoàng Anh) tự giải, thu kết quả | 5/5 ca khớp đủ 8 trường; ghi ở `2-dataset-review.md` |
