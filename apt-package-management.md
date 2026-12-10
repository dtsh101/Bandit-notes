# apt: package management

## Commands I used
- `sudo apt update`: refreshes the list of available packages. It doesn't install anything.
- `apt search htop`: searches the package list for a name.
- `apt show htop`: shows info about a package before I install it.
- `sudo apt install htop`: downloads and installs it.
- `htop`: runs it. Press `q` to quit.
- `which htop`: shows where the program file is installed (`/usr/bin/htop`).
- `sudo apt remove htop`: uninstalls it.
- `which htop`: prints nothing, which confirms it's gone.

## What I learned
- `update` refreshes the list, and `upgrade` installs newer versions of what I already have. Run `update` first.
- `man htop` failed before installing, because the manual page comes with the program. `apt show` works before installing.
- `sudo` is needed for anything that changes the system.

## Mistakes I fixed
- I used `apt upgrade` when I meant `apt update`.
- I wrote just `htop` for the search, when I needed `apt search htop`.

## Tomorrow's first step
- systemd lab at 9:00am: run `systemctl status` and check that systemd is running.
