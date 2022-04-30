# GDM
# Case (2020-2022) cannot login with X11

Tried:
* Installed `pacman -S gnome-keyring`
* `/etc/gdm/custom.conf` and `WaylandEnable=false`
* `gsettings set org.gnome.SessionManager auto-save-session false`
* `mv .Xauthority .Xauthority.bkup`
* `mv /home/user/.config/dconf/user /home/user/.config/dconf/user.bkup`

The problem seemed to be related to the [X11](x11) VNC module.


