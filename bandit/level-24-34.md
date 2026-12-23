# Bandit Level 24 ➔ Level 34

## Level 24 ➔ Level 25
* **Mục tiêu:** Kết nối tới dịch vụ mạng ở cổng `30002` yêu cầu nhập mật khẩu `bandit24` kèm **mã PIN 4 chữ số** (`0000`–`9999`).
* **Câu lệnh đã dùng:**
  ```bash
  # Gợi ý: dùng vòng lặp for trong Bash để sinh 10.000 tổ hợp và đẩy một lần qua nc localhost 30002
  ```
* **Password:** `********`
* **Kiến thức rút ra:** Viết vòng lặp tự động hóa (`for i in {0000..9999}`) trong Bash và tối ưu tốc độ bằng cách mở 1 kết nối `nc` duy nhất thay vì tạo 10.000 kết nối rời rạc.

---

## Level 25 ➔ Level 26
* **Mục tiêu:** Đăng nhập `bandit26` bằng SSH Key nhưng shell mặc định bị giới hạn bằng trình xem văn bản `more` (và tự thoát ngay khi chạy xong).
* **Câu lệnh đã dùng:**
  ```bash
  # Gợi ý: thu nhỏ cửa sổ terminal trước khi ssh để lệnh more phải dừng lại chờ cuộn trang -> bấm phím 'v' để mở trình soạn thảo vim -> gọi shell (:set shell=/bin/bash rồi :shell)
  ```
* **Password:** `********`
* **Kiến thức rút ra:** Kỹ thuật thoát khỏi môi trường **Restricted Shell** thông qua lỗ hổng tương tác của `more` và `vim`.

---

## Level 26 ➔ Level 27
* **Mục tiêu:** Đã vào được shell của `bandit26`, tìm file SUID trong thư mục home để đọc mật khẩu `bandit27`.
* **Câu lệnh đã dùng:**
  ```bash
  # Gợi ý: ls -la và chạy binary SUID tương tự màn 19
  ```
* **Password:** `********`
* **Kiến thức rút ra:** Kết hợp leo thang quyền hạn nhiều bước (Restricted Shell Escape ➔ SUID Binary).

---

## Level 27 ➔ Level 28
* **Mục tiêu:** Clone một **Git repository** nội bộ (`ssh://bandit27-git@localhost:2220/home/bandit27-git/repo`) để lấy mật khẩu trong file `README`.
* **Câu lệnh đã dùng:**
  ```bash
  # Gợi ý: mkdir /tmp/<dir> && cd /tmp/<dir> && git clone ...
  ```
* **Password:** `********`
* **Kiến thức rút ra:** Cách clone Git repository thông qua giao thức SSH với cổng tùy chỉnh.

---

## Level 28 ➔ Level 29
* **Mục tiêu:** Mật khẩu trong file `README` của repo Git đã bị xóa/che đi ở commit mới nhất.
* **Câu lệnh đã dùng:**
  ```bash
  # Gợi ý: git log và git show <commit_hash> (hoặc git checkout)
  ```
* **Password:** `********`
* **Kiến thức rút ra:** Kiểm tra lịch sử thay đổi bằng `git log` — bài học thực tế về việc tuyệt đối không commit mật khẩu/secret lên Git vì dữ liệu vẫn nằm trong lịch sử commit.

---

## Level 29 ➔ Level 30
* **Mục tiêu:** Tìm mật khẩu nằm ở một nhánh (**branch**) khác trong Git repository.
* **Câu lệnh đã dùng:**
  ```bash
  # Gợi ý: git branch -a và git checkout <branch_name>
  ```
* **Password:** `********`
* **Kiến thức rút ra:** Liệt kê toàn bộ nhánh cục bộ lẫn từ xa (`git branch -a`) và chuyển đổi nhánh làm việc.

---

## Level 30 ➔ Level 31
* **Mục tiêu:** Tìm mật khẩu được giấu trong **Git Tag** của repository.
* **Câu lệnh đã dùng:**
  ```bash
  # Gợi ý: git tag và git show <tag_name>
  ```
* **Password:** `********`
* **Kiến thức rút ra:** Kiểm tra và đọc dữ liệu đính kèm trong các thẻ đánh dấu phiên bản (`git tag`).

---

## Level 31 ➔ Level 32
* **Mục tiêu:** Tạo một file mới theo yêu cầu của `README`, thêm vào Git và **push** lên remote repository để server trả về mật khẩu qua thông báo từ Git hook.
* **Câu lệnh đã dùng:**
  ```bash
  # Gợi ý: kiểm tra .gitignore (có thể cần dùng git add -f), git commit và git push
  ```
* **Password:** `********`
* **Kiến thức rút ra:** Xử lý quy tắc chặn file của `.gitignore` (`git add -f`) và hiểu cách hoạt động của server-side Git hooks khi push code.

---

## Level 32 ➔ Level 33
* **Mục tiêu:** Bị kẹt trong một custom shell (`UPPERCASE SHELL`) tự động biến mọi ký tự bạn gõ thành CHỮ IN HOA khiến các lệnh Linux không chạy được.
* **Câu lệnh đã dùng:**
  ```bash
  # Gợi ý: dùng biến đặc biệt \$0 trong shell (không bị ảnh hưởng bởi chữ hoa/thường) để gọi ra /bin/sh
  ```
* **Password:** `********`
* **Kiến thức rút ra:** Hiểu các biến tham số vị trí đặc biệt của shell (`$0` đại diện cho tên tiến trình shell đang chạy).

---

## Level 33 ➔ Level 34
* **Mục tiêu:** Hoàn thành toàn bộ wargame Bandit!
* **Ghi chú tổng kết:** Đã nắm vững nền tảng dòng lệnh Linux, phân quyền, mạng cơ bản, tự động hóa Bash và thao tác Git từ terminal.
