# Day 2 — Filesystem Map & Shell Basics

## Notebook Questions Answered
- **Kernel:** Core of Linux that talks to hardware (CPU, RAM, disk). Saw it at `/boot/vmlinuz-6.19.14+kali-amd64`.
- **Shell:** Program inside terminal that reads commands and talks to kernel. Types: `bash`, `zsh`, `sh`, `fish`. (Saw `zsh` binaries in `/bin`.)
- **Terminal:** The text window/app where I type commands.
- **`$` vs `#`:** `$` = normal user (`mahnoor`); `#` = root/admin. Use `sudo` carefully.
- **Where is root?** `/root` — permissions `drwx------`, so normal users can't read it. That's normal security.

## Safe Commands I ran
- `id`, `hostname`, `ps`, `who`
- `man <cmd>` / `<cmd> --help` to ask for help (`q` quits man)
- `cd /` then `ls` to see the top-level filesystem

## Filesystem Peek (read-only `ls`)
- `/` — top-level tree: `bin boot dev etc home lib media mnt opt proc root run sbin srv sys tmp usr var`
- `/boot` — kernel (`vmlinuz-6.19.14+kali-amd64`), `initrd.img`, `grub`, `System.map`
- `/bin` — binaries/commands (includes Kali tools like `aircrack-ng`)
- `/mnt` and `/media` — empty by default (mount points for USB/drives)
- `/tmp` — temporary files (`systemd-private-*`, `VMwareDnD`, etc.)
- `/var` — variable data: `log`, `cache`, `lib`, `spool`, etc.
- `/root` — `drwx------ root root` → permission denied to normal users

## What I learned from errors
- `cat /` → "Is a directory" because `cat` reads files, not folders. Use `ls` for folders.
- Typed `ld /root` instead of `ls /root` → tried to write `a.out` and got Permission denied. Lesson: exact command names matter.
- Linux temp folder is `/tmp`, not `/temp`.

## Reflection
- Ran filesystem exploration alone and the VM did not break.
- Looking inside folders with `ls` is read-only and safe.
