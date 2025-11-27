# Linux Fundamentals – Hands-on Practice by Sol

This repository contains my structured, hands-on study of Linux fundamentals with a focus on what a Cloud / DevOps engineer needs in real-world environments.

It is not just a collection of commands, but a curated set of notes and practical scripts that I wrote while learning how to work efficiently on Linux servers used in production.

---

## 🎯 Goals

- Build a solid understanding of the Linux command line and shell.
- Be comfortable navigating and managing files, permissions, processes, and networking on a server.
- Write practical shell scripts that can automate routine operational tasks.
- Use Linux as a foundation for Cloud, DevOps, and SRE work.

---

## 📚 Topics Covered

1. **Basic Commands & Shell**
   - Navigation, file operations, viewing text, pipes, redirection, combining commands.
2. **Filesystem & Paths**
   - Linux directory structure, absolute vs relative paths, disk usage.
3. **Permissions & Ownership**
   - `chmod`, `chown`, `chgrp`, understanding `ls -l` output.
4. **Processes & Jobs**
   - `ps`, `top`, background jobs, `kill`, `nohup`.
5. **Networking Basics**
   - `ping`, `curl`, `ss`/`netstat`, basic troubleshooting.
6. **systemd & Services**
   - Managing services with `systemctl`, writing simple unit files.
7. **SSH & Remote Access**
   - Connecting to remote machines, using SSH keys.
8. **Practical Automation Scripts**
   - Small but realistic shell scripts used for backups, health checks, disk monitoring, and log cleanup.

---

## 📁 Repository Structure

```text
linux-fundamentals-sol/
  ├── README.md                 # This file
  ├── notes/                    # Markdown notes for each topic
  │     ├── 01_linux_basics_shell.md
  │     ├── 02_filesystem.md
  │     ├── 03_permissions.md
  │     ├── 04_processes.md
  │     ├── 05_networking.md
  │     ├── 06_systemd_ssh.md
  ├── shell_scripts/            # Practical shell scripts
  │     ├── backup_logs.sh
  │     ├── disk_alert.sh
  │     ├── nginx_healthcheck.sh
  │     └── user_report.sh
  ├── filesystem/               # Hands-on filesystem exercises
  ├── permissions/              # chmod/chown examples
  ├── networking/               # curl/ping practice
  ├── systemd/                  # Sample unit files and notes
  └── cheatsheet.md             # Quick reference of frequently used commands (planned)
