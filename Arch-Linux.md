# General installation
Always do a quick comparison to the official Arch Linux [Installation guide](https://wiki.archlinux.org/index.php/installation_guide) before a new complete installation.

## Current distribution, version, and other information about the operative system
* `lsb_release -a`
* `cat /etc/*-release`
* `hostnamectl`
* `uname -a`

## Preparation
* Decide on an init system: [init](https://wiki.archlinux.org/index.php/Init), [SystemD](https://wiki.archlinux.org/index.php/Systemd), [SysVinit](https://wiki.archlinux.org/index.php/SysVinit).
* Decide on `Instruction Set Architecture`: **i686**, **x86_64**, [Multilib](https://wiki.archlinux.org/index.php/multilib).
* If Internet connection requires login, make sure to note all required credentials.

## Setup
1. [Load keymap for keyboard](keyboard#load-keymap)
2. Verify [boot mode](boot#uefi): BIOS or UEFI
3. [Partition](storage#partition) devices
4. [Mount](mount) devices
   * The order devices or partitions are mounted or activated is the order `genfstab` arranges devices in [fstab](../blob/master/fhs/etc/fstab).
   * Example of recommended mount order:
     * `# mount /dev/<device> /mnt`
        * `mkdir -p /mnt/boot/{esp,grub}`
     * `# mount /dev/<device> /mnt/boot`
     * `# swapon /dev/<device>`
     * Mount or activate other devices.
5. Connect to the Internet
   * [Wireless](network#wireless)
6. Adjust system clock
   * `[timedatectl](systemd#timedatectl)`
7. Select pacman [mirrorlist](#mirrorlist)
8. `[pacstrap](#pacstrap)`
9. `genfstab -U /mnt >> /mnt/etc/fstab`
    * This could be done after changed root, however see [Fstab](fstab) for possible problems.
10. Change root `arch-chroot /mnt`
11. Install [packages](#package) necessary for [configuration](#configuration).
12. [Configure basic](#basic) installation.
13. Before reboot:
    * Assign password for root [user](user).
    * Configure not-root [user](user).
    * If the internet connection will be lost after reboot, install all minimum necessary [packages](#package).
14. Reboot.
15. Expand [basic configuration](#basic) as needed:
    * [bumblebee](#bumblebee)
    * [diskless node, workstation](#diskless-node-workstation-system)
    * [kvm](kvm)
    * [server](#server)
    * [xorg](#xorg)

## Pacman
### Useful commands
* Query the package database (`-Q`) and print installed packages (`-d`) neither required nor optionally required by any currently installed package (`-t`) `pacman -Qdt <package name>`.
* Query the package database (`-Q`) for owner (`-o`) of program `pacman -Qo <program name>`.
* Query the package database (`-Q`) and list all of its paths (`-l`) of program `pacman -Ql <package name>`.
* Query the package database (`-Q`) quietly (`-q`) for packages that are dependencies (`-d`) but are not required (`-t`) `pacman -Qdtq`.
* Query the package database (`-Q`) and check if installed packages are missing any files (`-k`) `pacman -Qk`.
* Remove all packages (`-R`) and their dependencies (`-s`) which are no longer necessary `pacman -Rs $(pacman -Qdtq)`.
* Remove specific package (`-R`), but not its dependencies `pacman -R <package name>`.
* Remove specific package (`-R`), and its dependencies (`-s`) and configuration files (`-n`) `pacman -Rns <package name>`.
* Remove all cached (`-cc`) packages `pacman -Scc`.
* Remove all cached packages `paccache -rk0`.

### [AUR](https://wiki.archlinux.org/index.php/Arch_User_Repository)
* Make package as normal user `$ makepkg -isrc`.
* Install package `# pacman -U <package name>.pkg.tar.xz`.

### Mirrorlist
* The mirrorlist directory `/etc/pacman.d/mirrorlist`.
* Download mirrorlist `curl -o /etc/pacman.d/mirrorlist "https://archlinux.org/mirrorlist/?country=all&protocol=https&ip_version=4&ip_version=6"`.
* **NOTE** The subdomain `www` is no longer required (2021-12-29).
* **NOTE** The trailing `/` after mirrorlist is required.

## `pacstrap`
Assign `-d` to allow installation to a non-mountpoint directory.
* For example, when installing from on existing Arch Linux installation to a directory to chroot into.

`pacstrap [-d] /<root> <package 1> <package 2> <package 3> ...`
* The base package `base`.
* AUR build tools `base-devel`.
* The Linux kernel `linux`.
* Firmware files for Linux `linux-firmware`.
* sudo

## Package
### Audio
| package | description
| ------- | -----------
| [alsa-card-profiles](https://archlinux.org/packages/extra/x86_64/alsa-card-profiles/) | ALSA card profiles shared by PulseAudio.
| [alsa-lib](https://archlinux.org/packages/extra/x86_64/alsa-lib/) | An alternative implementation of Linux sound support.
| [alsa-topology-conf](https://archlinux.org/packages/extra/any/alsa-topology-conf/) | ALSA topology configuration files.
| [alsa-utils](https://archlinux.org/packages/extra/x86_64/alsa-utils/) | Advanced Linux Sound Architecture - Utilities.
| [alsa-ucm-conf](https://archlinux.org/packages/extra/any/alsa-ucm-conf/) | ALSA Use Case Manager configuration (and topologies).
| [asoundconf (AUR)](https://aur.archlinux.org/packages/asoundconf) | Utility to read and change the user's ALSA library configuration.
| [libpulse](https://archlinux.org/packages/extra/x86_64/libpulse/) | A featureful, general-purpose sound server (client library). Includes `pactl`.
| [pulseaudio](https://www.archlinux.org/packages/extra/x86_64/pulseaudio/) | A featureful, general-purpose sound server.
| [pulseaudio-alsa](https://archlinux.org/packages/extra/x86_64/pulseaudio-alsa/) | ALSA Configuration for PulseAudio.
| [pulseaudio-bluetooth](https://archlinux.org/packages/extra/x86_64/pulseaudio-bluetooth/) | Bluetooth support for PulseAudio.
| [pulseaudio-jack](https://archlinux.org/packages/extra/x86_64/pulseaudio-jack/) | Jack support for PulseAudio. For example, 3.5 mm jacks.
| [pulseaudio-rtp](https://archlinux.org/packages/extra/x86_64/pulseaudio-rtp/) | RTP and RAOP support for PulseAudio.
| [pavucontrol](https://archlinux.org/packages/extra/x86_64/pavucontrol/) | PulseAudio Volume Control.
| [pulsemixer](https://archlinux.org/packages/community/any/pulsemixer/) | CLI and curses mixer for pulseaudio.

### Connection
| package | description
| ------- | -----------
| [bluez](https://archlinux.org/packages/extra/x86_64/bluez/) | Daemons for the bluetooth protocol stack.
| [bluez-utils](https://archlinux.org/packages/extra/x86_64/bluez-utils/) | Development and debugging utilities for the bluetooth protocol stack. Contains the program `bluetoothctl`.
| [usbutils](https://archlinux.org/packages/core/x86_64/usbutils/) | A collection of USB tools to query connected USB devices

### Diskless
| package | description
| ------- | -----------
| [atftp](https://www.archlinux.org/packages/community/x86_64/atftp/) | Client/server implementation of the [TFTP](tftp) protocol that implements RFCs [1350](https://tools.ietf.org/html/rfc1350), [2090](https://tools.ietf.org/html/rfc2090), [2347](https://tools.ietf.org/html/rfc2347), [2348](https://tools.ietf.org/html/rfc2348), and [2349](https://tools.ietf.org/html/rfc2349).
| [dhcp](https://www.archlinux.org/packages/extra/x86_64/dhcp/) | A [DHCP server](dhcpd), client, and relay agent.
| [mkinitcpio-nbd](https://aur.archlinux.org/packages/mkinitcpio-nbd/) | [mkinitcpio](mkinitcpio) hook to boot from a NBD (Network Block Device).
| [mkinitcpio-nfs-utils](https://www.archlinux.org/packages/core/x86_64/mkinitcpio-nfs-utils/) | `ipconfig` and `nfsmount` tools for [NFS](nfs) root support in [mkinitcpio](mkinitcpio). Necessary for [NFS](nfs) client.
| [nbd](https://www.archlinux.org/packages/community/x86_64/nbd/) | Tools for network block devices, allowing you to use remote block devices over `TCP/IP`. Necessary for the server and the client [mkinitcpio hook nbd](mkinitcpio#nbd).
| [nfs-utils](https://www.archlinux.org/packages/core/x86_64/nfs-utils/) | Support programs for [Network File Systems](nfs). Necessary for [NFS](nfs) server and client.

### File management
| package | description
| ------- | -----------
| [binutils](https://archlinux.org/packages/core/x86_64/binutils/) | A set of programs to assemble and manipulate binary and object files. For example, `ar`.
| [dpkg](https://archlinux.org/packages/community/x86_64/dpkg/) | The Debian Package Manager tools.
| [mc](https://www.archlinux.org/packages/community/x86_64/mc/) | A file manager that emulates Norton Commander.
| [ncdu](https://www.archlinux.org/packages/community/x86_64/ncdu/) | Disk usage analyzer with an ncurses interface.
| [rpmextract](https://archlinux.org/packages/extra/any/rpmextract/) | Script to convert or extract RPM archives (contains rpm2cpio). Contains `rpm2cpio`.
| [xz](https://archlinux.org/packages/core/x86_64/xz/) | Library and command line tools for XZ and LZMA compressed files.

### Firmware
| package | description
| ------- | -----------
| [intel-ucode](https://www.archlinux.org/packages/extra/any/intel-ucode/) | Microcode update files for Intel CPUs.

### Graphic
| package | description
| ------- | -----------
| [xf86-video-amdgpu](https://www.archlinux.org/packages/extra/x86_64/xf86-video-amdgpu/) | X.org amdgpu video driver.
| [xf86-video-ati](https://www.archlinux.org/packages/extra/x86_64/xf86-video-ati/) | X.org ati video driver.
| [xf86-video-intel](https://www.archlinux.org/packages/extra/x86_64/xf86-video-intel/) | X.org Intel i810/i830/i915/945G/G965+ video drivers.
| [xf86-video-nouveau](https://www.archlinux.org/packages/extra/x86_64/xf86-video-nouveau/) | Open Source 2D acceleration driver for nVidia cards.
| [xf86-video-vesa](https://www.archlinux.org/packages/extra/x86_64/xf86-video-vesa/) | X.org vesa video driver.

#### Nvidia Optimus for Linux
| package | description
| ------- | -----------
| [bumblebee](https://www.archlinux.org/packages/community/x86_64/bumblebee/) | NVIDIA Optimus support for Linux through VirtualGL.
| `intel-virtual-output` | In the package [xf86-video-intel](https://www.archlinux.org/packages/extra/x86_64/xf86-video-intel/).
| [mesa-demos](https://www.archlinux.org/packages/extra/x86_64/mesa-demos/) | Mesa demos and tools incl. glxinfo + glxgears.
| [primus](https://www.archlinux.org/packages/community/x86_64/primus/) | Faster OpenGL offloading for Bumblebee.

### GUI
| package | description
| ------- | -----------
| [xf86-input-libinput](https://www.archlinux.org/packages/extra/x86_64/xf86-input-libinput/) | Generic input driver for the `X.Org` server based on `libinput`. Should obsolete `xf86-input-synaptics`. The `libinput` library requires regular [users](user) to be members of the group "input" in order to allow access to input devices.
| [xf86-input-synaptics](https://www.archlinux.org/packages/extra/x86_64/xf86-input-synaptics/) | Synaptics driver for notebook touchpads. Not necessary?; see `xf86-input-libinput`.
| [xorg-xrandr](https://www.archlinux.org/packages/extra/x86_64/xorg-xrandr/) | Primitive command line interface to RandR extension.
| [xorg-server](https://www.archlinux.org/packages/testing/x86_64/xorg-server/) | Xorg X server.
| [xorg-xinit](https://www.archlinux.org/packages/extra/x86_64/xorg-xinit/) | X.Org initialisation program.
| [xorg-xinput](https://www.archlinux.org/packages/extra/x86_64/xorg-xinput/) | Small commandline tool to configure devices ([xinput](xinput)).

### Miscellaneous
| package | description
| ------- | -----------
| [cryptsetup](https://www.archlinux.org/packages/core/x86_64/cryptsetup/) | Userspace setup tool for transparent encryption of block devices using `dm-crypt` ([cryptsetup](cryptsetup)).
| [man-db](https://www.archlinux.org/packages/core/x86_64/man-db/) | A utility for reading man pages.
| [nano](https://www.archlinux.org/packages/core/x86_64/nano/) | Pico editor clone with enhancements.
| [xterm](https://www.archlinux.org/packages/extra/x86_64/xterm/) | X Terminal Emulator.

### Network
| package | description
| ------- | -----------
| [arp-scan](https://www.archlinux.org/packages/community/x86_64/arp-scan/) | A tool that uses `ARP` to discover and fingerprint `IP` hosts on the local [network](network).
| [iw](https://www.archlinux.org/packages/core/x86_64/iw/) | `nl80211` based `CLI` configuration utility for [wireless devices](network#wireless).
| [iwd](https://archlinux.org/packages/community/x86_64/iwd/) | Internet Wireless Daemon.
| [ethtool](https://www.archlinux.org/packages/extra/x86_64/ethtool/) | Utility for controlling [network](network) drivers and hardware.
| [dhclient](https://www.archlinux.org/packages/extra/x86_64/dhclient/) | A standalone `DHCP` client from the `dhcp` package.
| [dhcpc](https://www.archlinux.org/packages/extra/x86_64/dhcp/) | A DHCP **server daemon**, and relay agent.
| [dhcpcd](https://www.archlinux.org/packages/core/x86_64/dhcpcd/) | RFC2131 compliant DHCP **client daemon**.
| [hostapd](https://archlinux.org/packages/community/x86_64/hostapd/) | IEEE 802.11 AP, IEEE 802.1X/WPA/WPA2/EAP/RADIUS Authenticator.
| [inetutils](https://www.archlinux.org/packages/core/x86_64/inetutils/) | A collection of common network programs, such as `hostname`.
| [ldns](https://www.archlinux.org/packages/core/x86_64/ldns/) | Fast [DNS](dns) library supporting recent RFCs.
| `netcat` | To verify [ports](network#port); GNU ([gnu-netcat](https://www.archlinux.org/packages/extra/x86_64/gnu-netcat/)) or BSD ([openbsd-netcat](https://www.archlinux.org/packages/community/x86_64/openbsd-netcat/)).
| ~~[netctl](https://www.archlinux.org/packages/core/any/netctl/)~~ | ~~Profile based systemd [network](network) management ([netctl](netctl)).~~ `systemd-networkd` is now preferred because it was easier to configure, especially for a network with multiple device interfaces.
| [nftables](https://www.archlinux.org/packages/extra/x86_64/nftables/) | [Netfilter tables](nftables) userspace tools, for example, ip forwarding and firewall.
| [nmap](https://www.archlinux.org/packages/extra/x86_64/nmap/) | Utility for [network](network) discovery and security auditing.
| [openssh](https://www.archlinux.org/packages/core/x86_64/openssh/) | Free version of the [SSH](ssh) connectivity tools.
| ~~[openresolv](https://www.archlinux.org/packages/core/any/openresolv/)~~ | ~~resolv.conf management framework (resolvconf).~~ `systemd-resolvectl` is now preferred because it was easier to configure together with `systemd-networkd`.
| [tcpdump](https://www.archlinux.org/packages/extra/x86_64/tcpdump/) | Powerful command-line packet analyzer.
| [wireguard-tools](https://archlinux.org/packages/extra/x86_64/wireguard-tools/) | Next generation secure network tunnel - tools for configuration.
| [wireshark-cli](https://www.archlinux.org/packages/community/x86_64/wireshark-cli/) | Network traffic and protocol analyzer/sniffer - CLI tools and data files.
| [wpa_supplicant](https://www.archlinux.org/packages/core/x86_64/wpa_supplicant/) | A utility providing key negotiation for `WPA` [wireless networks](network#wireless).

### Storage
| package | description
| ------- | -----------
| [lvm2](https://www.archlinux.org/packages/core/x86_64/lvm2/) | [Logical Volume Manager 2](lvm) utilities.
| [parted](https://www.archlinux.org/packages/extra/x86_64/parted/) | A program for creating, destroying, resizing, checking and copying [partitions](storage#partition).
| [gptfdisk](https://www.archlinux.org/packages/extra/x86_64/gptfdisk/) | A text-mode [partitioning](storage#partition) tool that works on `GUID Partition Table (GPT)` disks.
| [dosfstools](https://www.archlinux.org/packages/core/x86_64/dosfstools/) | `DOS` filesystem utilities, for example, `FAT` support.

### System maintenance
| package | description
| ------- | -----------
| [arch-install-scripts](https://www.archlinux.org/packages/extra/any/arch-install-scripts/) | Scripts to aid in installing Arch Linux. Required for an Arch Linux from which another Arch Linux is to be installed.
| [efibootmgr](https://www.archlinux.org/packages/core/x86_64/efibootmgr/) | Tool to modify `UEFI Firmware Boot Manager Variables`.
| [grub](https://www.archlinux.org/packages/core/x86_64/grub/) | [GNU GRand Unified Bootloader (2)](grub).
| [man-pages](https://www.archlinux.org/packages/core/any/man-pages/) | Linux man pages.
| [pacman-contrib ](https://archlinux.org/packages/community/x86_64/pacman-contrib/) | Contributed scripts and tools for pacman systems. For example, `paccache`.
| [sudo](https://www.archlinux.org/packages/core/x86_64/sudo/) | Give certain users the ability to run some commands as root.

### Virtualization
| package | description
| ------- | -----------
| [edk2-ovmf](https://www.archlinux.org/packages/extra/any/edk2-ovmf/) | Open Virtual Machine Firmware to support firmware for Virtual Machines.
| [qemu-base](https://archlinux.org/packages/extra/x86_64/qemu-base/) | QEMU without GUI. Prior to Qemu 7.0 the package was named [Qemu (headless)](https://www.archlinux.org/packages/extra/x86_64/qemu-headless/).
| [qemu-common](https://archlinux.org/packages/extra/x86_64/qemu-common/) | A generic and open source machine emulator and virtualizer. Package named as of Qemu 7.0.


# Configuration

* [printer](printer)
* [scanner](scanner)

## Basic
A minimal configuration to expand depending on additional functional requirements.

| file | package | configure
| ---- | ------- | ---------
| `/etc/adjtime` | (base) | Adjust the hardware clock from the system clock with the assumption that the hardware clock is in UTC: `# hwclock --systohc --utc`.
| `/boot/grub/grub.cfg` | [grub-install](grub#install), generate a grub configuration file with [grub-mkconfig](grub#grub-mkconfig).
| [/etc/default/grub](../blob/master/fhs/etc/default/grub) | [grub](https://www.archlinux.org/packages/core/x86_64/grub/) | Install [grub](grub), and configure grub.
| `/etc/fstab` | (base) | Generate [fstab](fstab) `# genfstab -U /mnt >> /mnt/etc/fstab`, where `-U` to use UUID or `-L` to use labels. The order devices or partitions are mounted or activated is the order `genfstab` arranges devices in [fstab](fstab). Ensure that options are provided for basic devices ands paths, especially `/boot`. If using [swap file](storage#swap) add its entry to the fstab `/swap none swap defaults 0 0 >> /etc/fstab`.
| `/etc/hostname` | (base) | Edit file in a text editor; add `<hostname>`. Alternatively, use [SystemD](systemd) `# hostnamectl set-hostname <hostname>`.
| `/etc/hosts` | (base) | Edit file in a text editor: `127.0.0.1 <hostname>.localdomain <hostname>`.
| `/etc/localtime` | (base) | A syslink from the [Time Zone Database](https://www.iana.org/time-zones) database to localtime: `$ ln -sf /usr/share/zoneinfo/<region>/<city> /etc/localtime`.
| `/etc/locale.conf` | (base) | Add locale, for example, `LANG=en_US.UTF-8`.
| `/etc/locale.gen` | (base) | Uncomment locale in `locale.gen` and generate [locale.conf](../blob/master/fhs/etc/locale.conf) and resources in `/usr/lib/locale` with `locale-gen`. Remember, any additional language later assigned requires to be uncomment in the `locale.gen` and `locale-gen` re-generated.
| `/etc/mkinitcpio.conf` | (base) | For example, [/etc/mkinitcpio.portable.conf](../blob/master/fhs/etc/mkinitcpio.portable.conf), [/etc/mkinitcpio.netboot.nfs.conf](../blob/master/fhs/etc/mkinitcpio.netboot.nfs.conf).
| [/etc/vconsole.conf](../blob/master/fhs/etc/vconsole.conf) | (base) | Add keyboard [loadkeys keymap](keyboard#loadkeys) as `KEYMAP`.

## `bumblebee`
Expanded from the [basic configuration](#basic), [xorg](#xorg).

`GeForce 650M`

1. Add regular user to bumblebee group `# gpasswd -a <USER> bumblebee`.
2. Enable bumblebee service `# systemctl enable bumblebeed`.
3. Reboot, login to xorg server and test bumblebee `$ optirun glxgears -info`.

| file | package | configure
| ---- | ------- | ---------
| `/etc/bumblebee/xorg.conf.nvidia` | [bumblebee](https://www.archlinux.org/packages/community/x86_64/bumblebee/) | Configure [bumblebee](bumblebee#error-problem-troubleshooting) if necessary.

## [Diskless node, workstation](https://en.wikipedia.org/wiki/Diskless_node), [system](https://wiki.archlinux.org/index.php/Diskless_system)
Expanded from the [basic configuration](#basic). The diskless node, workstation, system is a minimal configuration that enables a [client](#client) to boot over the network to a [server](#server) using a `PXE`. The Linux OS root is mounted on the client over the network using `NFS` or `NBD`. Although the OS and all data are stored on the [server](#server), the OS and subsequent programs are executed on the client hardware.

Source:
* [Arch Linux wiki, Diskless system](https://wiki.archlinux.org/index.php/Diskless_system)
* [gentoo linux wiki,  Diskless nodes](https://wiki.gentoo.org/wiki/Diskless_nodes)

Assuming network configuration:

    SERVER 1 NETWORK DEVICE (0) GATEWAY IP : 192.168.0.1
    SERVER 1 NETWORK DEVICE (0) IP         : 192.168.0.101/24
    SERVER 1 NETWORK DEVICE (1) IP         : 192.168.1.101/24
    SERVER 1 NETWORK DEVICE (2) IP         : 192.168.2.101/24
    SERVER 1 NETWORK DEVICE (3) IP         : 192.168.3.101/24
    SERVER ...

    CLIENT 1 NETWORK DEVICE (1) IP         : 192.168.1.102/24
    CLIENT 2 NETWORK DEVICE (2) IP         : 192.168.2.102/24
    CLIENT 3 NETWORK DEVICE (3) IP         : 192.168.3.102/24
    CLIENT ...

### NFS
1. Recommended packages:
   * `arch-install-scripts` to install Arch Linux for the clients.
   * `tcpdump` to debug network traffic.
   * `wireshark-cli` to debug network traffic.
2. Configure network for 2 or more static interfaces:
   1. Configure [systemd-networkd](systemd#networkd).
   2. Ping the IP addresses.
3. Configure the DNS [/etc/resolvconf.conf](../blob/master/fhs/etc/resolvconf.conf).
4. Configure [/etc/conf.d/atftpd](../blob/master/fhs/etc/conf.d/atftpd):
   1. Enable logging to file. Recommended to disable when the ATFTP server has been proparly configured.
   2. Test (optional):
      * Verify connection to server `nc -uvz 192.168.0.101 69`. If the `u` (`UDP`) parameter is not assigned then `nc` assumes `t` (`TCP`), and the respons could be `<HOST.LOCALDOMAIN> <IP> <PORT> (tftp) Connection refused` because ATFTPD uses `UDP`.
      * Display all the sockets on the server (`a`) in numeric values (`n`) and if they are *listining* (`l`) or have a processes using them (`p`) `ss -alnp`.
      * Boot up the client computer, which attempts to download the bootloader. It will fail, and the attempt should be logged in assigned logfiler, e.g. `/var/atftpd.log`.
   3. Install and configure the bootlader, e.g. [grub netboot](grub#netboot).
      * Ensure that the owner to the files are "nobody" `chown -R nobody:nobody` with `rw` permission to owner (`6`). execute and read (`5`) for other users `chmod -R 655`.
   4. Enable `systemctl enable atftpd`.
   5. Test:
      * Boot up the client computer, which attempts to download the bootloader. It should succeed and, for Grub, enter "rescue mode", and if necessary to debug, use cmd `set` to list environment variables and their values.
      * If error `no DNS servers configured.` then probably because the DCHP server is not set up, which is the next step; the error requires that the `next-server <DNS IP>;`.
5. Configure [/etc/dhcpd.conf](../blob/master/fhs/etc/dhcpd.conf):
   1. This step requires the `MAC` address of each network device. The information could be available in `BIOS` or `UEFI`.
   2. Enable `systemctl enable dhcpd4` (`IPv4`).
   3. Test:
      * Verify that the DHCP server is listening on port `67`, e.g. `ss -aln | grep -w 67`.
6. Configure [/etc/nftables/router.conf](../blob/master/fhs/etc/nftables/router.conf):
   1. Enable IP forwarding `/etc/sysctl.d/30-ipforward.conf`.
   2. Ensure port (`2049`) is open for NFS server.
   3. Enable `systemctl enable nftables` (`IPv4`).
7. Install and configure the client OS:
   1. [basic configuration](#basic)
   2. Create a [mkinitcpio for NFS](mkinitcpio#nfs), e.g. [mkinitcpio.netboot.nfs.conf](../blob/master/fhs/etc/mkinitcpio.netboot.nfs.conf).
      * Build the new image `mkinitcpio -c /etc/mkinitcpio.netboot.nfs.conf -k 5.8.14-arch1-1 -g /boot/initramfs-linux.nfs.img`.
      * Ensure that the `initramfs` is
        * small, no more than around 50MiB, because if it is too large then the connection to `ATFTP` could be dropped with `error: timeout reading netboot/initramfs-linux.nfs.img` (atftpd.log), `ICMP enp0s0.localdomain udp port 46503 unreachable, length 40` (tcpdump), and
        * allowed to be read otherwise `ATFTP` returns error `File netboot/initramfs-linux.nfs.img not found`.
   3. Create a symbolic link from the client `/boot/` to the `/srv/tftp/netboot/` directory. The boot files have to be in the `TFTP` search path.
   4. Configure [Grub](grub)
      * If the client hardware has two or more network devices then it has been observed that the order in which they are selected could change between each boot. Therefore, manually assign the device to be used, e.g. `:::::eth1:dhcp`.
   5. Test:
      * The bootup should find `vmlinuz-linux` and `initramfs` but fail as the NFS is not set up.
8. Configure [NFS](nfs):
   1. Add path to directories to share in [/etc/exportfs](../blob/master/fhs/etc/exports).
   2. Disable ID mapping.
   3. Enable `systemctl status nfs-server`.
   4. Test:
      * Verify that the paths are being exported `exportfs`.
      * Verify open ports `rpcinfo -p`.
      * Verify that the server port is open `nc -vz <ip> 2049` or `ss -aln`.
      * Verify domain on client and server `nfsidmap -d`, however, not necessary if `idmapping` is disabled.
      * Boot up another technical environment that has `showmount` and other necessary programs installed, e.g. the installed client or an OS on USB.
        * Verify that the paths are being exported and are reachable from remote computer `showmount -e <SERVER IP>`.
        * Verify that the share can be mounted `mount.nfs4 -v <SERVER IP>:/path /mnt`.
        * Verify that the client has established a connection to the server `ss -alp | grep :nfs` or `ss -ntp | grep 2049`.
        * If error `Network is unreachable`, ensure that the network devices are up, NFtables allowes connection to the NFS port, and the *client* IP is assigned in `/etc/exports` and *server* IP is assigned as mount address.
        * If error `No such file or directory`, ensure that the export paths are correctly requested.

#### Verify configuration
* `systemctl status systemd-networkd`
* `systemctl status atftpd`
* `systemctl status dhcpd4`
* `systemctl status nfs-server`

### Package summary
#### Server
| file  | package | configure
| ----- | ------- | ---------
| [/etc/conf.d/atftpd](../blob/master/fhs/etc/conf.d/atftpd) | [atftp](https://www.archlinux.org/packages/community/x86_64/atftp/) | Provide the [TFTP](tftp#directory) directory. Assign `--group nobody` to `ATFTPD_ARGS` because atftpd defaults to `nogroup` and Arch Linux uses `nobody`.
| ~~`/etc/conf.d/nfs-common.conf`~~ | | The [nfs-common.conf](nfs#nfs-commonconf) is not necessary.
| [/etc/dhcpd.conf](../blob/master/fhs/etc/dhcpd.conf) | [dhcp](https://www.archlinux.org/packages/extra/x86_64/dhcp/) | Enable and start [DHCPD](dhcpd) for IPv4 `systemctl enable dhcpd4` and `systemctl start dhcpd4`.
| [/etc/exports](../blob/master/fhs/etc/exports) | [nfs-utils](https://www.archlinux.org/packages/core/x86_64/nfs-utils/) | Declare [NFS exports](nfs#exports) of directories. Enable and start `systemctl enable nfs-server` and `systemctl start nfs-server` includes, amongst other services, `rpc.idmapd` and `rpc-mountd`, or start them specifically `# systemctl start nfs-idmapd nfs-mountd`.
| `/etc/hostname` | (base) | The server hostname.
| [/etc/hosts](../blob/master/fhs/etc/hosts) | (base) | Associate server and client IP addresses with hostnames and domains for the local [network](network).
| [/etc/idmapd.conf](../blob/master/fhs/etc/idmapd.conf) | [nfs-utils](https://www.archlinux.org/packages/core/x86_64/nfs-utils/) | [Enable or disable idmapping](nfs#enable-or-disable) and configure [idmapd.conf](nfs#idmapdconf). The `idmapd` is started, amongst other services, with `systemctl start nfs-server`. The service can be started specifically with `# systemctl start nfs-idmapd`.
| `/etc/mkinitcpio.conf` | [mkinitcpio-nbd](https://aur.archlinux.org/packages/mkinitcpio-nbd/) | If `root` is served over [NBD](nbd) (not tested).
| [/etc/mkinitcpio.conf](../blob/master/fhs/etc/mkinitcpio.netboot.nfs.conf) | [mkinitcpio-nfs-utils](https://www.archlinux.org/packages/core/x86_64/mkinitcpio-nfs-utils/) | If `root` is served over [NFS](nfs), setup [mkinitcpio nfs](mkinitcpio#nfs).
| [/etc/modprobe.d/nfs.conf](../blob/master/fhs/etc/modprobe.d/nfs.conf) | [nfs-utils](https://www.archlinux.org/packages/core/x86_64/nfs-utils/) | If [enabling or disabling idmapping for NFS](nfs#enable-or-disable) using `modprobe.d`.
| [/etc/modprobe.d/nfsd.conf](../blob/master/fhs/etc/modprobe.d/nfsd.conf) | [nfs-utils](https://www.archlinux.org/packages/core/x86_64/nfs-utils/) | If [enabling or disabling idmapping for NFS](nfs#enable-or-disable) using `modprobe.d`.
| [/etc/systemd/network/10-interface-dynamic.network](../blob/master/fhs/etc/systemd/network/10-interface-dynamic.network) | (base) | Example of a [SystemD NetworkD](systemd#networkd) DHCP connection.
| [/etc/systemd/network/20-interface-static.network](../blob/master/fhs/etc/systemd/network/20-interface-static.network) | (base) | Example of a [SystemD NetworkD](systemd#networkd) static connection.
| `/etc/nbd-server/config` | [nbd](https://www.archlinux.org/packages/community/x86_64/nbd/) | Not tested. Enable and start `systemctl enable nbd` and `systemctl start nbd`.
| [/etc/nftables.conf](../blob/master/fhs/etc/nftables/default.conf) | [nftables](https://www.archlinux.org/packages/extra/x86_64/nftables/) | In [nftables](nftables), allow [TFTP](tftp), [NFS](nfs), [SSH](ssh), packages from/to `WAN`/`LAN`, and `masquerade` `WAN`.
| [/etc/nfs.conf](../blob/master/fhs/etc/nfs.conf) | [nfs-utils](https://www.archlinux.org/packages/core/x86_64/nfs-utils/) | All settings commented out for [nfs.conf](nfs#nfsconf).
| [/etc/resolvconf.conf](../blob/master/fhs/etc/resolvconf.conf) | (base) | Assign the local [network](network) DNS.
| [/etc/nsswitch](../blob/master/fhs/etc/nsswitch.conf) | (base?) | Should not be necessary to configure.
| [/root/.ssh/sshd_config](../blob/master/fhs/etc/ssh/sshd_config) | [openssh](https://www.archlinux.org/packages/core/x86_64/openssh/) | Activate service, either `systemctl enable sshd.service`, which is appropriate for servers with high [SSH](ssh) traffic.
| [/etc/udev/rules.d/10-network.rules](../blob/master/fhs/etc/udev/rules.d/10-network.rules) | (base) | Ensure that the device names are constant, that is, do not change after reboot. On computer with 2 Ethernet devices, booting with `Archlinux 4.13.11-1-ARCH`, the device names randomly switched between the devices, for example, on boot: `dev 1` is `eno1`, `dev 2` is `eno2`, after reboot: `dev 1` became `eno2`, `dev 2` became `eno1`.
| [/srv/tftp/netboot/grub/grub.cfg](../blob/master/fhs/srv/tftp/netboot/grub/grub.cfg) | [grub](https://www.archlinux.org/packages/core/x86_64/grub/) | [grub.cfg](grub#bootgrubgrubcfg)

#### Client
| setup | description
| ----- | -----------
| image | Install the OS on an image that is mounted on `/srv/os` and shared between clients. Changes are copied on write and are on end of session either discarded or saved at a different location.
| directory | Install one OS on the server `/srv/client_x` for each served client. A shared OS without CoW (Copy on Write) that is written to by multiple clients causes corruption.
| virtualized | Install the OS in a virtualized environment, for example, `Qemu`.

| file  | package | configure
| ----- | ------- | ---------
| [~/.ssh/config](../blob/master/fhs/root/.ssh/config) | [openssh](https://www.archlinux.org/packages/core/x86_64/openssh/) | Configure at least [SSH](ssh) server `IP` and `Port`.
| `/boot/initramfs-linux.nfs.img` | [mkinitcpio-nfs-utils](https://www.archlinux.org/packages/core/x86_64/mkinitcpio-nfs-utils/) | Configure [/etc/mkinitcpio.netboot.nfs.conf](../blob/master/fhs/etc/mkinitcpio.netboot.nfs.conf) as described in [mkinitcpio nfs](mkinitcpio#nfs), and then rebuild [mkinitcpio](mkinitcpio#build).
| [/etc/fstab](../blob/master/fhs/etc/fstab) | (base) | Declare the NFS root in the [fstab](fstab).
| `/etc/hostname` | (base) | The client hostname.
| [/etc/resolvconf.conf](../blob/master/fhs/etc/resolvconf.conf) | (base) | Assign the local [network](network) DNS.

## Remote desktop
Setup a [VNC](vnc).

## Server
### VPS
Expanded from the [basic configuration](#basic).

Assuming
* deployment on a minimal, basic or simple plan, where
* the memory can be upgraded,
* storage can be added.


The storage is partione in three sections. The swap is stored as a file in order
to expand and shrink it as needed.

    sda
    ├─sda1
    ├─sda2  vfat  FAT32 ESP   abcd-ef01
    └─sda4  ext4  1.0   data  01234567-89ab-cdef-0123-456789abcdef  10G  50% /
    sdb
    └─sdb1  ext4  1.0   data  abcdef01-2345-6789-abcd-ef0123456789  40G  10% /

Install packages for VPS configuration:
* `dhcpcd` (`# systemctl enable dhcpcd`)
* `man-db`
* `mc`
* `nano`
* `ncdu`
* `nftables`
* `openresolv`
* `openssh`
* `pacman-contrib`
* `rsync` (for user `admin`)

### Security
* StackExchange Information Security [NMAP - Closed vs Filtered](https://security.stackexchange.com/questions/182504/nmap-closed-vs-filtered)
* StackExchange Unix & Linux [Why are some ports reported by nmap filtered and not the others?](https://unix.stackexchange.com/questions/136683/why-are-some-ports-reported-by-nmap-filtered-and-not-the-others)

The result of a scan depends on the type of scan. Multiple options may be required for a conclusive result.
For example, a reported state of "filtered" indicates that `nmap` could not determine whether or not the port is open because packet filtering prevents its probes from reaching the port.

* Scan server for selected open ports `nmap <SERVER IP>`.
* Scan server for all open ports `nmap -p 0-65535 <SERVER IP>`.
* TCP SYN scan (`sS`) server with root privilegas `# nmap -sS <SERVER IP>`
* UDP scan (`sU`) server with root privilegas for `# nmap -sS <SERVER IP>`
* TCP ACK scan (`sA`) server with root privilegas `# nmap -sS <SERVER IP>`

A SYN scan that results in "filtered", which can be because of a firewall. 
* Attempt to determine the status of the port `nmap -sV <SERVER IP>` or `nmap -A <SERVER IP>`
* Attempt to bypass the firewall `nmap --tcp-flags SYN,FIN <SERVER IP>`

## Xorg
Expanded from the [basic configuration](#basic).

| file | package | configure
| ---- | ------- | ---------
| [/etc/X11/xorg.conf.d/00-keyboard.conf](../blob/master/fhs/etc/X11/xorg.conf.d/00-keyboard.conf) | (xorg) | Configure input devices: [keyboard](keyboard#xorg).

# General installation upgrade
Careful, read all instructions before upgrade:
* [System maintenance](https://wiki.archlinux.org/index.php/System_maintenance) -- [Upgrading the system](https://wiki.archlinux.org/index.php/System_maintenance#Upgrading_the_system) (20171226)
* [pacman](https://wiki.archlinux.org/index.php/pacman) -- [Usage](https://wiki.archlinux.org/index.php/pacman#Usage) -- [Upgrading packages](https://wiki.archlinux.org/index.php/pacman#Upgrading_packages) (20171226)
* Sync packages (`-S`), and update package database even if the local database is updated (`-yy`) `# pacman -Syy`.
* Update Arch Linux key ring `# pacman -Sy archlinux-keyring`.
* Execute system wide upgrade `# pacman -Syu`.

## Custom `mkinitcpio`
If Linux boot depends on a custom `initramfs` image, then manually update the mkinitcpio accordingly before restarting the system after system upgrade.
* [portable.conf](../blob/master/fhs/etc/mkinitcpio.portable.conf)
* [nfs.conf](../blob/master/fhs/etc/mkinitcpio.netboot.nfs.conf)

## [timedatectl](systemd#timedatectl)
Observed from `4.14.15-1-ARCH` upgrade `4.15.9-1-ARCH` to `4.17.2-1-ARCH`. The `System clock synchronized` and `systemd-timesyncd.service active` is set to `no`.

    $ timedatectl status
                          Local time: Tue 2018-07-03 23:28:44 UTC
                      Universal time: Tue 2018-07-03 23:28:44 UTC
                            RTC time: Tue 2018-07-03 23:28:44
                           Time zone: UTC (UTC, +0000)
           System clock synchronized: no
    systemd-timesyncd.service active: no
                     RTC in local TZ: no
[Re-adjust the system clock](systemd#timedatectl) `# timedatectl set-ntp true`.

# Debug
If problems occur at the boot up stage then add the arguments `debug` amd `ignore_loglevel` to the linux parameter in `grub.cfg`.

# Error, problem, troubleshoot

| Event | Error | Cause | Consequence | Remedy
| ----- | ----- | ----- | ----------- | ------
| `pacman -S <package>` | `[package]: signature from "[developer] <developer>" is unknown trust` | | | Update archlinux certificates `# pacman -Sy archlinux-keyring`.
| `pacman -S <package>` | `error: lib__: signature from "Author <author@arhclinux.org>" is unknown truest`<br/>`FIile /var/cache/pacman/pkg/lib__.pkg.tar.xz is corrupted (invalid or corrupted package (PGP signature))` | | | Update archlinux certificates `# pacman -Sy archlinux-keyring`.
| `pacman -S <package>` | `error: failed to init transaction (unable to lock database)`<br/>`error: could not lock database: File exists`<br/>`if you're sure a package manager is not already running, you can remove /var/lib/pacman/db.lck` | | | Remove file `rm /var/lib/pacman/db.lck`.
| `pacman -Syu` | `Failed to sync all databases` (unable to lock database) | Database corruption or failure to close the database. For example, due to power failure during system update. | Cannot resume update | `rm /var/lib/pacman/db.lck`
| `checking keys in keyring`<br/>`downloading required keys...` | `error: key "CEB167EFB5722BD6" could not be looked up remotely`<br/>`error: required key missing from keyring`<br/>`error: failed to commit transaction (unexpected error)`<br/>`Errors occurred, no packages were upgraded.` | | | Update archlinux certificates `# pacman -Sy archlinux-keyring`.


