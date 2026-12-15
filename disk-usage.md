# Disk usage

## Commands I used
- `df -h`: shows how full each disk is, in human-readable sizes. The `/` line shows size, used, available and Use%.
- `du -sh ~`: shows the total size of my home folder.
- `lsblk`: lists disks and partitions. In WSL the output looks different from a normal machine.
- `du -sh /etc/* 2>/dev/null | sort -h | tail -3`: shows the 3 biggest folders in /etc.

## What I learned
- `df` is about whole disks, and `du` is about folders and files. I use `df` to see how full a disk is, and `du` to find what's using the space.
- `-h` means human-readable (MB and GB), and `-s` means summary (one total, not every subfolder).
- `sort -h` sorts by those human-readable sizes, which a plain `sort` gets wrong.
- `2>/dev/null` hides the permission errors so the list stays clean.

## Tomorrow's first step
- Logs lab: `/var/log`, `journalctl -u`, `tail -f`.
