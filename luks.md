# LUKS (Linux Unified Key Setup)

## `cryptsetup`
* Dump header info `$ cryptsetup luksDump <device, file>`.
* Back up header `$ cryptsetup luksHeaderBackup <device, file> --header-backup-file <path>`.

Open LUKS device
* `cryptsetup open --type luks <PATH TO DEVICE> <DEVICE NAME>`
* Old syntax `cryptsetup luksOpen <PATH TO DEVICE> <DEVICE NAME>`
