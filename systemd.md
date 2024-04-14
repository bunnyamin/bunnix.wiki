# Debug
* https://freedesktop.org/wiki/Software/systemd/Debugging/

Applicable to all services.

* `journalctl -u <SERVICE>`
* `systemd-analyze verify <FILE>` ensure that the service file is valid.

Helpful options:
* `-b0` log from last boot.
* `-e`  show logs from the last entry.
* `-f`  show the most recent entries and monitor output for new ones.

## PID
* `systemctl status dhcpd4` returns `<DATE> <HOSTNAME> <SERVICE>[<PID>]: ...`
* For example, `jan 24 19:34:11 MyServer dhcpd[14852]:  ...`
* Use `_PID` for possible more information on failure `journalctl _PID=14852`

## Enable debugging log level for a service
* `systemctl edit <SERVICE>`
* Add new section `[SERVICE]` and define thereunder `Environment=SYSTEMD_LOG_LEVEL=debug`
* Restart service `systemctl restart <SERVICE>`
* Revert changes  `systemctl revert <SERVICE>`
* `systemctl restart <SERVICE>`

# `localectl`
Control the system locale and keyboard [layout](keyboard#layout) settings.
* `localectl set-x11-keymap <layout>`

# NetworkD
* `systemd-networkd` enables `systemd-networkd-wait-online.service`
* Create configuration files in `/etc/systemd/network/`
* Overview `networkctl list`
* `udevadm test-builtin net_setup_link /sys/class/net/<name of interface to test>`
* Create a [WPA Supplicant](wpa_supplicant) for the wireless device.

| Event | Error | Cause | Remedy
| ----- | ----- | ----- | ------
| Starting Network Configuration | `Network configuration changed, trying to establish connection` | Unknown | Wait until the configuration is done. It is observed to take around 10-20 minutes.
| `networkctl` | Operational status is reported as `degraded` | Invalid configuration |
| Starting Network Configuration | `Could not set hostname: Access denied` | Unknown | Change the hostname manually with `hostnamectl`.

## Change MAC
Create a link configuration that lexically comes before "99". For example, [00-mac-wlv.link](../blob/master/fhs/etc/systemd/network/00-mac-wlv.link).

Example, match virtual devices.
* Could not use `MACAddress` because "MAC address on the device already set by userspace.".
* The `#PermanentMACAddress` matches the physical device, and from it all derived virtual interfaces.

## Virtual Network Device
* [Wireless example](../blob/master/fhs/etc/systemd/network/03-wlv0.netdev)

| Event | Error | Cause | Remedy
| ----- | ----- | ----- | ------
| Initialization | `<interface>: Could not bring up interface: Name not unique on network` | The interface MAC address is not unique. | Assign a new MAC address to interface.
| Initialization | `WLAN interface exists, using existing without changing its parameters.` | The interface MAC address is not unique. | Assign a new MAC address to interface.

## Network interface
* [Dynamic example #1](../blob/master/fhs/etc/systemd/network/10-interface-dynamic.network)
* [Dynamic example #2](../blob/master/fhs/etc/systemd/network/30-ap.network)
* [Static example](../blob/master/fhs/etc/systemd/network/20-interface-static.network)

## WPA Supplicant
Create a configuration
* `/etc/wpa_supplicant/wpa_supplicant-wlp0s0.conf`
* `/etc/wpa_supplicant/wpa_supplicant-nl80211-wlp0s0.conf`
* `wpa_supplicant-<interface>.conf`

* `/etc/systemd/network/10-wlp0s0.network`
* `systemctl enable --now wpa_supplicant@wlp0s0.service`
* `systemctl enable --now wpa_supplicant-nl80211@wlp0s0.service`

| Event | Error | Cause | Remedy
| ----- | ----- | ----- | ------
| `systemctl start ...` | `sys-subsystem-net-devices-wlp0s0.device: Job sys-subsystem-net-devices-wlp0s0.device/start timed out.`<br/>`Timed out waiting for device /sys/subsystem/net/devices/wlp0s0.`<br/>`Dependency failed for WPA supplicant daemon (interface-specific version).`<br/>`wpa_supplicant@wlp0s0.conf.service: Job wpa_supplicant@wlp0s0.conf.service/start failed with result 'dependency'.`<br/>`sys-subsystem-net-devices-wlp0s0.device: Job sys-subsystem-net-devices-wlp0s0.device/start failed with result 'timeout'` | Followed [answer](https://bbs.archlinux.org/viewtopic.php?pid=1393759#p1393759) by WonderWoofy to question [Managing WPA wireless with systemd-networkd ?](https://bbs.archlinux.org/viewtopic.php?id=178625) on Arch Linux forums. The instruction `# systemctl enable wpa_supplicant@wlan0.conf` seemed to have caused the problem; the `.conf` part. | Remove `.conf`. That is, the name of the service has to be `# systemctl enable wpa_supplicant@wlp0s0.service`.
| `systemctl start ...` | `wpa_supplicant[14261]: nl80211: kernel reports: Match already configured` | |

# ResolveD

| Even | Error | Cause | Remedy
| ---- | ----- | ----- | ------
| `systemctl start resolvconf-pull-resolved` | `start-limit-hit` | Unknown | Edit the service file: `After=network-online.target`

# TimesyncD

# `timedatectl`
Display current system time.
* `# timedatectl status`

Enable automatic NTP synchronization.
* `# timedatectl set-ntp true`

Force NTP synchronization.
* `# systemctl restart systemd-timesyncd`

# Error, problem, troubleshooting

| Error | Cause | Remedy
| ----- | ----- | ------
| `[FAILED] Failed to start Network Time Synchronization.` | | Update [timedatectl](#timedatectl) system time.

# Unit
* `/etc/system/system/<unit>`

## Auto-mount
### [fstab](../blob/master/fhs/etc/fstab)
When inserting the device, auto-mount it. When removing the device, auto-unmount it.

The distinct behaviour from [unit.mount, unit.automount](#unitmount-unitautomount) is important. If attempting to access the mount point when the device is not mounted, the program accessing the mount point as is, for example, an empty directory.

### `unit.mount`, `unit.automount`
Whether the device is inserted or not, when accessing the device, attempt to mount it. If the device is not inserted then the program attempting to access the device may return with error.

The distinct behaviour from [Fstab](#fstab) is important. If attempting to access the mount point when the device is not mounted, the program accessing the mount point will not find any valid storage, that is, not even an empty mount point.
