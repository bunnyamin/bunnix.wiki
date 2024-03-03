# Overview
* [SANE (Scanner Access Now Easy)](http://www.sane-project.org/)

| Distribution | Package
| ------------ | -------
| Arch Linux | [sane](https://www.archlinux.org/packages/extra/x86_64/sane/)
| Arch Linux | [xsane-gimp](https://www.archlinux.org/packages/extra/x86_64/xsane-gimp/)

* Arch Linux Wiki [SANE](https://wiki.archlinux.org/index.php/SANE)
* Arch Linux Wiki [SANE/Scanner-specific problems](https://wiki.archlinux.org/index.php/SANE/Scanner-specific_problems)

# SystemD
* `systemctl start saned.socket`

# Setup
USB connection requires the IPP protocol, normally designed for network printers, and can be used for USB printers.
* Arch Linux [IPP-USB](https://archlinux.org/packages/?name=ipp-usb)
  `systemctl enable --now ipp-usb`

# Configuration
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
| Canon   | `bjnp://<IP>`
| Epson   | `net <IP>`
| Samsung | `tcp <IP> [PORT]`

# Driver
* `scanimage -A` to print available parameters for a specific device.

## Brother
* [Brother support](https://support.brother.com)

1. Download "scanner driver"
2. Extract the package, and link to the driver:
   * `ln -s package/usr/lib64/sane/libsane-brother4.so.1.0.7 /usr/lib64/sane/libsane-brother4.so.1.0.7`
   * `ln -s package/usr/lib64/sane/libsane-brother4.so.1.0.7 /usr/lib64/sane/libsane-brother4.so.1`
   * `ln -s package/usr/lib64/sane/libsane-brother4.so.1.0.7 /usr/lib64/sane/libsane-brother4.so`


