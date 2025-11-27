# 01 – Linux Basic Commands & Shell

## 1. Goals

- Become comfortable using the Linux terminal as my primary interface.
- Learn how to navigate directories, create/move/delete files.
- Practice viewing and filtering text using pipes and redirection.
- Understand how to combine commands to solve small real-world problems.

---

## 2. Basic Navigation & Files

### 2.1 Commands

- `pwd` – print current working directory
- `ls` – list files in the current directory
  - `ls -l` (long format, shows permissions, owner, size, date)
  - `ls -a` (shows hidden files)
- `cd <dir>` – change directory
  - `cd ..` (go up one level)
  - `cd ~` (go to home directory)
- `mkdir <dir>` – create a directory
- `touch <file>` – create an empty file or update its timestamp
- `cp <src> <dst>` – copy files or directories
  - `cp -r <src_dir> <dst_dir>` – copy directory recursively
- `mv <src> <dst>` – move or rename files
- `rm <file>` – remove file
  - `rm -r <dir>` – remove directory recursively **(dangerous)**

### 2.2 Practice Examples

```bash
# Create a practice directory
mkdir -p ~/linux_practice/navigation
cd ~/linux_practice/navigation

# Create some files
touch file1.txt file2.txt

# Copy and move
cp file1.txt file1_backup.txt
mv file2.txt subfile.txt

# Make a subdirectory and move into it
mkdir subdir
mv subfile.txt subdir/

# List everything
ls
ls -l
