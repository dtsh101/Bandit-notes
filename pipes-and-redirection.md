# Pipes and redirection

## The three ideas
- **Pipe `|`:** sends one command's output into the next command.
- **`>` and `>>`:** `>` writes output to a file and replaces what was there. `>>` adds to the end of the file.
- **`2>`:** sends only error messages to a file. `2>/dev/null` throws errors away.

## Commands I used
1. `ls /etc | wc -l`: counts the files in /etc (169).
2. `ls -l /etc > etc.txt`, then `date >> etc.txt`: saves a long listing, then adds the date to the end.
3. `head -n 5 /etc/passwd` and `tail -n 5 /etc/passwd`: first and last 5 lines. To run both together: `(head -n 5 /etc/passwd; tail -n 5 /etc/passwd)`.
4. `grep bash /etc/passwd`: prints every line that contains "bash".
5. `cut -d: -f1 /etc/passwd | sort`: `cut` splits each line at the colons and keeps the first piece (the username), and `sort` puts them in order.
6. `ls /ofwe 2> errors.txt`, then `cat errors.txt`: saves only the error message from a failing command.
7. `find /etc -type f -name "*.conf" 2>/dev/null | wc -l`: counts the .conf files and hides permission errors.
8. `cut -d: -f7 /etc/passwd | sort | uniq | wc -l`: counts how many different login shells there are.

## What I learned
- A pipe connects a command to another command. A redirect (`>`, `2>`) belongs to the command right before it.
- `uniq` only merges lines that are next to each other, so `sort` has to come first. `uniq -u` isn't the same thing: it prints only lines that appear once.

## Mistakes I fixed
- I forgot `/etc` in `ls -l`, so I listed the wrong folder.
- I typed the error message into the file with `echo`. The `2>` captures the real error.
- I forgot `| sort` on the usernames.
- I used `uniq -u` when I needed plain `uniq`.

## To revise
- (commands, differences between >>,>,2>)

## Tomorrow's first step
- systemd lab at 9:00am: run `systemctl status`.
