# boot
| command | example | comment
| ------- | ------- | -------
| `dmesg` | `$ dmesg` -> `[    0.000000] Linux version 4.17.4-1-ARCH (builduser@heftig-469) (gcc version 8.1.1 20180531 (GCC)) #1 SMP PREEMPT Tue Jul 3 15:45:09 UTC 2018 ...`
| `last <user>` | `$ last reboot` -> `reboot   system boot  4.17.4-1-ARCH    Sat Sep  1 07:39 - 02:42  (19:03) ...` | The user `reboot` is a pseudo user that logs in each time the system is rebooted.
| `uptime` | `$ uptime` -> ` 23:44:49 up 12:08,  1 user,  load average: 2.63, 1.86, 2.06`
