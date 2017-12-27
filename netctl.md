# netctl (Network Control)
## profile
* `cp /etc/netctl/examples/<name> /etc/netctl/<name>`
* `nano /etc/netctl/<name>`
* `netctl enable <name>`
* `netctl start <name>`
# gateway
## if more than 1 network device
If two or more `netctl` profiles are attempted to be started for two or more network devices.

| error | cause
| ----- | -----
| `No connection found on interface '[dev]' (timeout)`<br/>`Failed to bring the network up for profile 'name'`<br/>`netctl@[dev].service: Main process exited, code=exited, status=1/FAILURE`<br/>`netctl@[dev].service: Failed with result 'exit-code'.`<br/>`Failed to start A basic static ethernet connection.` | If two or more `netctl` profiles are attempted to be started for two or more network devices.
| `Multiple interfaces match the same shared network: dev1 dev2 ...`<br/>`Multiple interfaces match the same subnet: dev1 dev2 ...` | If two or more `netctl` profiles are attempted to be started for two or more network devices.
| `RTNETLINK answers: File exists (with multiple NICs)` | If two or more `netctl` profiles are attempted to be started for two or more network devices.
| message `Failed to connect ... no route to host ...` attempting to ping results in: `Destination host unreachable` | Conflicting default gateways, that is, two or more default gateways defined in two or more profiles.

### remedy
source [Arch Linux](https://www.archlinux.org/) [netctl](https://wiki.archlinux.org/index.php/netctl) [Troubleshooting](https://wiki.archlinux.org/index.php/netctl#Troubleshooting) [RTNETLINK answers: File exists (with multiple NICs)](https://wiki.archlinux.org/index.php/netctl#RTNETLINK_answers:_File_exists_.28with_multiple_NICs.29)

The remedy for all errors is to order the activation of all network devices in a new systemd service [/etc/systemd/system/netctl.static.service](../blob/master/systemd/system/netctl.static.service).
* For each network device `netctl` profile: comment out "Routes" and "Gateway".
* Ensure that all the `netctl` profiles for the required network devices are "enabled".
* The example [/etc/systemd/system/netctl.static.service](../blob/master/systemd/system/netctl.static.service) `OnFailure` loads [/etc/systemd/system/wan.force.service](../blob/master/systemd/system/wan.force.service).
