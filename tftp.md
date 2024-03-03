# TFTP (Trivial File Transfer Protocol)
## directory
The TFTP directory, for example `/srv/tftp`, is the root path for [DHCPD](dhcpd).

* Permission `chmod -R 644 /srv/tftp`, requires at least `644`.
* Ownership `chown -R nobody:nobody /srv/tftp` or change the user-group, for example [ATFTP](#atftp-advanced-trivial-file-transfer-protocol-server) `--user x --group y`.

| Test | Example
| ---- | -------
| Does the TFTP server accept connections? | `$ nc -zv 192.168.0.101 69`
| Does the TFTP server accept upload? | `$ atftp 192.168.0.101`, `atftp> get test.txt`
| Can the TFTP client download from the server? | `$ atftp 192.168.0.101`, `atftp> get test.txt`

| Error | Cause | Remedy | Comment
| ----- | ----- | ------ | -------
| `GRUB: File not found` | | Change the permission for file to or above `644`.
| `atftpd: failed to setgid to group 99 (nobody).` | | If `--user` and, or `--group` is set then try removing them. | Not confirmed exactly from when but at least from 0.7.2-1 the `--user` and, or `--group` seem to cause the error.
| `atftpd: <File> file not found.` | The file has no "read" permission |

# ATFTP (Advanced Trivial File Transfer Protocol) [server]
A client/server implementation of the TFTP protocol that implements RFC: [1350](https://tools.ietf.org/html/rfc1350), [2090](https://tools.ietf.org/html/rfc2090), [2347](https://tools.ietf.org/html/rfc2347), [2348](https://tools.ietf.org/html/rfc2348), [2349](https://tools.ietf.org/html/rfc2349).
* Provide option `--listen-local` to restrict connections to local network.

Permanently initialize ATFTP on boot `systemctl enable atftpd`.
## [/etc/conf.d/atftpd](../blob/master/fhs/etc/conf.d/atftpd)
