# Users and groups

## Commands I used
- `sudo useradd -m testuser`: sudo gave me permission as a superuser to make a user (testuser). -m creates an auto directory for the user
- `sudo userdel -r testuser`: delete the user & its home folder as a superuser
- `id testuser`: revealed identity of user
- `groups testuser`: shows all groups testuser is in
- `sudo groupadd devteam`: created a group called devteam as a superuser
- `sudo groupdel devteam`: then deleted later on
- `sudo usermod -a -G devteam testuser`: this allowed me to modify the user to the group whilst keeping the user appended to other groups 
- `sudo chown :devteam xx`: changed ownership of the group folder to the group & user 
- `chmod 770 xx`: Owner & group full acces. Only owner and group can enter nobody else
- `ls -ld xx`: list folders inside NOT the files 
- `sudo -u outsider ls xx`: runs a command as another user. Done this as a verification if chmod 770 was successful

## What I learned
- 770 vs 776 vs 772: nobody else entering means 770 so there's no leaks
- Why `-a` matters with `-G`: it didn't remove the user from other groups,, -G [group] is the group to be added into
- A few times permission was denied for actions like adding or deleting user/groups. 
- Sudo : sudo runs a command as root, the all-powerful admin user (have to be very careful)
