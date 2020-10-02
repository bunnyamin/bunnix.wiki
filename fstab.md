# File Systems Table

fstab options: SSD1

list all mounted points `cat /proc/mounts`, `findmnt -A`

generate fstab to stdout
`genfstab -U <root> | cat`

generate fstab to stdout
`genfstab -U <root> >> /etc/fstab`

If the genstab is created in the system then strange entries are added, for example,
`
# resolveconf
resolve.conf /etc/resolveconf ...
`
`
# tracefs
tracefs /sys/kernel/tracing  tracefs  rw,nosuid,nodev,noexec 0 0
`

