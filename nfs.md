# NFS (Network File System)
Version supported by server and client
* `cat /proc/fs/nfsd/versions` -> `-2 +3 +4 +4.1 +4.2`.
Unless otherwise specified, working version `4`, `4.1`, `4.2`.

## configuration
### [exports](../blob/master/nfs/exports)
### [idmapd.conf](../blob/master/nfs/idmapd.conf)
### [nfs.conf](../blob/master/nfs/nfs.conf)
### [nfs-common.conf](../blob/master/nfs/nfs-common.conf)
Not necessary.
### [modprobe.d](../blob/master/nfs/modprobe.d)
## debug

| role | modprobe.d | kernel parameter | verify
| ---- | ---------- | ---------------- | ------
| server | `echo "options nfsd nfs4_disable_idmapping=<0, 1>" > /etc/modprobe.d/nfsd.conf` | `nfsd.nfs4_disable_idmapping=<0, 1>` | `cat /sys/module/nfsd/parameters/nfs4_disable_idmapping` -> `<N, Y, "No such file or directory">`
| client | `echo "options nfs nfs4_disable_idmapping=<0, 1>" > /etc/modprobe.d/nfs.conf` | `nfs.nfs4_disable_idmapping=<0, 1>` | `cat /sys/module/nfs/parameters/nfs4_disable_idmapping` -> `<N, Y, "No such file or directory">`

## idmapping
### disable
### enable
### Kerberos


