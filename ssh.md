# SSH (Secure SHell)
# server
## configuration
* [/etc/ssh/sshd_config](../blob/master/fhs/etc/ssh/sshd_config)
### systemd
* `/lib/systemd/system/sshd.service`

>As described in [Arch Linux Wiki article on SSH](https://wiki.archlinux.org/index.php/OpenSSH#Daemon_management), OpenSSH 8.0p1-3 has removed support for the [/systemd/system/sshd.socket](../blob/master/fhs/etc/systemd/system/sshd.socket) due to it being susceptible to denial of service.

# client
## login
* `$ ssh -F /<PATH TO ssh_config> -i /<PATH TO PUBLIC KEY> -p <PORT> <USER>@<IP, DOMAIN NAME>`
* `$ ssh <NAME DEFINED IN ~/.ssh/config>`

## configuration
* [~/.ssh/config](../blob/master/fhs/root/.ssh/config)

# key

| command | example | comment
| ------- | ------- | -------
| generate ED25519 | `$ ssh-keygen -t ed25519 -C "<COMMENT>" -f "<FILE>"` | ED25519 when backward compatibility is not required.
| generate RSA | `$ ssh-keygen -t rsa -b 4096 -C "<COMMENT>" -f "<FILE>"` | RSA when backward compatibility is required.
| change password | `$ ssh-keygen -p -f ~/<FILE>`
| copy key to server | `$ ssh-copy-id -n -i ~/<FILE> -p <PORT> <USER>@<IP, DOMAIN NAME>`

Ensure permission to all keys stored locally
* `$ chmod 600 <PRIVATE KEY>`
* `$ chmod 600 <PUBLIC KEY>.pub`

# troubleshooting
| test | example
| ---- | -------
| Is SSH server port open? | `$ nc -zv <IP> <PORT>`

| event | error | cause | remedy
| ----- | ----- | ----- | ------
| | `mkdir: cannot create directory '.ssh': Permission denied` | The permission to and/or ownership of the directory to the user account or `.ssh` is restricted or does not belong to the user. | 
| | `sh: .ssh/authorized_keys: Permission denied)` | The permission to and/or ownership of the directory to the user account or `.ssh` is restricted or does not belong to the user. | 
| [copy key to server](#key) | Permission denied (publickey).` | The server prevents `PasswordAuthentication`, which prevents remote login. If a user is to copy their key to their account then they must be able to log in to their account. | 
| [login](#login) | `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!`<br/>`IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!`<br/>`Someone could be eavesdropping on you right now (man-in-the-middle attack)!`<br/>`It is also possible that a host key has just been changed.`<br/>`The fingerprint for the ED25519 key sent by the remote host is`<br/>`SHA256:Fe2o4o0yXau9dSGVv46iQC23B34Bc01113dcvQq32d0.`<br/>`Please contact your system administrator.`<br/>`Add correct host key in ~/.ssh/known_hosts to get rid of this message.`<br/>`Offending ECDSA key in ~/.ssh/known_hosts:4`<br/>`ED25519 host key for [<SERVER IP>]:<PORT> has changed and you have requested strict checking.`<br/>`Host key verification failed.` | | `# ssh-keygen -R [<SERVER IP>]:<PORT>` -> `# Host [<SERVER IP>]:<PORT> found: line 4`<br/>`~/.ssh/known_hosts updated.`<br/>`Original contents retained as ~/.ssh/known_hosts.old`

