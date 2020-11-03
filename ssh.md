# SSH (Secure SHell)
# Server
## Configuration
* [/etc/ssh/sshd_config](../blob/master/fhs/etc/ssh/sshd_config)
### `systemd`
* ~~`/lib/systemd/system/sshd.service`~~

>As described in [Arch Linux Wiki article on SSH](https://wiki.archlinux.org/index.php/OpenSSH#Daemon_management), OpenSSH 8.0p1-3 has removed support for the [/systemd/system/sshd.socket](../blob/master/fhs/etc/systemd/system/sshd.socket) due to it being susceptible to denial of service.

# Client

## Server public key and fingerprint
* Retrieve the server fingerprint from the public key (OpenSSH >= 7.2) `ssh-keyscan -p <PORT> <SERVER> | ssh-keygen -lf -`.
* Retrieve the server public key `ssh-keyscan -p <PORT> <SERVER>`.
* Add the server public key to known hosts `~/.ssh/known_hosts`.
  * If `HashKnownHosts yes` then re-hash the known hosts `ssh-keygen -Hf ~/.ssh/known_hosts`.

Ensure remote permissions:
* `$ chmod 700 ~/.ssh/`
* `$ chmod 400 ~/.ssh/authorized_hosts `

## Login
* `$ ssh -F /<PATH TO ssh_config> -i /<PATH TO PRIVATE KEY> -p <PORT> <USER>@<IP, DOMAIN NAME>`
* `$ ssh <NAME DEFINED IN ~/.ssh/config>`

## Configuration
* [~/.ssh/config](../blob/master/fhs/root/.ssh/config)

* `HashKnownHosts no`
* `StrictHostKeyChecking yes`

# Key

| command | example | comment
| ------- | ------- | -------
| generate ED25519 | `$ ssh-keygen -t ed25519 -C "<COMMENT>" -f "<FILE>"` | ED25519 when backward compatibility is not required.
| generate RSA | `$ ssh-keygen -t rsa -b 4096 -C "<COMMENT>" -f "<FILE>"` | RSA when backward compatibility is required.
| change password | `$ ssh-keygen -p -f ~/<FILE>`
| copy key to server | `$ ssh-copy-id -n -i ~/<FILE> -p <PORT> <USER>@<IP, DOMAIN NAME>`
| copy key to server (manually) | Generate the public key `ssh-keygen -y -f ~/.ssh/id_rsa > ~/.ssh/id_rsa.pub` and add it to the `$ ~/.ssh/authorized_keys` on the server.

Ensure permission is read-only to all keys stored locally:
* `$ chmod 400 <PRIVATE KEY>`
* `$ chmod 400 <PUBLIC KEY>.pub`

The keys could be `read` and `write` (`6`), but removed `write` in order to prevent accidentally overwriting.

# Debug
| test | example
| ---- | -------
| Is SSH server port open? | `$ nc -zv <IP> <PORT>`

| event | error | cause | remedy
| ----- | ----- | ----- | ------
| | `mkdir: cannot create directory '.ssh': Permission denied` | The permission to and/or ownership of the directory to the user account or `.ssh` is restricted or does not belong to the user. | 
| | `sh: .ssh/authorized_keys: Permission denied)` | The permission to and/or ownership of the directory to the user account or `.ssh` is restricted or does not belong to the user. | 
| [copy key to server](#key) | Permission denied (publickey).` | The server prevents `PasswordAuthentication`, which prevents remote login. If a user is to copy their key to their account then they must be able to log in to their account. | 
| [login](#login) | `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!`<br/>`IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!`<br/>`Someone could be eavesdropping on you right now (man-in-the-middle attack)!`<br/>`It is also possible that a host key has just been changed.`<br/>`The fingerprint for the ED25519 key sent by the remote host is`<br/>`SHA256:abcdef0123456789abcdef0123456789abcdef01234.`<br/>`Please contact your system administrator.`<br/>`Add correct host key in ~/.ssh/known_hosts to get rid of this message.`<br/>`Offending ECDSA key in ~/.ssh/known_hosts:4`<br/>`ED25519 host key for [<SERVER IP>]:<PORT> has changed and you have requested strict checking.`<br/>`Host key verification failed.` | | `# ssh-keygen -R [<SERVER IP>]:<PORT>` -> `# Host [<SERVER IP>]:<PORT> found: line 4`<br/>`~/.ssh/known_hosts updated.`<br/>`Original contents retained as ~/.ssh/known_hosts.old`
| [login](#login) | `Agent admitted failure to sign using the key.<br/>debug1: No more authentication methods to try.</br/>Permission denied (publickey).` | | `ssh -T <~/.ssh/config name, alias>`, and make sure the `IdentityFile` path to the public key is correct.
| [login](#login) | `No route to host.` | `The server is down`, e.g. sleeping. | Restart the server.

