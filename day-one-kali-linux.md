# Day 1 — First Safe Commands & VM Check

## My Machine
- Username: `mahnoor`
- Kali IP (`eth0`): `192.168.17.xxx'
- Disk space free: 72G of 93G total
- RAM free: 6.7Gi of 7.7Gi total
- Environment: Kali Linux inside VMware Workstation (VM)

## Commands I ran & what they mean
- `hostname` — shows/requests the machine's name
- `ip a` — shows network interfaces and IP addresses
- `df -h` — shows disk space in human-readable format
- `free -h` — shows RAM and swap usage
- `whoami` — prints the current logged-in user

## What broke + what I learned
- Typed `df - h` (with a space) → got "No such file or directory". Fixed by typing `df -h` (no space). **Lesson: command flags like `-h` stay attached.**
- Typed `hostname ct 1` → got usage help. **Lesson: `hostname` alone displays the name; extra arguments change it.**
- Typed a misspelled host command → "Command not found". Lesson: Linux checks exact spelling; errors are harmless. 

## Fear Check
- Ran my first read-only commands alone without the course instructor.
- Proved to myself the VM is safe: 72G disk free, 6.7G RAM free. Nothing is going to burst. 
