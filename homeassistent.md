# Overview

1. Download the Home assistant OS image
   * [Install Home Assistant Operating System](https://www.home-assistant.io/installation/linux)
2. Create a [qemu](qemu) VM for the OS image
3. Start the VM
4. Access `http://localhost:8123/`
5. Setup the [Zwave USB Controller](#zwave-usb-controller)
6. Add the device controller to Home assistant
   * In the Home assistent OS: "Settings" > "Devices & Services" > "Add integration" > Select "Z-wave"
7. [Add device](https://www.home-assistant.io/integrations/zwave_js/)
   * In the Home assistant OS: "Settings" > "Devices & Services" > "Add integration" > "Add Z-wave device"

# Hardware
## Zwave USB Controller
### Add necessary permission
If the user is not root:
1. Create a group `groupadd zwave`, or reuse an existing group.
2. Change the group for `/dev/ttyACM0` to `chgrp zwave /dev/ttyACM0`.
3. Change the permission for `/dev/ttyACM0` to `chmod g+rw /dev/ttyACM0`.
4. Add the intended user for the VM to group `usermod -aG zwave user`.
5. If everything works, and the changes are intended to be permanent, create
   `/etc/udev/rules.d/97-ttyacm.rules`:

       KERNEL=="ttyACM[0-9]", GROUP="zwave", MODE="620"

   Enable changes `udevadm trigger --type=devices --sysname-match=ttyACM[0-9]` # Note tested!

### Qemu
Two parameters are required to pass through the "serial character device", also
called TTY (teleprinter, teletype, teletypewriter), from the host to the guest:
* First define the "back end": `-chardev serial,path=/dev/ttyACM0,id=acm`, or
  with a more persistent path `chardev serial,path=/dev/serial/by-id/usb-0000_0000-if00,id=acm`
* Then define the "front end": `-usb -device usb-serial,chardev=acm`

Note that the parameter "serial" is the new term for "tty" which is deprecated.
For example,
* `-chardev tty,...` yields `The alias 'tty' is deprecated, use 'serial' instead`.

# Home assistant shell
* `login` to leave the "HA" CLI and enter into the Linux CLI.
* `exit` to leave the Linux CLI and reenter into the HA CLI.

# SSH
* [Home Assistant and SSH](https://www.home-assistant.io/blog/2017/11/02/secure-shell-tunnel/)
* [Home Assistant Add-on: SSH server](https://github.com/home-assistant/addons/tree/master/ssh)

Shutdown Home assistant OS
* `ssh -x root@127.0.0.1 -p 9999 -i ~/.ssh/prv/root\@homeassistant 'source /etc/profile.d/homeassistant.sh && ha host shutdown'`
  "The command line ha needs a token to work. To have the environment variable SUPERVISOR_TOKEN you need to call a script to set this variable."
  [Answer](https://community.home-assistant.io/t/error-when-trying-to-run-ha-snapshots-new-over-ssh/297808/4)
  by xen to question [Error when trying to run “ha snapshots new” over ssh](https://community.home-assistant.io/t/error-when-trying-to-run-ha-snapshots-new-over-ssh/297808).

## Qemu
* Forward a host port to a guest port:
  `qemu-system-x86_64 ... -nic user,hostfwd=tcp::<HOST PORT>9999-:<GUEST PORT>22`
* Login to the guest from the host local network:
  `ssh -vx root@127.0.0.1 -p 9999` or `ssh -vx root@localhost -p 9999`

# SystemD
## Qemu
* [Starting QEMU virtual machines on boot](https://wiki.archlinux.org/title/QEMU#Starting_QEMU_virtual_machines_on_boot)
* [Answer](https://unix.stackexchange.com/a/572855/212827) by Oxyd to question [How to I gracefully shutdown my kvm virtual machines when shutting down the host?](https://unix.stackexchange.com/questions/572840/how-to-i-gracefully-shutdown-my-kvm-virtual-machines-when-shutting-down-the-host)
/obj/by/library/bunnix/fhs/etc/

For example,
* the SystemD [qemu@.service](../blob/master/fhs/etc/systemd/system/qemu@.service),
* the Qemu daemon for [homeassistant](../blob/master/fhs/etc/conf.d/qemu.d/homeassistant)

# Error, problem, troubleshooting

| Error | Event | Consequence | Cause | Remedy
| ----- | ----- | ----------- | ----- | ------
| `'AddonManager.install' blocked from execution, no host internet connection ` | Trying to install add-on | | `host_internet: false` | [Degbug connection issues](#degbug-connection-issues)

## Debug connection issues
In the HA command line:
* Leave the HS shell: `login`
* Ping IP and domains to test connection. For example, `ping 1.1.1.1` and `ping example.org`.
* NSlookup `nslookup example.org`

If all the tests fail, ensure that there are no firewall rules preventing access to and from the HTTP and HTTPS port.
If the name lookup fails, then it could indicate a problem with the DNS.



