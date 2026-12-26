# Bandit Level 6 ➔ Level 10

## Level 6 ➔ Level 7
* **Goal:** Find a file somewhere on the server owned by user `bandit7`, group `bandit6`, and exactly 33 bytes in size.
* **Command used:**
  ```bash
  find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
  cat /var/dpkg/info/bandit7.password
  ```
* **Password:** `********`
* **Key takeaways:** Use `find /` to search across the entire filesystem starting from the root directory.
  Filter by ownership with `-user` and `-group`, and exact byte size with `-size 33c`.
  `Append 2>/dev/null` to discard `Permission denied` error messages (`stderr`) so the matching file path stands out cleanly.
* **Tóm tắt (tiếng Việt):** Tìm file mật khẩu trên toàn hệ thống (từ `/`) thuộc user `bandit7`, group `bandit6`, kích thước đúng `33` bytes bằng `find / -type f -user bandit 7 -group bandit6 -size 33c 2>/dev/null` (dùng `2>/dev/null` để ẩn lỗi `Permission denied`), sau đó `cat` đường dẫn tìm được.

---

## Level 7 ➔ Level 8
* **Goal:** find the password in `data.txt` located next to the word `milionth`.
* **Command used:**
  ```bash
  grep "millionth" data.txt
  ```
* **Password:** `********`
* **Key takeaway:** Use `grep` to search for specific text patterns inside large files instead of reading everything manually.
* **Tóm tắt (tiếng Việt):** Lọc dòng chứa từ `millionth` trong `data.txt` bằng `grep` để lấy mật khẩu màn sau nhanh gọn.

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
