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
* **Mục tiêu:** find the only line in `data.txt` that appears exactly once.
* **Command used:**
  ```bash
  sort data.txt | uniq -u
  ```
* **Password:** `********`
* **Key takeaways:** `uniq` only compares adjacent lines, so you musst `sort` the input first to group identical lines together.
  Use `|` (pipe) to send `sort`'s output directly into `uniq` without creating temporay files.
  `-u` prints only unique (non-repeated) lines; `-c` prints occurrence counts for verification.
* **Tóm tắt (tiếng Việt):** Sắp xếp các dòng trong `data.txt` bằng sort để các dòng trùng đứng cạnh nhau, rồi dùng pipe (`|`) chuyển qua `uniq -u` để lấy đúng dòng chỉ xuất hiện 1 lần (có thể dùng uniq -c để kiểm tra số lần lặp).

---

## Level 9 ➔ Level 10
* **Goal:** find the password in `data.txt` inside one of the few human-readable strings preceded by several `=` characters.
* **Command used:**
  ```bash
  strings data.txt | grep "=="
  ```
* **Password:** `********`
* **Key takeaways:** Use `strings` to extract printable text from binary files.
  Pipe into `grep "=="` to quickly narrow down lines with repeated `=` prefixes.
* **Tóm tắt (tiếng Việt):** Dùng `strings data.txt` để lọc chuổi đọc được trong file nhị phân, rồi nối pipe (`|`) qua `grep "=="` để tìm dòng mật khẩu có nhiều dấu = đứng trước.

---

## Level 10 ➔ Level 11
* **Goal:** Decode the Base64-encoded password stored in `data.txt`.
* **Command used:**
  ```bash
  base64 -d data.txt
  ```
* **Password:** `********`
* **Key takeaways:** Base64 is an  encoding scheme (not encrytion), so anyone with the right tool can decode it immediately.
  Use `base64 -d` to decode data from a file or pipe
* **Tóm tắt (tiếng Việt):** Giải mã dữ liệu Base64 trong `data.txt` bằng `base64 -d data.txt` để lấy mật khẩu màn tiếp theo (nhớ rằng Base64 chỉ là mã hóa định dạng, không phải mã hóa bảo mật).
