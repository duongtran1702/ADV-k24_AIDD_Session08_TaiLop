# Nhật ký brainstorm: lệnh in người chưa nộp quỹ

Phiên Claude Code mới trong `quy-nhom`, sáng thứ Năm 17/12/2026, skill brainstorming của Superpowers. Nam trả lời agent; câu chỉ chị Linh biết thì Nam nhắn hỏi chị. Lời agent đã rút gọn.

Yêu cầu gốc của chị Linh: "Cuối tháng chị phải dò sổ xem ai chưa nộp quỹ. Thêm lệnh in ra ai chưa nộp quỹ tháng."

| Lượt | Ai | Nội dung |
|---|---|---|
| 1 | Agent | Đã đọc `CLAUDE.md`, `src/`, `data/`. Sổ có khoản nộp (số dương) và khoản chi (số âm, ghi tên người chi); có chỗ ghi tên viết thường, thừa khoảng trắng (`"bình "`); An đã rời nhóm (`active: false`). Hỏi: chị Linh cần danh sách này để làm gì? |
| 2 | Nam | (hỏi chị Linh) Để chị nhắn nhắc riêng từng người trước ngày 05 tháng sau. Chỉ cần in ra màn hình, chị tự nhắn. |
| 3 | Agent | Đề xuất: lệnh chỉ đọc, không ghi gì vào sổ. Hỏi: người đã nộp một phần thì sao? (A) chỉ in người chưa nộp đồng nào; (B) in cả người nộp thiếu, kèm số còn thiếu. Đề xuất B. |
| 4 | Nam | (hỏi chị Linh) B. |
| 5 | Agent | Đề xuất: mức quỹ lấy `MONTHLY_DUES` (100.000 đ); nộp nhiều lần trong tháng thì cộng dồn; so tên trong sổ bằng `samePerson`; khoản chi không tính vào phần đã nộp của người chi. Hỏi: tính những ai? (A) mọi người trong `data/members.json`; (B) chỉ người đang trong nhóm. Đề xuất B. |
| 6 | Nam | Đồng ý cả bốn đề xuất và B. Chỉ xét `active` lúc chạy lệnh, không tính theo ngày vào, rời nhóm. |
| 7 | Agent | Ba cách làm. (1) Lệnh riêng `chua-nop <YYYY-MM>` in ra màn hình: nhỏ nhất, đúng việc nhắn nhắc. (2) Thêm vào lệnh `tong`: `tong` là báo cáo thu chi, dài thêm mà vẫn phải chọn tháng. (3) Tự gửi tin nhắn nhắc: cần tài khoản nhắn tin, chị Linh không cần. Đề xuất (1). |
| 8 | Nam | Chọn (1). |
| 9 | Agent | Phần 1, dạng in: dòng đầu `Tháng <MM/YYYY>: <số người> người chưa nộp đủ (mức 100.000 đ)`, rồi mỗi người một dòng `- <tên>: còn thiếu <số tiền>`, theo thứ tự trong `data/members.json`; tên in như trong `data/members.json`, tiền in bằng `vnd`. Ai cũng nộp đủ thì in `Tháng <MM/YYYY>: mọi người đã nộp đủ.` Mã thoát 0. Có gì sai hoặc thiếu không? |
| 10 | Nam | Đúng. |
| 11 | Agent | Phần 2, trường hợp đặc biệt. Thiếu tháng hoặc tháng sai dạng: đọc bằng `parseMonth`, báo lỗi đúng như lệnh `tong` (câu cách dùng đổi `tong` thành `chua-nop`), mã thoát 1. Tháng chưa có khoản nộp nào trong sổ: in cả nhóm, mỗi người còn thiếu 100.000 đ. Có gì sai hoặc thiếu không? |
| 12 | Nam | (hỏi chị Linh) Sửa ý cuối: chị ghi sổ dồn vào cuối tháng, tháng chưa ghi mà in cả nhóm là chị nhắn nhầm cả nhóm. Tháng chưa có khoản nộp nào thì in một dòng `Tháng <MM/YYYY> chưa có khoản nộp nào trong sổ quỹ.`, mã thoát 0. Ý còn lại đúng. |
| 13 | Agent | Phần 3, không làm lần này: gửi tin nhắn; ghi hay sửa sổ quỹ; chuyển tiền nộp dư sang tháng sau; tính theo ngày vào, rời nhóm; giao diện web. Có gì sai hoặc thiếu không? |
| 14 | Nam | Đúng. Viết spec đi. |

## Quyết định đã chốt

1. Mục đích: chị Linh nhắn nhắc riêng từng người trước ngày 05 tháng sau. Lệnh chỉ in ra màn hình, không ghi gì vào `data/`.
2. In cả người nộp thiếu, kèm số còn thiếu so với `MONTHLY_DUES` (100.000 đ).
3. Nộp nhiều lần trong tháng thì cộng dồn; tên trong sổ so bằng `samePerson`; khoản chi (số âm) không tính vào phần đã nộp.
4. Chỉ tính thành viên đang trong nhóm (`active: true` lúc chạy lệnh).
5. Cách làm: lệnh riêng `node src/app.js chua-nop <YYYY-MM>`.
6. Dạng in và trường hợp ai cũng nộp đủ: như lượt 9.
7. Thiếu tháng hoặc tháng sai dạng: báo lỗi như lệnh `tong`, mã thoát 1 (lượt 11).
8. Tháng chưa có khoản nộp nào trong sổ: một dòng báo, mã thoát 0 (lượt 12).
9. Ngoài phạm vi: như lượt 13.

Sau lượt 14, agent viết spec. Nam đang vội nên chưa đọc, bảo agent lập plan luôn (skill writing-plans). Agent báo: "Đã ghi spec và plan, chờ anh duyệt." Hai tệp chưa commit.
