# account management
| command | example | comment
| ------- | ------- | -------
| add user | `# useradd -m -g users -G wheel <user>`
| add user, base and root directory | `# useradd -g users -G wheel -b /home -d /home <user>` | `-m` create or move the home directory.<br/>`-g` User belongs to group; standard group is "users".<br/>`-G` user belongs to additional groups.<br/>`-s` user shell, for example, `/bin/zsh`. Careful, the login shell must be one of those listed in /etc/shells, otherwise the PAM module `pam_shell` will deny the login request.<br/>`-b` `--base-dir <path>`.<br/>`-d` `--home-dir <path>`.<br/>
| add user to group | `useradd -G <group> <user>`
| add user to group | `gpasswd -a <user> <group>`
| assign password to root account | `# passwd`
| assign password to user account | `# passwd <user>`
| remove user | `# /usr/sbin/userdel <user>`
| group | description
| `storage` | allow mounting
| `power` | ...
| `wheel` | allow user to execute, for example, sudo and su
