# Bandit Level 16 ➔ Level 24

## Level 16 ➔ Level 17
* **Mục tiêu:** Quét dải cổng `31000`–`32000` trên `localhost`, tìm cổng đang chạy dịch vụ có bọc **SSL/TLS** để gửi mật khẩu và nhận lại SSH Private Key.
* **Câu lệnh đã dùng:**
  ```bash
  # Gợi ý: dùng nmap quét port, sau đó dùng openssl s_client -connect để lấy key
  ```
* **Password / Key:** `********`
* **Kiến thức rút ra:** Kỹ thuật quét cổng và nhận diện dịch vụ (`nmap -sV` hoặc `-p`), xử lý lỗi `RENEGOTIATING` khi dùng `openssl s_client` (tham số `-ign_eof`).

---

## Level 17 ➔ Level 18
* **Mục tiêu:** So sánh sự khác biệt giữa 2 file `passwords.old` và `passwords.new` để tìm mật khẩu mới vừa được thay đổi.
* **Câu lệnh đã dùng:**
  ```bash
  # Gợi ý: diff
  ```
* **Password:** `********`
* **Kiến thức rút ra:** So sánh nhanh nội dung giữa hai file cấu hình hoặc danh sách bằng lệnh `diff`.

---

## Level 18 ➔ Level 19
* **Mục tiêu:** Mật khẩu nằm trong file `readme`, nhưng file `.bashrc` đã bị cấu hình để tự động đăng xuất (`Byebye!`) ngay khi vừa login SSH.
* **Câu lệnh đã dùng:**
  ```bash
  # Gợi ý: truyền trực tiếp lệnh cần chạy ngay trong câu lệnh ssh thay vì mở interactive shell
  ```
* **Password:** `********`
* **Kiến thức rút ra:** Cách thực thi lệnh từ xa qua SSH (`ssh user@host "command"`) mà không kích hoạt shell tương tác (bypass `.bashrc`).

---

## Level 19 ➔ Level 20
* **Mục tiêu:** Sử dụng file thực thi có gắn quyền **SetUID** (`bandit20-do`) để đọc file mật khẩu thuộc sở hữu của user `bandit20`.
* **Câu lệnh đã dùng:**
  ```bash
  # Gợi ý: ./bandit20-do cat /etc/bandit_pass/bandit20
  ```
* **Password:** `********`
* **Kiến thức rút ra:** Hiểu cơ chế quyền **SUID** (`-rwsr-x---`) trong Linux: cho phép người dùng bình thường chạy file với quyền hạn của chủ sở hữu file đó.

---

## Level 20 ➔ Level 21
* **Mục tiêu:** Chạy binary `suconnect` (SUID) để nó kết nối tới một cổng mạng do bạn tự mở bằng `nc`; nếu cổng đó trả về đúng mật khẩu `bandit20`, chương trình sẽ gửi lại mật khẩu `bandit21`.
* **Câu lệnh đã dùng:**
  ```bash
  # Gợi ý: mở listener bằng nc -lvp <port> ở chế độ chạy nền (&) hoặc dùng tmux/screen
  ```
* **Password:** `********`
* **Kiến thức rút ra:** Quản lý tiến trình chạy nền (`&`, `jobs`, `fg`) hoặc dùng `tmux` để chạy song song server lắng nghe và client kết nối.

---

## Level 21 ➔ Level 22
* **Mục tiêu:** Kiểm tra cấu hình tác vụ tự động (**Cronjob**) của `bandit22` trong `/etc/cron.d/` để tìm đường dẫn script và file chứa mật khẩu.
* **Câu lệnh đã dùng:**
  ```bash
  # Gợi ý: kiểm tra /etc/cron.d/ và đọc nội dung file .sh được gọi tới
  ```
* **Password:** `********`
* **Kiến thức rút ra:** Cách đọc hiểu lịch chạy định kỳ của hệ thống (`cron`) và rà soát quyền truy cập các file script tự động.

---

## Level 22 ➔ Level 23
* **Mục tiêu:** Đọc hiểu một đoạn **Bash script** chạy qua Cronjob có sử dụng hàm băm `md5sum` kết hợp biến môi trường `$USER` để tạo tên file tạm trong `/tmp`.
* **Câu lệnh đã dùng:**
  ```bash
  # Gợi ý: tự chạy lại câu lệnh tạo chuỗi md5sum với tên user mục tiêu (bandit23)
  ```
* **Password:** `********`
* **Kiến thức rút ra:** Đọc hiểu biến và lệnh thay thế (`$(...)`) trong Bash script để đoán trước tên file hoặc đường dẫn được sinh tự động.

---

## Level 23 ➔ Level 24
* **Mục tiêu:** Viết một Bash script thả vào thư mục `/var/spool/bandit24/foo` (nơi Cronjob của `bandit24` tự động quét, thực thi và xóa file sau mỗi phút) để sao chép mật khẩu ra ngoài.
* **Câu lệnh đã dùng:**
  ```bash
  # Gợi ý: tạo thư mục trong /tmp, viết script copy /etc/bandit_pass/bandit24, chmod 777 và copy vào thư mục spool
  ```
* **Password:** `********`
* **Kiến thức rút ra:** Tác động của việc phân quyền thư mục thực thi tự động không chặt chẽ và cách quản lý quyền đọc/ghi (`chmod`) giữa các user khác nhau.
