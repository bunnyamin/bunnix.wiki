
# localectl
Control the system locale and keyboard [layout](keyboard#layout) settings.
* `localectl set-x11-keymap <layout>`

# timedatectl
Display current system time.
* `# timedatectl status`

Update system time.
* `# timedatectl set-ntp true`

# troubleshooting
* https://freedesktop.org/wiki/Software/systemd/Debugging/

# unit
* `/etc/system/system/<unit>`
## automount
### [fstab](../blob/master/fstab)
When inserting the device, automount it. When removing the device, auto-unmount it.

The distinct behaviour from [unit.mount, unit.automount](#unit.mount,-unit.automount) is important. If attempting to access the mount point when the device is not mounted, the program accesses the mount point as is, for example, an empty directory.

### [unit.mount, unit.automount](../blob/master/systemd/system)
Whether the device is inserted or not, when accessing the device, attempt to mount it. If the device is not inserted then the program attempting to access the device may return with error.

The distinct behaviour from [fstab](#fstab) is important. If attempting to access the mount point when the device is not mounted, the program accesses the mount point will not find any valid storage, that is, not even an empty mount point.
