
# localectl
Control the system locale and keyboard [layout](keyboard#layout) settings.
* `localectl set-x11-keymap <layout>`

# timedatectl
Display current system time.
* `# timedatectl status`

Enable automatic NTP synchronization.
* `# timedatectl set-ntp true`

Force NTP synchronization.
* `# systemctl restart systemd-timesyncd`

# troubleshooting
* https://freedesktop.org/wiki/Software/systemd/Debugging/

| error | remedy
| ----- | ------
| `[FAILED] Failed to start Network Time Synchronization.` | Update [timedatectl](#timedatectl) system time.

# unit
* `/etc/system/system/<unit>`
## automount
### [fstab](../blob/master/fhs/etc/fstab)
When inserting the device, automount it. When removing the device, auto-unmount it.

The distinct behaviour from [unit.mount, unit.automount](#unitmount-unitautomount) is important. If attempting to access the mount point when the device is not mounted, the program accessing the mount point as is, for example, an empty directory.

### [unit.mount](../blob/master/fhs/etc/systemd/system/mnt-storage.mount), [unit.automount](../blob/master/fhs/etc/systemd/system/mnt-storage.automount)
Whether the device is inserted or not, when accessing the device, attempt to mount it. If the device is not inserted then the program attempting to access the device may return with error.

The distinct behaviour from [fstab](#fstab) is important. If attempting to access the mount point when the device is not mounted, the program accessing the mount point will not find any valid storage, that is, not even an empty mount point.
