# Bandit Level 11 ➔ Level 15

## Level 11 ➔ Level 12
* **Mục tiêu:** Giải mã văn bản bị dịch chuyển ký tự theo chuẩn **ROT13** (chữ cái xoay vòng 13 vị trí).
* **Câu lệnh đã dùng:**
  ```bash
  # Gợi ý: dùng lệnh tr để ánh xạ bảng chữ cái
  ```
* **Password:** `********`
* **Kiến thức rút ra:** Thay thế và chuyển đổi ký tự hàng loạt trên luồng văn bản bằng lệnh `tr`.

---

## Level 12 ➔ Level 13
* **Mục tiêu:** Khôi phục file dữ liệu từ dạng **Hexdump** (`xxd`) và giải nén qua nhiều lớp nén lồng nhau (`gzip`, `bzip2`, `tar`).
* **Câu lệnh đã dùng:**
  ```bash
  # Gợi ý: tạo thư mục tạm trong /tmp, dùng xxd -r, lệnh file để kiểm tra định dạng nén trước khi giải nén
  ```
* **Password:** `********`
* **Kiến thức rút ra:** Quy trình làm việc trong thư mục tạm `/tmp`, chuyển ngược hexdump bằng `xxd -r`, xác định định dạng file thật qua magic bytes bằng lệnh `file` thay vì nhìn đuôi file.

---

## Level 13 ➔ Level 14
* **Mục tiêu:** Sử dụng **SSH Private Key** có sẵn để đăng nhập sang user `bandit14` mà không cần password.
* **Câu lệnh đã dùng:**
  ```bash
  # Gợi ý: ssh -i <private_key> bandit14@localhost -p 2220
  ```
* **Password:** `********` *(Sử dụng SSH Key thay thế)*
* **Kiến thức rút ra:** Cơ chế xác thực không mật khẩu bằng cặp khóa SSH (`-i`), lưu ý phân quyền file key (`chmod 600` hoặc `400`).

---

## Level 14 ➔ Level 15
* **Mục tiêu:** Gửi mật khẩu hiện tại tới cổng mạng `30000` trên `localhost` để nhận mật khẩu màn tiếp theo.
* **Câu lệnh đã dùng:**
  ```bash
  # Gợi ý: nc (netcat) hoặc telnet
  ```
* **Password:** `********`
* **Kiến thức rút ra:** Dùng `nc` (Netcat) để giao tiếp trực tiếp với các dịch vụ mạng qua giao thức TCP/UDP.

---

## Level 15 ➔ Level 16
* **Mục tiêu:** Tương tự màn 14 nhưng kết nối tới cổng `30001` có bọc bảo mật **SSL/TLS**.
* **Câu lệnh đã dùng:**
  ```bash
  # Gợi ý: openssl s_client -connect localhost:30001
  ```
* **Password:** `********`
* **Kiến thức rút ra:** Kiểm tra kết nối và gửi dữ liệu qua kênh mã hóa SSL/TLS bằng công cụ dòng lệnh `openssl s_client`.
