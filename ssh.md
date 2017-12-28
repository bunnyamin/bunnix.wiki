# SSH (Secure SHell)
# server
## configuration

# client
## login
* `$ ssh -F /<PATH TO ssh_config> -i /<PATH TO PUBLIC KEY> -p <PORT> user@<IP or DOMAIN NAME>`
* `$ ssh <NAME DEFINED IN ~/.ssh/config>`

## configuration

# troubleshooting
| event | error | cause | remedy
| ----- | ----- | ----- | ------
| [login](#login) | `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!`<br/>`IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!`<br/>`Someone could be eavesdropping on you right now (man-in-the-middle attack)!`<br/>`It is also possible that a host key has just been changed.`<br/>`The fingerprint for the ED25519 key sent by the remote host is`<br/>`SHA256:Fe2o4o0yXau9dSGVv46iQC23B34Bc01113dcvQq32d0.`<br/>`Please contact your system administrator.`<br/>`Add correct host key in ~/.ssh/known_hosts to get rid of this message.`<br/>`Offending ECDSA key in ~/.ssh/known_hosts:4`<br/>`ED25519 host key for [<SERVER IP>]:<PORT> has changed and you have requested strict checking.`<br/>`Host key verification failed.` | | `ssh-keygen -R [<SERVER IP>]:<PORT>` -> `# Host [<SERVER IP>]:<PORT> found: line 4`<br/>`~/.ssh/known_hosts updated.`<br/>`Original contents retained as ~/.ssh/known_hosts.old`

