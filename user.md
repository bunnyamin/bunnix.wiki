# Account management

| Command | Example | Comment
| ------- | ------- | -------
| Add user | `# useradd -m -g users -G wheel <USER NAME>`
| Add user, base and root directory | `# useradd -g users -G wheel -b /home -d /home <USER NAME>` | `-m` create or move the home directory.<br/>`-g` User belongs to group; standard group is "users".<br/>`-G` user belongs to additional groups.<br/>`-s` user shell, for example, `/bin/zsh`. Careful, the login shell must be one of those listed in /etc/shells, otherwise the PAM module `pam_shell` will deny the login request.<br/>`-b` `--base-dir <path>`.<br/>`-d` `--home-dir <path>`.<br/>
| Add user that cannot login (e.g. for system daemon) | `# useradd -r -s /bin/false <USER NAME>`
| Create an alias for root user | `useradd --non-unique -uid 0 -gid 0 --no-user-group -d /path/to/admin/ -M admin` | For example, when a different directory is needed for system administrative purposes.
| Change user home directory | `usermod -d /newhome/username username`
| Change root home directory | Edit `/etc/passwd` and change `root:x:0:0:root:/root:/usr/bin/bash` to `root:x:0:0:root:/new/root/home:/usr/bin/bash`
| Add user to group | `# usermod -aG <GROUP NAME> <USER NAME>`
| Add user to group | `# gpasswd -a <USER NAME> <GROUP NAME>`
| Remove user from group | `gpasswd --delete <USER NAME> <GROUP NAME>`
| Assign password to root account | `# passwd`
| Assign password to user account | `# passwd <USER NAME>`
| Show all groups | `# cat /etc/group`
| Show a specific user's groups | `# groups <USER NAME>`
| Create group | `# groupadd <GROUP NAME>`
| Modify existing user | `# usermod <USER NAME>`
| Remove user | `# userdel <USER NAME>`
| Reload user | `su - <USER NAME>` | Reload group assignments without having to logout, login. Requires that the user provides their password.

| Group | Description
| ----- | -----------
| `storage` | allow mounting
| `power` | ...
| `wheel` | allow user to execute, for example, sudo and su

# Information
| Command | Example | Comment
| ------- | ------- | -------
| Active user login id and groups | `$ id` -> `uid=1000(user) gid=100(users) groups=100(users),10(wheel),97(input)` | 
| Login history | `$ last` -> `user  tty1  Mon Sep 3 18:34  still logged in` |
| Last reboot | `$ last reboot` -> `reboot  system boot  4.17.4-1-ARCH    Sat Sep  1 07:39 - 02:42  (19:03) ...` | The user `reboot` is a pseudo user that logs in each time the system is rebooted.
| Users logged in on system | `$ w` -> <pre>USER  TTY   LOGIN@  IDLE    JCPU   PCPU   WHAT<br/>user  tty1  11:37   10:49m  15:45  0.00s  xinit ~/.xinitrc -- ~/.xserverrc :0 vt1 -keeptty -auth /tmp/serverauth.aA1bcDEFGH</pre>
| Name of user currently logged in | `$ whoami` -> `user`
| Login info about user | `$ pinky user` -> <pre>Login  Name  TTY    Idle   When              Where<br/>user         *tty1  11:06  2018-09-02 11:37 </pre><br/>`$ who` -> `user  tty1  2018-09-03 18:34`

# Sudo

| Error | Cause | Consequence | Remedy
| ----- | ----- | ----------- | ------
| `sudo: can't open /etc/sudoers: Permission denied sudo: no valid sudoers sources found, quitting` | | | Ensure user `root` has permission `755` on root `/`.
