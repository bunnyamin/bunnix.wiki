
## ArchLinux
* https://wiki.archlinux.org/title/Bluetooth_headset

Required packages:
* `bluez`
* `bluez-utils`
* `pulseaudio-alsa`
* `pulseaudio-bluetooth`

## `bluetoothctl`

Add and trust device:
1. `power on` controller
2. Set `agent on` and `default-agent`
3. To find devices `scan on`
4. `pair aa:bb:cc:dd:ee:ff`
   * List paired-devices `pair`
   * To delete a paired device `remove aa:bb:cc:dd:ee:ff`
5. `trust aa:bb:cc:dd:ee:ff` to enable automatically re-connect
   * `untrust aa:bb:cc:dd:ee:ff`
6. Edit `/etc/pulse/default.pa`
   Add `### Automatically switch to newly-connected devices`
   Add `load-module module-switch-on-connect`
7. `scan off`

## Error, problem, troubleshoot

| Event | Error | Cause | Consequence | Remedy
| ----- | ----- | ----- | ----------- | ------
| Connect device | `Failed to connect: org.bluez.Error.NotReady br-connection-adapter-not-powered` | Controller is not powered on. | `power on`
| Connect device | `Failed to connect: org.bluez.Error.Failed br-connection-profile-unavailable` | Pulseaudio is not started. | `systemctl start --user pulseaudio`
| Connect device | `Failed to connect: org.bluez.Error.Failed br-connection-unknown` | unknown | Cannot connect to device | Remove device, and pair it again.


