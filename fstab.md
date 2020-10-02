# File Systems Table

fstab options: SSD1

list all mounted points `cat /proc/mounts`, `findmnt -A`

generate fstab to stdout: 
`genfstab -U <root> | cat`

generate fstab: 
`genfstab -U <root> >> /etc/fstab`

If the genstab is created in the system then strange entries are added, for example,
`# resolveconf \n resolve.conf /etc/resolveconf ...`

`# tracefs \n tracefs /sys/kernel/tracing  tracefs  rw,nosuid,nodev,noexec 0 0`

