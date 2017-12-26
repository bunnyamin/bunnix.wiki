# configuration
Default configuration `/etc/mkinitcpio.conf`.

## /usr/lib/initcpio/install
The directory `install` contains `bash scripts` that are to be built.

## /usr/lib/initcpio/hooks
The directory `hooks` contains runtime `bash scripts` that must have a corresponding [build script](#usrlibinitcpioinstall).

# troubleshooting
| examine | example
| ------- | -------
| What is the content of `initramfs-linux.img`? | analyze `$ lsinitcpio -a /boot/initramfs-linux.img`
| What is the content of `initramfs-linux.img`? | extract `$ lsinitcpio -x /boot/initramfs-linux.img`
