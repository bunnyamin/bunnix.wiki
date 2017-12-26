# NFS (Network File System)
Version supported by server and client
* `cat /proc/fs/nfsd/versions` -> `-2 +3 +4 +4.1 +4.2`.
* `rpcinfo -p localhost` -> lists `program`, `vers`, `proto`, `port`, `service`.

Unless otherwise specified, working version `4`, `4.1`, `4.2`.

Make sure the server and client are in sync.
## client
Mount remote point `# mount -t nfs4 serverip:/path /target`.

## configuration
### [exports](../blob/master/nfs/exports)

      # exportfs -v
      /srv        <IP/CIDR>(rw,sync,wdelay,hide,no_subtree_check,fsid=0,sec=sys,secure,no_root_squash,no_all_squash)
      /srv/subdir_1
                  <IP/CIDR>(rw,sync,wdelay,hide,no_subtree_check,sec=sys,secure,no_root_squash,no_all_squash)
      /srv/subdir_2
                  <IP/CIDR>(rw,sync,wdelay,hide,no_subtree_check,sec=sys,secure,no_root_squash,no_all_squash)

      $ showmount -e <IP>
      Export list for <IP>:
      /srv/os_y              <IP/CIDR>
      /srv/os_x              <IP/CIDR>
      /srv                   <IP/CIDR>

### [idmapd.conf](../blob/master/nfs/idmapd.conf)
### [nfs.conf](../blob/master/nfs/nfs.conf)
### nfs-common.conf
Not necessary.
### [modprobe.d](../blob/master/nfs/modprobe.d)
| role | modprobe.d | kernel parameter | verify
| ---- | ---------- | ---------------- | ------
| server | [/etc/modprobe.d/nfsd.conf](../blob/master/nfs/modprobe.d/nfsd.conf) | `nfsd.nfs4_disable_idmapping=<0, 1>` | `cat /sys/module/nfsd/parameters/nfs4_disable_idmapping` -> `<N, Y, "No such file or directory">`
| client | [/etc/modprobe.d/nfs.conf](../blob/master/nfs/modprobe.d/nfs.conf) | `nfs.nfs4_disable_idmapping=<0, 1>` | `cat /sys/module/nfs/parameters/nfs4_disable_idmapping` -> `<N, Y, "No such file or directory">`

## debug
| control | example |
| ------- | ------- |
| What is communicated between the server and client? | Run `rpc.idmapd -fvvv` on a separate `tty` to capture to the foreground in the terminal all communications from a client with the server `rpc.idmapd`.
| Does the client establish a connection to the server before [systemd](systemd) begins? | `ss -ntp \| grep 2049`

## idmapping
### disable
### enable
### Kerberos

# troubleshooting
| error | cause | remedy
| ----- | ----- | ------
| `exportfs[1092]: exportfs: Failed to resolve [hostname]` | | Add `hostname` to [/etc/hosts](../blob/master/hosts), for example, `192.168.1.2  localhost.localdomain  hostname`.
| `Failed to start GSSAPI Proxy Daemon.` | | Define [/etc/idmapd.conf](../blob/master/nfs/idmapd.conf).
| `mount.nfs: Protocol not supported` | Attempting to mount [NFS exports](#exports) in the path of the `NFS root`, for example, if `export "/srv"` and `export "/srv/x"` then `mount <IP>:/srv/x`. | Mount the relative path `mount <IP>:/x`.
| `rpc.idmapd: Skipping configuration file "/etc/idmapd.conf": No such file or directory.` | | Define [/etc/idmapd.conf](../blob/master/nfs/idmapd.conf).

