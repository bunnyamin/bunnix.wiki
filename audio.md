# Audio

## Device
| command | example
| ------- | -------
| list sound PCI devices | `$ lspci \| grep -i audio`
| list all soundcards | `$ cat /proc/asound/cards`
| list soundcard codecs | `$ cat /proc/asound/<CARD>/codec* \| grep Codec`
| list programs using sound drivers | `$ fuser -v /dev/snd/*`

## ALSA (Advanced Linux Sound Architecture)
### Configuration
* `/etc/modprobe.d/alsa-base.conf`
* `/etc/modprobe.d/snd-hda-intel.conf`
  * Change index order of sound cards `options snd_hda_intel index=1,0`.
* `/etc/asound.conf`, `~/.asoundrc`

### Debug
Verfiy playback from device.
* `# aplay -192.168.2.101l`

      **** List of PLAYBACK Hardware Devices ****
      card 0: PCH [HDA Intel PCH], device 0: ALC887-VD Analog [ALC887-VD Analog]
        Subdevices: 1/1
        Subdevice #0: subdevice #0
      card 0: PCH [HDA Intel PCH], device 3: HDMI 0 [HDMI 0]
        Subdevices: 1/1
        Subdevice #0: subdevice #0
      card 0: PCH [HDA Intel PCH], device 7: HDMI 1 [HDMI 1]
        Subdevices: 1/1
        Subdevice #0: subdevice #0
      card 0: PCH [HDA Intel PCH], device 8: HDMI 2 [HDMI 2]
        Subdevices: 1/1
        Subdevice #0: subdevice #0
      card 0: PCH [HDA Intel PCH], device 9: HDMI 3 [HDMI 3]
        Subdevices: 1/1
        Subdevice #0: subdevice #0

* `aplay -D plughw:<CARD>,<DEVICE> /usr/share/sounds/alsa/Noise.wav`

# Pulseaudio

* [The Perfect Setup](https://www.freedesktop.org/wiki/Software/PulseAudio/Documentation/User/PerfectSetup/)

## Configuration
* `~/.config/pulse/`
* `/etc/pulse/`

## Remote

* Ensure that the RTP module is installed for Pulseaudio on server and client.
* On server, copy `/etc/pulse/default.pa` to `~/.config/pulse/` from where to stream audio.
* Add `load-module module-native-protocol-tcp auth-ip-acl=127.0.0.1;192.168.0.0/16` in `~/.config/pulse/default.pa`.
  * Use `auth-anonymous=true` to allow access from everywhere.
  * If neither authorization method is assigned then pulseaudio defaults to the use of `~/.config/pulse/cookie`, which must be the same on clients and server.
  * Pulseaudio is automatically started through the `pulseaudio.socket`, control using `systemctl --user status pulseaudio`.
* Verify that Pulseaudio is listining `ss -ltupn`.
* On client, copy `/etc/pulse/client.conf` to `~/.config/pulse/` from where to connect to server.
* Uncomment and assign server IP or hostname `default-server = <SERVER:PORT>192.168.2.101:4999`.
* Query connection with `pactl info`.

* Qemu: forward port <HOST PORT> to <VM PORT>
* Open <HOST PORT> in firewall
* Clinet: point to <HOST IP>, e.g. 192.168.2.101:<HOST PORT>

## Debug

* `pacmd list-cards`
* `pacmd list-sinks`
* `pactl -s <SERVER IP>:<SERVER PORT> info`

# Debug

| error | cause | remedy
| ----- | ----- | ------
| Distortion, crackling reverb echo | The sound driver cannot handle the PulseAudio timer-based scheduling, which allows for better latency management and reduced CPU usage. | Disable timer-based scheduling and enable the classic interrupt-driven approach. In `/etc/pulse/default.pa`, add `tsched=0` to the line where `load-module module-udev-detect`, that is, `load-module module-udev-detect tsched=0` (see answer by [heftig 2011-04-19 10:57:50 to question concerning "PULSEAUDIO Crackling / Distortion"](https://bbs.archlinux.org/viewtopic.php?pid=921029#p921029)).


