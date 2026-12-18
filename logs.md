# Logs

## Commands
- `ls /var/log` : list the log files on the system
- `tail -20 file` : show the last 20 lines of a file
- `sudo tail -f /var/log/syslog` : follow a log live (-f = follow)
- `sudo systemctl restart cron` : restart the cron service
- `journalctl -u cron -n 10 --no-pager` : last 10 log lines for the cron service
- `journalctl -p err -S today --no-pager` : error-level messages since today
- `grep session /var/log/auth.log | wc -l` : count lines containing "session" (result: 18)

## What I learned
- `tail -f` keeps the command open and prints new lines as they are written. Ctrl+C stops it.
- `journalctl` flags: `-u` = unit (service name), `-n` = number of lines, `-p` = priority, `-S` = since.
- Priority levels, most to least serious: emerg, alert, crit, err, warning, notice, info, debug. `-p err` shows errors and worse.
- `systemctl` controls services (start, stop, restart, status). `journalctl` reads their logs. Check `systemctl status` first, then `journalctl -u name` to find out why.
- Restarting cron showed in the journal as Stopping, Deactivated, Stopped, Started, with a new PID.
- "No entries" from journalctl means nothing matched, not that the command failed.

## Mistakes
- Used `journalctl -p -s`. `-p` needs a value (`-p err`), and the since flag is a capital `-S`.
- Ran `ls /var/log/auth.log | grep sessions`. `ls` prints the file name, not the contents, so grep found nothing. Fix: `grep session /var/log/auth.log | wc -l`.
- Searched for `sessions` instead of `session`, so I got 0.

## Tomorrow's first step
Create the Ubuntu Server VM in VirtualBox.
