# Chưa nộp quỹ Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Thêm lệnh `node src/app.js chua-nop <YYYY-MM>` in danh sách thành viên đang hoạt động chưa nộp đủ quỹ của một tháng để chị Linh nhắn nhắc.

**Architecture:** Tạo `src/dues.js` chứa hàm `unpaidLines(entries, members, month)` tính và tạo các dòng in theo `CLAUDE.md`; `src/app.js` chỉ đọc đối số, kiểm tra tháng qua `parseMonth`, gọi `unpaidLines`, in kết quả và đặt mã thoát. Không sửa dữ liệu `data/`.

**Tech Stack:** Node 22, CommonJS (không thêm gói npm).

**Spec:** `docs/superpowers/specs/2026-12-17-chua-nop-quy-design.md`

## Global Constraints

- CommonJS; dùng `parseMonth`, `monthLabel`, `vnd`, `samePerson`, `entriesOfMonth`, `MONTHLY_DUES` có sẵn.
- Lệnh mới tính toán trong tệp riêng `src/dues.js`; `src/app.js` chỉ nối lệnh.
- Lỗi in bằng `console.error`, mã thoát 1; không sửa `data/`; không cài thêm gói npm; dừng sau mỗi task để Nam đọc diff (không tự commit).

---

### Task 1: Tạo `src/dues.js` tính danh sách dòng chưa nộp quỹ

**Files:**
- Create: `src/dues.js`
- Create: `test/dues.test.js`

**Interfaces:**
- Consumes: `entriesOfMonth`, `MONTHLY_DUES` (`src/ledger.js`), `monthLabel` (`src/month.js`), `vnd` (`src/format.js`), `samePerson` (`src/people.js`).
- Produces: `unpaidLines(entries, members, month) -> string[]`.

- [ ] **Step 1: Viết `unpaidLines(entries, members, month)` trong `src/dues.js`**

Lọc các khoản nộp dương (`amount > 0`) trong tháng qua `entriesOfMonth`; nếu chưa có khoản nộp nào thì trả `['Tháng <MM/YYYY> chưa có khoản nộp nào trong sổ quỹ.']`. Chỉ xét thành viên có `active: true`, cộng dồn các khoản nộp khớp tên qua `samePerson`; ai thiếu dưới `MONTHLY_DUES` thì tạo dòng `- <name>: còn thiếu <vnd(MONTHLY_DUES - paid)>`; nếu đủ cả thì trả `['Tháng <MM/YYYY>: mọi người đã nộp đủ.']`.

- [ ] **Step 2: Viết unit test trong `test/dues.test.js` và chạy kiểm tra**

- Run: `npm test`
  Expected: `pass 8` và `fail 0`, mã thoát 0.

---

### Task 2: Nối lệnh `chua-nop` vào `src/app.js` và kiểm tháng có người thiếu, tháng đủ

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `unpaidLines(entries, members, month)` từ `src/dues.js` (Task 1), `parseMonth` (`src/month.js`), `loadEntries`, `loadMembers` (`src/ledger.js`).
- Produces: lệnh CLI `node src/app.js chua-nop <YYYY-MM>`.

- [ ] **Step 1: Thêm nhánh `command === 'chua-nop'` trong `src/app.js`**

Nếu thiếu đối số tháng thì in `Cách dùng: node src/app.js chua-nop <YYYY-MM>` bằng `console.error` và trả mã `1`; nếu `parseMonth` trả `null` thì in `Tháng không hợp lệ: <input> (cần dạng YYYY-MM, ví dụ 2026-11)` và trả mã `1`; hợp lệ thì gọi `unpaidLines(loadEntries(), loadMembers(), month)`, in từng dòng và trả mã `0`.

- [ ] **Step 2: Chạy kiểm thử tháng 2026-11 (còn thiếu) và 2026-10 (nộp đủ)**

- Run: `node src/app.js chua-nop 2026-11`
  Expected:
  ```text
  Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)
  - Nam: còn thiếu 100.000 đ
  - Hà: còn thiếu 50.000 đ
  mã thoát 0
  ```

- Run: `node src/app.js chua-nop 2026-10`
  Expected: `Tháng 10/2026: mọi người đã nộp đủ.`, mã thoát 0.

---

### Task 3: Kiểm tra tháng trống, lỗi đầu vào và giữ nguyên phần cũ

**Files:** không đổi tệp.

**Interfaces:**
- Consumes: lệnh `chua-nop` (Task 2) và `tong` có sẵn.

- [ ] **Step 1: Chạy kiểm tháng chưa có khoản nộp, tháng sai dạng và thiếu tháng**

- Run: `node src/app.js chua-nop 2026-12`
  Expected: `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.`, mã thoát 0.

- Run: `node src/app.js chua-nop 2026-13`
  Expected: `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)`, mã thoát 1.

- Run: `node src/app.js chua-nop`
  Expected: `Cách dùng: node src/app.js chua-nop <YYYY-MM>`, mã thoát 1.

- [ ] **Step 2: Kiểm tra phần cũ và dữ liệu `data/`**

- Run: `npm test`
  Expected: `pass 8` và `fail 0`, mã thoát 0.

- Run: `node src/app.js tong 2026-11`
  Expected: `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)`, mã thoát 0.

- Run: `git status --short data/`
  Expected: không in gì, mã thoát 0.
