# systemd: services

## What it is
systemd is the manager that starts, stops and watches background programs (services). `systemctl` is the command I use to control it.

## Commands I used
- `systemctl status`: overview of the whole system and everything running under systemd. Press `q` to exit.
- `systemctl list-units --type=service --state=running`: lists the services running right now.
- `systemctl status cron`: report on one service. I look for **active (running)** and the latest log lines.
- `sudo systemctl stop cron`: stops the service. It prints nothing, so I check with `status`, which said: inactive (dead)
- `sudo systemctl start cron`: starts it again. `status` then said: active (running) 
- `systemctl is-enabled cron`: tells me if it starts at boot. Mine said: enabled

## What I learned
- `status` is how I check what happened, because most commands print nothing when they work.
- Changing a service needs `sudo`. Checking it doesn't.
- "active (running)" means it's up, "inactive (dead)" means it's stopped, and "enabled" means it starts on boot.

## Mistakes / things that confused me
- I realised I required sudo to make changes to services

## To revise
- The difference between a service being stopped and being disabled.

## Tomorrow's first step
- Finish Bandit 12 (hexdump, then decompress layer by layer).
