# TigerVNC
* [Arch Linux Wiki](https://wiki.archlinux.org/index.php/TigerVNC#Running_vncserver_to_directly_control_the_local_display)

## clone, mirror remote X Window System desktop environment
### remote (server)

`$ /usr/bin/sh -c '/usr/bin/x0vncserver -display :0 -rfbport=5900 -ZlibLevel=9 -ImprovedHextile -PasswordFile ~/.vnc/passwd &'`

* The `x0vncserver` requires a running X Window System session, therefore, start `x0vncserver` after the user is logged in.

### local (client)
`$ vncviewer 192.168.1.1 -AcceptClipboard -SetPrimary -SendClipboard -SendPrimary -FullColor -PreferredEncoding Tight -QualityLevel 9 -DotWhenNoCursor -PasswordFile ~/.vnc/passwd`

* Connect to remote desktop.

## troubleshooting
| event | error | cause | consequence | remedy
| ----- | ----- | ----- | ----------- | ------
| `vncviewer` | `<IP> 5900 (rfb): No route to host` | The IP or port may be unreachable. | | `$ nc -zv <IP> <PORT>` -> `<IP> 5900 (rfb) open`
| `vncviewer` | `X Error of failed request: BadMatch` | The remote desktop is running `wayland` as display manager. | `vncviewer`is disconnected. | Change display manager to `Xorg`.
