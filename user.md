# Account management
| command | example | comment
| ------- | ------- | -------
| add user | `# useradd -m -g users -G wheel <USER NAME>`
| add user, base and root directory | `# useradd -g users -G wheel -b /home -d /home <USER NAME>` | `-m` create or move the home directory.<br/>`-g` User belongs to group; standard group is "users".<br/>`-G` user belongs to additional groups.<br/>`-s` user shell, for example, `/bin/zsh`. Careful, the login shell must be one of those listed in /etc/shells, otherwise the PAM module `pam_shell` will deny the login request.<br/>`-b` `--base-dir <path>`.<br/>`-d` `--home-dir <path>`.<br/>
| add user that cannot login (e.g. for system daemon) | `# useradd -r -s /bin/false <USER NAME>`
| move user home directory | `usermod -d /newhome/username username`
| add user to group | `# usermod -aG <GROUP NAME> <USER NAME>`
| add user to group | `# gpasswd -a <USER NAME> <GROUP NAME>`
| remove user from group | `gpasswd --delete <USER NAME> <GROUP NAME>`
| assign password to root account | `# passwd`
| assign password to user account | `# passwd <USER NAME>`
| show all groups | `# cat /etc/group`
| show a specific user's groups | `# groups <USER NAME>`
| create group | `# groupadd <GROUP NAME>`
| modify existing user | `# usermod <USER NAME>`
| remove user | `# userdel <USER NAME>`
| reload user | `su - <USER NAME>` | Reload group assignments without having to logout, login. Requires that the user provides their password.

| group | description
| ----- | -----------
| `storage` | allow mounting
| `power` | ...
| `wheel` | allow user to execute, for example, sudo and su

# Information
| command | example | comment
| ------- | ------- | -------
| active user login id and groups | `$ id` -> `uid=1000(user) gid=100(users) groups=100(users),10(wheel),97(input)` | 
| login history | `$ last` -> `user  tty1  Mon Sep 3 18:34  still logged in` |
| last reboot | `$ last reboot` -> `reboot  system boot  4.17.4-1-ARCH    Sat Sep  1 07:39 - 02:42  (19:03) ...` | The user `reboot` is a pseudo user that logs in each time the system is rebooted.
| users logged in on system | `$ w` -> <pre>USER  TTY   LOGIN@  IDLE    JCPU   PCPU   WHAT<br/>user  tty1  11:37   10:49m  15:45  0.00s  xinit ~/.xinitrc -- ~/.xserverrc :0 vt1 -keeptty -auth /tmp/serverauth.aA1bcDEFGH</pre>
| name of user currently logged in | `$ whoami` -> `user`
| login info about user | `$ pinky user` -> <pre>Login  Name  TTY    Idle   When              Where<br/>user         *tty1  11:06  2018-09-02 11:37 </pre><br/>`$ who` -> `user  tty1  2018-09-03 18:34`

# Sudo

| error | cause | consequence | remedy
| ----- | ----- | ----------- | ------
| `sudo: can't open /etc/sudoers: Permission denied sudo: no valid sudoers sources found, quitting` | | | Ensure user `root` has permission `755` on root `/`.
