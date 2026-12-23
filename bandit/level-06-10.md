# Bandit Level 6 ➔ Level 10

## Level 6 ➔ Level 7
* **Mục tiêu:** Tìm file nằm rải rác trên toàn hệ thống (thuộc user `bandit7`, group `bandit6`, dung lượng 33 bytes).
* **Câu lệnh đã dùng:**
  ```bash
  # Gợi ý: dùng find từ thư mục gốc (/) và lọc bỏ thông báo lỗi Permission denied (2>/dev/null)
  ```
* **Password:** `********`
* **Kiến thức rút ra:** Tìm kiếm nâng cao với `find` theo owner (`-user`), group (`-group`), kích thước (`-size`) và điều hướng luồng lỗi (`2>/dev/null`).

---

## Level 7 ➔ Level 8
* **Mục tiêu:** Tìm mật khẩu nằm cạnh từ khóa `millionth` trong file `data.txt`.
* **Câu lệnh đã dùng:**
  ```bash
  # Gợi ý: grep
  ```
* **Password:** `********`
* **Kiến thức rút ra:** Lọc chuỗi văn bản theo từ khóa nhanh chóng với lệnh `grep`.

---

## Level 8 ➔ Level 9
* **Mục tiêu:** Tìm dòng văn bản chỉ xuất hiện duy nhất 1 lần trong file `data.txt`.
* **Câu lệnh đã dùng:**
  ```bash
  # Gợi ý: kết hợp sort và uniq -u
  ```
* **Password:** `********`
* **Kiến thức rút ra:** Cách dùng đường ống (`|`) kết hợp `sort` và `uniq` (lưu ý `uniq` chỉ lọc được các dòng trùng nằm liền kề nhau nên luôn phải `sort` trước).

---

## Level 9 ➔ Level 10
* **Mục tiêu:** Trích xuất chuỗi ký tự đọc được (human-readable) đứng sau nhiều dấu `=` trong file nhị phân `data.txt`.
* **Câu lệnh đã dùng:**
  ```bash
  # Gợi ý: strings và grep
  ```
* **Password:** `********`
* **Kiến thức rút ra:** Dùng `strings` để trích xuất văn bản thô từ file nhị phân hoặc file bị lỗi định dạng.

---

## Level 10 ➔ Level 11
* **Mục tiêu:** Giải mã dữ liệu đang được mã hóa **Base64** trong file `data.txt`.
* **Câu lệnh đã dùng:**
  ```bash
  # Gợi ý: base64 -d
  ```
* **Password:** `********`
* **Kiến thức rút ra:** Nhận diện và giải mã chuỗi Base64 trực tiếp trên terminal Linux.
