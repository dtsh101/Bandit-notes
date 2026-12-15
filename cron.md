# Cron

## What it is
cron runs commands on a schedule. My list of jobs is called a crontab.

## The five fields
`minute hour day-of-month month day-of-week`
- `* * * * *` runs every minute.
- `0 9 * * *` runs every day at 9am (I checked this on crontab.guru).

## Commands I used
- `systemctl status cron`: checks cron is running.
- `crontab -e`: edits my crontab.
- `* * * * * date >> ~/cron-test.txt`: runs every minute and adds the date to a file.
- `cat ~/cron-test.txt`: after a couple of minutes, a new date line had appeared each minute.
- `crontab -l`: lists my jobs. I used it to confirm the test job was removed.

## What I learned
- `>>` appends, so every run adds a line. `>` would overwrite the file each time.
- I removed the test job afterwards, so it doesn't run forever.

## Tomorrow's first step
- Logs lab: `/var/log`, `journalctl -u`, `tail -f`.
