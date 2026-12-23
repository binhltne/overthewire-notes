# 🎯 OverTheWire - Bandit Writeups

Sổ tay ghi chép câu lệnh Linux, tư duy giải đề và các kiến thức hệ thống/bảo mật mình rút ra được trong quá trình luyện tập wargame **Bandit** tại [OverTheWire](https://overthewire.org).

> *Lưu ý: Tuân thủ quy tắc của OverTheWire, tất cả mật khẩu và private key qua màn trong ghi chú này đều được che đi (`********`).*

---

### 📊 Tiến độ (Progress)

| Cụm Level | Chủ đề trọng tâm | Trạng thái | Ghi chú |
| :--- | :--- | :---: | :--- |
| Level 0 ➔ 5 | SSH, đọc file đặc biệt, file ẩn, `file`, `find` | ⏳ | [Xem chi tiết](./bandit/level-00-05.md) |
| Level 6 ➔ 10 | `find` nâng cao, `grep`, `sort`, `uniq`, `strings`, `base64` | ⏳ | [Xem chi tiết](./bandit/level-06-10.md) |
| Level 11 ➔ 15 | `tr` (ROT13), `xxd`, giải nén (`tar/gzip/bzip2`), SSH Key, `nc`, `openssl` | ⏳ | [Xem chi tiết](./bandit/level-11-15.md) |
| Level 16 ➔ 24 | `nmap`, `diff`, SUID binary, `tmux`, `cronjob`, Bash script | ⏳ | [Xem chi tiết](./bandit/level-16-24.md) |
| Level 24 ➔ 34 | Brute-force loop, Restricted Shell Escape, `git` internals | ⏳ | [Xem chi tiết](./bandit/level-24-34.md) |

---

### 🛠️ Thông tin kết nối nhanh
* **Host:** `bandit.labs.overthewire.org`
* **Port:** `2220`
* **Lệnh kết nối mẫu:**
  ```bash
  ssh bandit0@bandit.labs.overthewire.org -p 2220
  ```
