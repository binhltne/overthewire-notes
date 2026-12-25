# Bandit Level 0 ➔ Level 5

## Level 0 ➔ Level 1
* **Goal:** Log into the game  using SSH.
* **Command used :**
  ```bash
  ssh bandit0@bandit.labs.overthewire.org -p 2220
  ls -la
  cat readme
  ```
* **Password:** `********`
* **Key takeaways:** Specify the SSH port with the `-p` and list file in the current.

---

## Level 1 ➔ Level 2
* **Goal:** Read the contents of the file named "-" in the home directory.
* **Command used:**
  ```bash
  # Use relative path to prevent bash from mistaking '-' for an option of the "cat" command.
  cat ./-
  ```
* **Password:** `********`
* **Key takeaways:** Special Characters like `-` are typically interpreted by the shell as flags  (flag/argument). To interact with a file named  `-`, specify its path (`./-`) or use `--` (`cat -- -`).

---

## Level 2 ➔ Level 3
* **Goal:** Read the contents of the file named "--" in the home directory.
* **Command used:**
  ```bash
   cat ./--spaces\ in\ this\ filename--
  ```
* **Password:** `********`
* **Kiến thức rút ra:** Space in filenames separate in the shell escape with \ or wrapped in quotes ("..." / '...').

## Level 3 ➔ Level 4
* **Goal:** Log into the game  using SSH.
* **Command used :**
  ```bash
  ssh bandit0@bandit.labs.overthewire.org -p 2220
  ls -la
  cat readme
  ```
* **Password:** `********`
* **Key takeaways:** Specify the SSH port with the `-p` and list file in the current.

---

## Level 4 ➔ Level 5
* **Goal:** Log into the game  using SSH.
* **Command used :**
  ```bash
  ssh bandit0@bandit.labs.overthewire.org -p 2220
  ls -la
  cat readme
  ```
* **Password:** `********`
* **Key takeaways:** Specify the SSH port with the `-p` and list file in the current.

---


