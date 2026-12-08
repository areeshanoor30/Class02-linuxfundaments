# Class 02: Linux Fundamentals & System Administration

## 🎯 Class Objectives & Key Learnings
This repository contains my hands-on lab documentation, command references, and visual proof (PDF reports) for **Class 2: Linux Fundamentals**. By completing these 10 practical tasks on an Ubuntu 22.04 LTS AWS EC2 instance, I learned how to:
* Identify Linux distributions, kernel versions, and hardware/software architecture layers.
* Navigate the Linux Filesystem Hierarchy (`/`, `/etc`, `/var`, `/home`, `/bin`) using absolute and relative paths.
* Understand the Terminal, Shell (Bash), and standard CLI command structures (`command [options] [arguments]`).
* Create, manage, edit, and search files using core CLI tools, `Nano`, `Vim`, `find`, and `locate`.
* Administer Linux user accounts, groups, `sudo` privileges, and file ownership/permissions (`chmod`, `chown`, `chgrp`).

---

## 📂 Practical Lab Reports (Screenshots & Outputs)
Click any task report below to view the full step-by-step screenshots and terminal outputs:

* 📄 **[Task 01: Identify Linux System, Distribution & Architecture](./Task-01.pdf)**
* 📄 **[Task 02: Explore the Linux File System Hierarchy](./Task-02.pdf)**
* 📄 **[Task 03: Terminal, Shell, CLI & Command Structure](./Task-03.pdf)**
* 📄 **[Task 04: CLI Navigation & File Paths](./Task-04.pdf)**
* 📄 **[Task 05: Create, Copy, Move, Rename & Delete Files](./Task-05.pdf)**
* 📄 **[Task 06: View, Edit & Search Files](./Task-06.pdf)** *(Uploading soon)*
* 📄 **[Task 07: Account Types, User Files, sudo & su](./Task-07.pdf)** *(Uploading soon)*
* 📄 **[Task 08: Create, Modify, Secure & Delete User Accounts](./Task-08.pdf)** *(Uploading soon)*
* 📄 **[Task 09: User & Group Management](./Task-09.pdf)** *(Uploading soon)*
* 📄 **[Task 10: File Ownership & Permissions](./Task-10.pdf)** *(Uploading soon)*

---

## 🛠️ Step-by-Step Implementation & Command Reference

### Task 01: Identify Your Linux System, Distribution & Architecture
* `cat /etc/os-release` & `lsb_release -a` — Displays the Linux distribution details (`Ubuntu 22.04.4 LTS`, Debian-based).
* `uname -r` & `uname -a` — Prints the exact Linux kernel version (`6.5.0-1018-aws`) and system architecture.
* `lscpu`, `free -h`, `lsblk` — Inspects the hardware layer (CPU cores, human-readable RAM usage, and block storage partitions).
* `echo $SHELL`, `which ls`, `ldd /bin/ls` — Verifies the active shell (`/bin/bash`), binary utility paths, and shared system libraries (`libc.so.6`).
* `who`, `ps -e | wc -l`, `which apt` — Confirms multiuser logins, multitasking processes, and the `apt` package manager.

### Task 02: Explore the Linux File System Hierarchy
* `ls /`, `df -h /`, `findmnt /` — Lists root directories and confirms disk mount points (`ext4`).
* `ls /home` & `sudo ls -ld /root` — Compares standard user home folders against the restricted `/root` directory (`drwx------`).
* `ls /etc` & `ls /var/log` — Inspects system configuration files (`/etc`) and system logs (`/var/log`).
* `ls -ld /bin` & `ls -ld /tmp` — Confirms `/bin` links to `/usr/bin` and checks the sticky bit (`t`) on `/tmp`.

### Task 03: Terminal, Shell, CLI & Command Structure
* `tty`, `echo $0`, `cat /etc/shells` — Identifies the terminal window (`/dev/pts/0`), active shell (`bash`), and available login shells.
* `ls -l /home` — Demonstrates standard command structure: `ls` (command), `-l` (option), and `/home` (argument).
* `ls -la ~` — Combines `-l` (long format) and `-a` (hidden files) into a single option flag.
* `whoami && pwd && date` — Chains multiple commands sequentially using `&&`.

### Task 04: CLI Navigation & File Paths
* `pwd` — Prints the current working directory.
* `ls -l`, `ls -a`, `ls -lh` — Lists directory contents with detailed permissions, hidden dot-files, and human-readable file sizes.
* `cd ~`, `cd /`, `cd -`, `cd ..` — Navigates to the home directory (`~`), root (`/`), previous directory (`-`), and parent directory (`..`).
* `clear` & `history` — Clears the terminal screen and lists previously executed commands.

### Task 05: Create, Copy, Move, Rename & Delete Files
* `touch file1.txt file2.txt` — Creates empty files or updates timestamps on existing files.
* `mkdir -p projects/linux/week1` — Creates nested directory trees automatically using `-p`.
* `cp file1.txt backup/` & `cp -r projects projects_backup` — Copies files and recursively copies directories (`-r`).
* `mv file2.txt renamed.txt` — Renames files in place or moves them to another directory.
* `rm`, `rmdir`, `rm -r`, `rm -i` — Safely deletes files, empty directories (`rmdir`), and non-empty directories (`rm -r`).

### Task 06: View, Edit & Search Files
* `cat`, `less`, `head -n 5`, `tail -n 3` — Displays full files, pages through large files, or previews top/bottom lines.
* `tail -f /var/log/syslog` — Monitors log files in real time as new events occur.
* `nano` & `vim` — Creates and edits text files using terminal editors (practicing Vim's Normal, Insert, and Command-line modes).
* `find /home -name "*.txt"` — Searches the directory tree live for matching files.
* `sudo updatedb` & `locate` — Updates the file index database and performs fast file lookups.

### Task 07: Account Types, User Information Files, `sudo` & `su`
* `whoami` & `id` — Displays the current username, UID (`1000`), GID, and group memberships (`root` is always UID `0`).
* `/etc/passwd`, `/etc/shadow`, `/etc/group` — Inspects user account definitions, restricted password hashes, and group lists.
* `sudo apt update` — Executes administrative commands with elevated privileges.
* `sudo su -` & `sudo -i` — Switches to an interactive root login shell.

### Task 08: Create, Modify, Secure & Delete User Accounts
* `sudo useradd -m hamza` & `sudo adduser sara` — Creates new user accounts with home directories (`/home/...`).
* `sudo usermod -s /bin/bash hamza` — Modifies a user's default login shell.
* `sudo passwd`, `passwd -l`, `passwd -u` — Sets, locks (`-l`), and unlocks (`-u`) user passwords.
* `sudo chage -M 90 hamza` — Enforces a 90-day maximum password expiration policy.
* `sudo userdel -r sara` — Safely removes a user account along with their home directory (`-r`).

### Task 09: User & Group Management
* `sudo groupadd developers` — Creates a new user group.
* `sudo usermod -aG developers student1` — Appends (`-aG`) a user to a supplementary group without overwriting existing groups.
* `sudo gpasswd -d student1 developers` — Removes a user from a group.
* `sudo groupmod -n qa testers` & `sudo groupdel qa` — Renames and deletes groups.

### Task 10: File Ownership & Permissions (`chmod`, `chown`, `chgrp`)
* `stat -c '%A %a %U %G %n'` — Displays symbolic permissions, numeric octal values, owner, and group.
* `chmod u+x script.sh` & `chmod 755 script.sh` — Modifies file permissions using symbolic and numeric (`r=4, w=2, x=1`) notation.
* `sudo chown -R hamza:developers projects/` — Recursively changes file owner and group ownership.
* `sudo chgrp developers notes.txt` — Changes the group ownership of a file.
* `sudo chmod -R 775 /srv/project` — Configures a shared team directory writable only by members of the `developers` group.

---

## 📜 Command History Log
— Exported history of the last 100 terminal commands executed on the Ubuntu EC2 instance

---

## 🔗 LinkedIn Post
Check out my LinkedIn post summarizing my key takeaways from this lab:  



