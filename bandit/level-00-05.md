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
* **Goal:** Find and read the only human-readable file in the 'inhere' directory.
* **Command used :**
  ```bash
  cd inhere
  ls -la
  cat .hidden
  ```
* **Password:** `********`
* **Key takeaways:** Hidden files(dotfiles) start with a dot(`.`) and are not shown by plain `ls`.
  Use `ls -la` (`-l` for long listing, `-a` for all files including hidden ones) to spot them.

---

## Level 4 ➔ Level 5
* **Goal:** Find and read the only human-readable file in the inhere directory
* **Command used :**
  ```bash
  cd inhere
  file ./-*
  cat ./-
  ```
* **Password:** `********`
* **Key takeaways:** `File` checks actual file types (such as `ASCII` text vs. binary `data`) regardless of file name or extension
  Using `./-*` matches dashed filenames in the current directory without letting the shell treat them as flags.
---

## Level 5 ➔ Level 6
* **Goal:** Find a file somewhere under 'inhere' that is human-readable, exactly 1033 bytes in size, and not executable.
* **Command used :**
  ```bash
  cd inhere
  find . -type f -size 1033c ! executable
  cat ./maybehere07/.file2
  ```
* **Password:** `********`
* **Key takeaways:** `Find` searches recursively across nested directories using multiple filters at once.
  `-type f` matches only regular files, `-size 1033c` matches an exact size in bytes (`c`), and `! executable` excludes executable files.
  Remember to use `ls -la` when browsing manually so you don't miss hidden files (dotfiles) like `.file2`
---


