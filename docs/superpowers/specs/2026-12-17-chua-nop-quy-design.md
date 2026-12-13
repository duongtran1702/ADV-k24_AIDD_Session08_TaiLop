# Spec: lệnh in người chưa nộp quỹ tháng

Ngày: 17/12/2026 · Người viết: agent (đã duyệt và sửa) · Người duyệt: Nam · Trạng thái: đã duyệt
Yêu cầu gốc của chị Linh: "Cuối tháng chị phải dò sổ xem ai chưa nộp quỹ. Thêm lệnh in ra ai chưa nộp quỹ tháng."

## User story
Là người giữ quỹ của nhóm, mình muốn in danh sách thành viên đang hoạt động chưa nộp đủ quỹ của một tháng, kèm số tiền còn thiếu, để nhắn nhắc riêng từng người trước ngày 05 tháng sau.

## Tiêu chí chấp nhận
Chạy ở thư mục `quy-nhom`, dữ liệu là `data/so_quy.json` và `data/members.json` hiện có. Mỗi tiêu chí: lệnh → kết quả in ra đúng từng chữ → mã thoát.
1. Tháng có người nộp thiếu (`Linh` dư, `Bình` gộp 2 khoản đủ 100.000 đ, `An` đã rời nhóm không tính): `node src/app.js chua-nop 2026-11` → in `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
2. Tháng mọi người đã nộp đủ: `node src/app.js chua-nop 2026-10` → in `Tháng 10/2026: mọi người đã nộp đủ.` → mã thoát 0.
3. Tháng chưa có khoản nộp nào trong sổ: `node src/app.js chua-nop 2026-12` → in `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.` → mã thoát 0.
4. Tháng sai dạng: `node src/app.js chua-nop 2026-13` → in `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.
5. Thiếu tháng: `node src/app.js chua-nop` → in `Cách dùng: node src/app.js chua-nop <YYYY-MM>` → mã thoát 1.
6. Không ảnh hưởng phần cũ và dữ liệu: `npm test` → in `pass 6` và `fail 0` → mã thoát 0; `node src/app.js tong 2026-11` → in `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)` → mã thoát 0; `git status --short data/` không in gì.

## Ngoài phạm vi
- Gửi tin nhắn nhắc trực tiếp cho thành viên.
- Ghi hoặc sửa sổ quỹ trong `data/so_quy.json` hay `data/members.json`.
- Chuyển tiền nộp dư của tháng này sang bù cho tháng sau.
- Tính theo ngày vào hoặc ngày rời nhóm (chỉ xét `active` lúc chạy lệnh).
- Giao diện web.
