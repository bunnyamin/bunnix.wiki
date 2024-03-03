# SANE (Scanner Access Now Easy)
| Distribution | Package
| ------------ | -------
| Arch Linux | [sane](https://www.archlinux.org/packages/extra/x86_64/sane/)
| Arch Linux | [xsane-gimp](https://www.archlinux.org/packages/extra/x86_64/xsane-gimp/)

## SystemD
* `systemctl start saned.socket`

## Source
* [SANE project](http://www.sane-project.org/)
* Arch Linux Wiki [SANE](https://wiki.archlinux.org/index.php/SANE)
* Arch Linux Wiki [SANE/Scanner-specific problems](https://wiki.archlinux.org/index.php/SANE/Scanner-specific_problems)

# Configure scanner
| Command | Example | Comment
| ------- | ------- | -------
| List devices | `scanimage -L` -> ``device `xerox_mfp:tcp 192.168.0.109' is a Samsung C460 Series multi-function peripheral``
| List device options | `scanimage -A` -> ``All options specific to device `xerox_mfp:tcp 192.168.0.109': ... ``

## `/etc/sane.d/dll.conf`
Determine `backend` support for hardware model: [SANE: Supported Devices](http://www.sane-project.org/sane-mfgs.html).
* For example, the `backend` for `CanoScan LiDE 100` is `genesys`.
* Ensure that the `backend` is present, and not commented out, in `/etc/sane.d/dll.conf`.

If support for scanner over network is required, ensure that the `backend` for `net` is present and not commented out.
## `/etc/sane.d/<backend>.conf`
Add the scanner IP address in the `backend` configuration file.

| Device | Protocol
| ------ | --------
| Canon | `bjnp://<IP>`
| Epson | `net <IP>`
| Samsung | `tcp <IP> [PORT]`


