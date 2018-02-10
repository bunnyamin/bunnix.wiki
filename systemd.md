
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
### [fstab](../blob/master/fstab.md)
When inserting the device, automount it. When removing the device, auto-unmount it.
### [unit.mount, unit.automount](../blob/master/systemd/system)
Whether the device is inserted or not, when accessing the device, attempt to mount it. If the device is not inserted then the program attempting to access the device may return on error.
