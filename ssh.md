
# Server
## Configuration
* [/etc/ssh/sshd_config](../blob/master/fhs/etc/ssh/sshd_config)
* `sshd -t` "Test mode. Only check the validity of the configuration file and
   sanity of the keys.  This is useful for updating SSHD reliably as
   configuration options may change.".

### Connection
Keep connection alive; prevent freezing.

    # On server `/etc/ssh/sshd_config`
    TCPKeepAlive yes
    ClientAliveInterval 60
    ClientAliveCountMax 1000

    # On client `~/.ssh/ssh_config`
    Host *
      ServerAliveInterval 100

### `systemd`
* ~~`/lib/systemd/system/sshd.service`~~

The`systemctl enable sshd.socket` only invokes [SSH](ssh) when a connection is
attempted to be established. As described in [Arch Linux Wiki article on SSH](https://wiki.archlinux.org/index.php/OpenSSH#Daemon_management)
> OpenSSH 8.0p1-3 has removed support for the [/systemd/system/sshd.socket](../blob/master/fhs/etc/systemd/system/sshd.socket) due to it being susceptible to denial of service.

| Event | Error | Cause | Remedy
| ----- | ----- | ----- | ------
| SSHD daemon | Bind to port <PORT> on <IP> failed: Cannot assign requested address. | The IP address is not available. | Wait for the network to assign an IP or allow non-local addresses. [Answer](https://unix.stackexchange.com/a/442199/212827) by phemmer to question [sshd failed due to network not yet available](https://unix.stackexchange.com/questions/442181/sshd-failed-due-to-network-not-yet-available).

For example, in `sshd.service` change `After=network.target` to `After=network-online.target`.

# Client

## Server public key and fingerprint
* Retrieve the server fingerprint from the public key (OpenSSH >= 7.2) `ssh-keyscan -p <PORT> <SERVER> | ssh-keygen -lf -`.
* Retrieve the server public key `ssh-keyscan -p <PORT> <SERVER>`.
* Add the server public key to known hosts `~/.ssh/known_hosts`.
  * If `HashKnownHosts yes` then re-hash the known hosts `ssh-keygen -Hf ~/.ssh/known_hosts`.

* `$ chmod 700 ~/.ssh/`
* `$ chmod 400 ~/.ssh/authorized_hosts `

## Login
* `$ ssh -F /<PATH TO ssh_config> -i /<PATH TO PRIVATE KEY> -p <PORT> <USER>@<IP, DOMAIN NAME>`
* `$ ssh <NAME DEFINED IN ~/.ssh/config>`

## Configuration
* [~/.ssh/config](../blob/master/fhs/root/.ssh/config)

* `HashKnownHosts no`
* `StrictHostKeyChecking yes`

## Server

* Add the user public key to `$ ~/.ssh/authorized_keys` for user's account on server. For example, `ssh-ed25519 <PUBLIC KEY> <COMMENT>`.
* Generate host keys for each algorithm that does not already exist `ssh-keygen -A`. If one or more key types already exist, and is to be updated, remove them and then re-generate new keys.

## Key

* [SSH keys](https://wiki.archlinux.org/index.php/SSH_keys)

| Command | Example | Comment
| ------- | ------- | -------
| Generate ED25519 | `$ ssh-keygen -t ed25519 -C "<COMMENT>" -f "<FILE>"` | ED25519 when backward compatibility is not required.
| Generate RSA | `$ ssh-keygen -t rsa -b 4096 -C "<COMMENT>" -f "<FILE>"` | RSA when backward compatibility is required.
| Change password | `$ ssh-keygen -p -f ~/<FILE>`
| Copy key to server | `$ ssh-copy-id -n -i ~/<FILE> -p <PORT> <USER>@<IP, DOMAIN NAME>`.
| Output public key from private key | Read a private OpenSSH format file and print an OpenSSH public key to stdout `ssh-keygen -y -f ~/.ssh/id_rsa > ~/.ssh/id_rsa.pub`.

Ensure permission is read-only to all keys stored locally:
* `$ chmod 400 <PRIVATE KEY>`
* `$ chmod 400 <PUBLIC KEY>.pub`

The keys could be `read` and `write` (`6`), but removed `write` in order to prevent accidentally overwriting.

* Change password of a key `$ ssh-keygen` or `$ ssh-keygen -p [-P old_passphrase] [-N new_passphrase] [-f keyfile]`.

# Mount as filesystem
```
sshfs -p <PORT>          \
  -F ~/.ssh/ssh_config   \
  -o debug               \
  -o IdentityFile=~/.ssh/private.key \
  -o UserKnownHostsFile=~/.ssh/known_hosts \
  user@192.168.1.101:/   \
  /mnt/
```

Unmount:
* `fusermount -u /mnt/`

# Debug
| test | example
| ---- | -------
| Is SSH server port open? | `$ nc -zv <IP> <PORT>`

# Error, problem, troubleshooting
| Event | Error | Cause | Remedy
| ----- | ----- | ----- | ------
| Boot | Bind to port <PORT> on <IP> failed: Cannot assign requested address. | The SSHD cannot assign the `ListenAddress` because the network reouting is not set up. | Remove the `ListenAddress` or set up network routing.
| | `mkdir: cannot create directory '.ssh': Permission denied` | The permission to and/or ownership of the directory to the user account or `.ssh` is restricted or does not belong to the user. | 
| | `sh: .ssh/authorized_keys: Permission denied)` | The permission to and/or ownership of the directory to the user account or `.ssh` is restricted or does not belong to the user. | 
| [copy key to server](#key) | Permission denied (publickey).` | The server prevents `PasswordAuthentication`, which prevents remote login. If a user is to copy their key to their account then they must be able to log in to their account. | 
| [login](#login) | `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!`<br/>`IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!`<br/>`Someone could be eavesdropping on you right now (man-in-the-middle attack)!`<br/>`It is also possible that a host key has just been changed.`<br/>`The fingerprint for the ED25519 key sent by the remote host is`<br/>`SHA256:abcdef0123456789abcdef0123456789abcdef01234.`<br/>`Please contact your system administrator.`<br/>`Add correct host key in ~/.ssh/known_hosts to get rid of this message.`<br/>`Offending ECDSA key in ~/.ssh/known_hosts:4`<br/>`ED25519 host key for [<SERVER IP>]:<PORT> has changed and you have requested strict checking.`<br/>`Host key verification failed.` | | `# ssh-keygen -R [<SERVER IP>]:<PORT>` -> `# Host [<SERVER IP>]:<PORT> found: line 4`<br/>`~/.ssh/known_hosts updated.`<br/>`Original contents retained as ~/.ssh/known_hosts.old`
| [login](#login) | `Agent admitted failure to sign using the key.<br/>debug1: No more authentication methods to try.</br/>Permission denied (publickey).` | | `ssh -T <~/.ssh/config name, alias>`, and make sure the `IdentityFile` path to the public key is correct.
| [login](#login) | `No route to host.` | `The server is down`. For example, sleeping. | Restart the server.

