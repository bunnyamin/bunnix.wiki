# base package
`# pacstrap /mnt base`

# AUR build tools
`# pacstrap /mnt base-devel`

# diskless NFS
`pacstrap -d /srv/archlinux base base-devel mkinitcpio-nfs-utils nfs-utils`

* `-d` Allow installation to a non-mountpoint directory.

# error
## [package]: signature from "[developer] <developer>" is unknown trust
* Remedy: update archlinux certificates.
  * `# pacman -Sy archlinux-keyring`
