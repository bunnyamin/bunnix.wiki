# pulseaudio

## error, problem, troubleshoot

| event | error | cause | consequence | remedy
| ----- | ----- | ----- | ----------- | ------
| `pactl info` | `Connection failure: Connection refused` | Invalid configuration files. | Cannot start pulseaudio. | Remove configuration files in `~/.config/pulse/*`.
| `systemctl start --user pulseaudio` | `... stat('/etc/pulse/default.pa.d'): No such file or directory` | The directory is missing. | No identified consequences. | `mkdir -p /etc/pulse/default.pa.d`

