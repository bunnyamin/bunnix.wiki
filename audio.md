# ALSA (Advanced Linux Sound Architecture)
## configuration
* `/etc/modprobe.d/alsa-base.conf`
* `/etc/modprobe.d/snd-hda-intel.conf`
  * Change index order of sound cards `options snd_hda_intel index=1,0`.
* `/etc/asound.conf`, `~/.asoundrc`

# device
| command | example
| ------- | -------
| list sound PCI devices | `$ lspci \| grep -i audio`
| list all soundcards | `$ cat /proc/asound/cards`
| list soundcard codecs | `$ cat /proc/asound/<CARD>/codec* \| grep Codec`
| list programs using sound drivers | `$ fuser -v /dev/snd/*`

# troubleshooting
| error | cause | remedy
| ----- | ----- | ------
| Distortion, crackling reverb echo | The sound driver cannot handle the PulseAudio timer-based scheduling, which allows for better latency management and reduced CPU usage. | Disable timer-based scheduling and enable the classic interrupt-driven approach. In `/etc/pulse/default.pa`, add `tsched=0` to the line where `load-module module-udev-detect`, that is, `load-module module-udev-detect tsched=0` (see answer by [heftig 2011-04-19 10:57:50 to question concerning "PULSEAUDIO Crackling / Distortion"](https://bbs.archlinux.org/viewtopic.php?pid=921029#p921029)).
