# Build
| configuration | example
| ------------ | -------
| Build from `/etc/mkinitcpio.conf`. | `# mkinitcpio -p linux`
| Test configuration at different path. Excluding `-g <file>` will invoke a dry/test run. | `# mkinitcpio -c <file>`
| Build configuration at different path. | `# mkinitcpio -c <file> -g /boot/initramfs-linux.img`

| error | remedy
| ----- | ------
| `/lib/modules/4.8.11-1-ARCH' is not a valid kernel module directory` | Manually specify one of the available kernel version in mkinitcpio using `-k`, for example, list available kernel modules `ls -la /lib/modules` and provide one to `mkinitcpio -k 4.8.12-3-ARCH`.

# Configuration
Default configuration `/etc/mkinitcpio.conf`.

| directory | description
| --------- | -----------
| `/usr/lib/initcpio/install` | The directory `install` contains `bash scripts` that are to be built.
| `/usr/lib/initcpio/hooks`   | The directory `hooks` contains runtime `bash scripts` that must have a corresponding build script.

## [NBD](nbd)

## [NFS](nfs)
The resulting `initramfs` should be small, around 50MiB and below. A larger file could result in errors like `time out opening netboot/initramfs-linux.nfs.img` (atftpd.log), `ICMP enp0s0.localdomain udp port 46503 unreachable, length 40` (tcpdump).

1. Copy the `net` `bash script` as `net_nfs4` `cp /usr/lib/initcpio/install/{net,net_nfs4}`.
2. Edit `/usr/lib/initcpio/install/net_nfs4`
   1. -`add_module nfsv3?`
   2. +`add_module nfsv4?`
   3. -`add_binary "/usr/lib/initcpio/nfsmount" "/bin/nfsmount"`
   4. +`add_binary "/usr/lib/initcpio/nfsmount" "/bin/mount.nfs4"`
4. Copy the `net` `bash script` as `net_nfs4` `cp /usr/lib/initcpio/hooks/{net,net_nfs4}`.
5. Edit `/usr/lib/initcpio/hooks/net_nfs4`
   1. -`nfsmount ${nfs_option:+-o ${nfs_option}} "${nfs_server}:${nfs_path}" "$1"`
   2. +`mount.nfs4 "${nfs_server}:${nfs_path}" "$1" ${nfs_option:+-o ${nfs_option}}`
6. Copy `mount.nsf4` to `/usr/lib/initcpio`.
   * `cp /bin/mount.nsf4 /usr/lib/initcpio/mount.nsf4`

For debugging purposes, in `/usr/lib/initcpio/hooks/net_nfs4` add the following

    nfs_mount_handler() {
      if
        ...
      fi
      + echo ""
      + echo "(debug) mount.nfs4 ${nfs_server}:${nfs_path} [$1] -v ${nfs_option:+-o ${nfs_option}}"
      + echo ""

      - mount.nfs4 "${nfs_server}:${nfs_path}" "$1" ${nfs_option:+-o ${nfs_option}}
      + mount.nfs4 "${nfs_server}:${nfs_path}" "$1" -v ${nfs_option:+-o ${nfs_option}}

      + sleep 12
    }

> [archlinux efi netboot kernel “ip” does not work?; systemd “Failed to start Switch Root.” -- asked Dec 3 at 2:26 -- user212827](https://unix.stackexchange.com/questions/408477/archlinux-efi-netboot-kernel-ip-does-not-work-systemd-failed-to-start-switc)

# Debug
| examine | example
| ------- | -------
| What is the content of `initramfs-linux.img`? | analyze `$ lsinitcpio -a /boot/initramfs-linux.img`
| What is the content of `initramfs-linux.img`? | extract `$ lsinitcpio -x /boot/initramfs-linux.img`
