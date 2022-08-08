SSD (Solid State Drive)

# Flash
| Configure | Configuration
| -------- | ------------
| `BIOS` | Set `AHCI` for `SATA` instead of, for example, `IDE`.
| `filesystem` | `ext4`
| [/etc/fstab](../blob/master/fhs/etc/fstab) | Change `noatime` instead of `relatime`, add `discard` (discard is not supported by `FAT32` and `ext2`).
| [/etc/lvm/lvm.conf](../blob/master/fhs/etc/lvm.conf) | Change the value `issue_discards=1`.
| Kernel parameter `luks.options=discard` | Verify after boot `# fstrim /` -> `0` on success and `fstrim: /: the discard operation is not supported` on failure.

