# Configuration

* If a network is hidden and the interface has to automatically connect to it
  then the section `network` must have `scan_ssid=1`.

## Gotcha
Observed in `Zsh`. If password contains `\x` or `$x` then `wpa_passphrase` will interpret `\x` as escaped and `$x` as a variable and print its value. Escape all special characters, that is, `\\x` and \$x`.

# CLI

`wpa_supplicant -B -D nl80211,wext -i <device> -c <(wpa_passphrase "SSID" "key")`
* `-B` run daemon in the background
* `-D` driver name (can be multiple drivers: nl80211,wext)
* `-i` interface name
* `-c` configuration file

| Error | Cause | Remedy
| ----- | ----- | ------
| `Failed to connect to non-global ctrl_ifname: wlp0s0 error: No such file or directory` | | Add `ctrl_interface=/var/run/wpa_supplicant` in the beginning of the [/etc/wpa_supplicant/default.conf](../blob/master/fhs/etc/wpa_supplicant/default.conf).

# SystemD

* `systemctl enable wpa_supplicant@wlp0s0.service`

| Event | Error | Cause | Remedy
| ----- | ----- | ----- | ------
| `systemctl start ...` | `sys-subsystem-net-devices-wlp0s0.device: Job sys-subsystem-net-devices-wlp0s0.device/start timed out.`<br/>`Timed out waiting for device /sys/subsystem/net/devices/wlp0s0.`<br/>`Dependency failed for WPA supplicant daemon (interface-specific version).`<br/>`wpa_supplicant@wlp0s0.conf.service: Job wpa_supplicant@wlp0s0.conf.service/start failed with result 'dependency'.`<br/>`sys-subsystem-net-devices-wlp0s0.device: Job sys-subsystem-net-devices-wlp0s0.device/start failed with result 'timeout'` | Followed [answer](https://bbs.archlinux.org/viewtopic.php?pid=1393759#p1393759) by WonderWoofy to question [Managing WPA wireless with systemd-networkd ?](https://bbs.archlinux.org/viewtopic.php?id=178625) on Arch Linux forums. The instruction `# systemctl enable wpa_supplicant@wlan0.conf` seemed to have caused the problem; the `.conf` part. | Remove `.conf`. That is, the name of the service has to be `# systemctl enable wpa_supplicant@wlp0s0.service`.
| `systemctl start ...` | `wpa_supplicant[14261]: nl80211: kernel reports: Match already configured` | |

