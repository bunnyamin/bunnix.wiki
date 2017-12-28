Errors that for the moment cannot be categorized to a specific article.

| error | cause | consequence | remedy
| ----- | ----- | ----------- | ------
| `Cannot switch tty (ctrl+alt+f[1-6])` | | | Ensure user `root` has permission `755` on root `/`.
| `Nov 11 00:48:31 <hostname> kernel: EXT4-fs (sdc4): Delayed block allocation failed for inode 47189317 at logical offset 1132 with max blocks 4 with error 121`<br/>`Nov 11 00:48:31 <hostname> kernel: EXT4-fs (sdc4): This should not happen!! Data will be lost` | | "This message means that data in memory will not be written to disk; we do not consider that grave unless the failure is silent." [Ben Hutchings, email reply to Gilberto Segundo (Sat, 02 Oct 2010 00:05:32 +0100)](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=597226#20) | The corrupted `inode` is each time `/var/log/journal/fcf64750dde34b52afe85358b303af52/system.journal` and `smartctl` (Extended/long test) reports no errors: `find / -inum <INODE> -print` and delete file.
| `org.freedesktop.DBus.Error.ServiceUnknown` | | | Ensure user `root` has permission `755` on root `/`.
| `sudo: can't open /etc/sudoers: Permission denied sudo: no valid sudoers sources found, quitting` | | | Ensure user `root` has permission `755` on root `/`.
| `The name org.kde.kuiserver was not provided by any .service files` | | | Ensure user `root` has permission `755` on root `/`.
