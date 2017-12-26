# configuration
Default configuration `/etc/mkinitcpio.conf`.

| directory | description
| --------- | -----------
| `/usr/lib/initcpio/install` | The directory `install` contains `bash scripts` that are to be built.
| `/usr/lib/initcpio/hooks`   | The directory `hooks` contains runtime `bash scripts` that must have a corresponding build script.
## [NBD](nbd)

## [NFS](nfs)
1. Copy the `net` `bash script` as `net_nfs4` `cp /usr/lib/initcpio/install/{net,net_nfs4}`.
2. -`add_module nfsv3?` +`add_module nfsv4?`
3. -`add_binary "/usr/lib/initcpio/nfsmount" "/bin/nfsmount"` +`add_binary "/usr/bin/nfsmount" "/bin/mount.nfs4"`
4. Copy the `net` `bash script` as `net_nfs4` `cp /usr/lib/initcpio/hooks/{net,net_nfs4}`.
5. -`nfsmount ${nfs_option:+-o ${nfs_option}} "${nfs_server}:${nfs_path}" "$1"` +`mount.nfs4 "${nfs_server}:${nfs_path}" "$1" ${nfs_option:+-o ${nfs_option}}`

For debugging purposes, in `/usr/lib/initcpio/hooks/net_nfs4` add the following

    nfs_mount_handler() {
      if
        ...
      fi
      + echo ""
      + echo "  mount.nfs4 ${nfs_server}:${nfs_path} [$1] -v ${nfs_option:+-o ${nfs_option}}"
      + echo ""

      - mount.nfs4 "${nfs_server}:${nfs_path}" "$1" ${nfs_option:+-o ${nfs_option}}
      + mount.nfs4 "${nfs_server}:${nfs_path}" "$1" -v ${nfs_option:+-o ${nfs_option}}

      + sleep 12
    }

# troubleshooting
| examine | example
| ------- | -------
| What is the content of `initramfs-linux.img`? | analyze `$ lsinitcpio -a /boot/initramfs-linux.img`
| What is the content of `initramfs-linux.img`? | extract `$ lsinitcpio -x /boot/initramfs-linux.img`
