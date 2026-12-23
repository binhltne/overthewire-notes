# Bandit Level 0 ➔ Level 5

## Level 0 ➔ Level 1
* **Mục tiêu:** Đăng nhập SSH vào server bằng user `bandit0` và tìm mật khẩu cho `bandit1` nằm trong file `readme`.
* **Câu lệnh đã dùng:**
  ```bash
  ssh bandit0@bandit.labs.overthewire.org -p 2220
  ls -la
  cat readme
  ```
* **Password:** `********`
* **Kiến thức rút ra:** Cách chỉ định cổng kết nối SSH bằng tham số `-p` và kiểm tra danh sách file trong thư mục hiện tại.

---

## Level 1 ➔ Level 2
* **Mục tiêu:** Đọc nội dung file có tên là dấu gạch ngang (`-`) nằm trong thư mục home.
* **Câu lệnh đã dùng:**
  ```bash
  # Dùng đường dẫn tương đối để tránh bash hiểu nhầm '-' là option của lệnh cat
  cat ./-
  ```
* **Password:** `********`
* **Kiến thức rút ra:** Các ký tự đặc biệt như `-` thường được shell hiểu là cờ (flag/argument). Để thao tác với file tên `-`, cần gọi kèm đường dẫn (`./-`) hoặc dùng dấu `--` (`cat -- -`).

---

## Level 2 ➔ Level 3
* **Mục tiêu:** *(Tự điền khi bạn chơi tới màn này)*
* **Câu lệnh đã dùng:**
  ```bash
  # Điền câu lệnh tại đây
  ```
* **Password:** `********`
* **Kiến thức rút ra:** *(Ghi chú ngắn gọn)*
