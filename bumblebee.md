# troubleshooting
| error | cause | remedy
| ----- | ----- | ------
| If problem detecting correct device resolution. | | In `/etc/bumblebee/xorg.conf.nvidia` `Section "ServerLayout"` -`Option "AutoAddDevices" "false"` +`Option "AutoAddDevices" "true"`
| If problem detecting correct device resolution. | | In `/etc/bumblebee/xorg.conf.nvidia` `Section "Device"` -`UseEDID "false"` +`UseEDID "true"`
| If problem detecting display connected to the NVIDIA GPU. | | In `/etc/bumblebee/xorg.conf.nvidia` `Section "Device"` -`Option "UseDisplayDevices" "none"` +`# Option "UseDisplayDevices" "none"`
| `primus: fatal: failed to load any of the libraries:`<br/>`/usr/lib/nvidia/libGL.so.1: cannot open shared object file: No such file or directory`<br/>`/usr/lib32/nvidia/libGL.so.1: cannot open shared object file: No such file or directory` | | In `/etc/bumblebee/bumblebee.conf`, assign the path to `libGL.so.1` to variable `LibraryPath`, for example, `LibraryPath=/usr/lib/nvidia:/usr/lib32/nvidia`.