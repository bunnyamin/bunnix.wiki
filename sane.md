# Overview
* [SANE (Scanner Access Now Easy)](http://www.sane-project.org/)

| Distribution | Package
| ------------ | -------
| Arch Linux | [sane](https://www.archlinux.org/packages/extra/x86_64/sane/)
| Arch Linux | [sane-airscan](https://archlinux.org/packages/extra/x86_64/sane-airscan/)
| Arch Linux | [xsane-gimp](https://www.archlinux.org/packages/extra/x86_64/xsane-gimp/)

* Arch Linux Wiki [SANE](https://wiki.archlinux.org/index.php/SANE)
* Arch Linux Wiki [SANE/Scanner-specific problems](https://wiki.archlinux.org/index.php/SANE/Scanner-specific_problems)

USB connection requires the IPP protocol, normally designed for network printers, and can be used for USB printers.
* Arch Linux [IPP-USB](https://archlinux.org/packages/?name=ipp-usb)
  `systemctl enable --now ipp-usb`

# Common configuration
| Command | Example | Comment
| ------- | ------- | -------
| List devices | `scanimage -L` -> ``device `xerox_mfp:tcp 192.168.0.109' is a Samsung C460 Series multi-function peripheral``
| List device options | `scanimage -A` -> ``All options specific to device `xerox_mfp:tcp 192.168.0.109': ... ``

# Server
* `systemctl start saned.socket`

## USB
* `sane-find-scanner` and note the `libusb:000:000`
* Note the permission `ls -la /dev/bus/usb/007/008`
* The device ID `0000:0000`: `lsusb`
* Test if device is defined in configuration files: `grep '0000.*0000' /etc/sane.d/*.conf`

### `/etc/ipp-usb/ipp-usb.conf`
* Expose network interface to local network: `interface = all`
* `systemctl restart ipp-usb`

## Driver
* `/etc/sane.d/dll.conf`

Determine `backend` support for hardware model: [SANE: Supported Devices](http://www.sane-project.org/sane-mfgs.html).
* For example, the `backend` for `CanoScan LiDE 100` is `genesys`.
* Ensure that the `backend` is present, and not commented out, in `/etc/sane.d/dll.conf`.

## Network
* Install "airscan"
* Enable `net`, `escl` in `/etc/sane.d/dll.conf`
* Add host names, IP or subnets to "Access list": ` /etc/sane.d/saned.conf`
* Enable "localhost": `/etc/sane.d/net.conf`
* Note note relevant device: `airscan-discover`

## Debug
If scanner not found after setup, try unplugging and re-plugging the USB.

# Client

## Network
* Install "airscan"
* Add relevant device to section `[device]` in `/etc/sane.d/airscan.conf`

Connect to server
* `xsane [driver]:net:<SERVER IP>`
* Add server IP: `/etc/sane.d/net.conf`
* What scanner capabilities: `http://<SERVER IP:PORT>/eSCL/ScannerCapabilities`

## Debug
* Is the SANE port open on server? `nmap <SERVER IP>`
* `export SANE_DEBUG_DLL=255 && scanimage -L`
* `scanimage -d "net:<SERVER IP>" --output-file test.png`
* `scanimage -d "airscan:e0:<SCANNER>" --output-file test.png`
* `systemctl status saned.socket` provides information on number of connections
  that have been "Accepted" "Connected" "Refused".

| Event | Error | Cause | Consequence | Remedy
| ----- | ----- | ----- | ----------- | ------
| `scanimage -d ...` | `Failed to open device net:<SERVER IP><br />Invalid argument.` | | |
| `scanimage -d ...` | `Failed to open device net:<SERVER IP><br />Error during device I/O.` | `scanner capabilities query: Internal Server Error` | |


Enable debug for airscan `/etc/sane.d/airscan.conf`
```
[debug]
trace   = ~/airscan/trace
enable  = true
```

# Device
* `scanimage -A` to print available parameters for a specific device.

## Brother
* [Brother support](https://support.brother.com)
* https://aur.archlinux.org/packages/brother-dcpl3550cdw

Note that drivers are for x86-architecture.

1. Download "scanner driver"
2. Extract the package
3. Copy the driver
     * `brscan4-0.4.11-1_amd64/usr/lib64/sane/libsane-brother4.so.1.0.7`
     * to `/usr/lib/sane/`
   * and version links:
     * `ln -s libsane-brother4.so.1.0.7 libsane-brother4.so.1.0`
     * `ln -s libsane-brother4.so.1.0.7 libsane-brother4.so`

