# NFS (Network File System)
Version supported by server and client
* `cat /proc/fs/nfsd/versions` -> `-2 +3 +4 +4.1 +4.2`.
* `rpcinfo -p localhost` -> lists `program`, `vers`, `proto`, `port`, `service`.

Unless otherwise specified, all instances in this text assumes version `4`, `4.1`, `4.2`.
## source
* [Mounting the root filesystem via NFS (nfsroot)](https://www.kernel.org/doc/Documentation/filesystems/nfs/nfsroot.txt)
# client
Mount remote point `# mount -t nfs4 [SERVER IP]:/[SOURCE PATH] /[TARGET PATH]`.
## source
| reference | comment
| --------- | -------
| [RFC7530 (Network File System (NFS) Version 4 Protocol, 201503, PROPOSED STANDARD)](https://tools.ietf.org/html/rfc7530) | Updated by [RFC7931](https://tools.ietf.org/html/rfc7931)
| [RFC5661 (Network File System (NFS) Version 4 Minor Version 1 Protocol, 201001, PROPOSED STANDARD)](https://tools.ietf.org/html/rfc5661) | Updated by [RFC8178](https://tools.ietf.org/html/rfc8178)
| [RFC7862 (Network File System (NFS) Version 4 Minor Version 2 Protocol, 201001, PROPOSED STANDARD)](https://tools.ietf.org/html/rfc7862) | Updated by [RFC8178](https://tools.ietf.org/html/rfc8178) -- which refers back to [RFC5661](https://tools.ietf.org/html/rfc5661).

# configuration
## [exports](../blob/master/nfs/exports)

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

## [idmapd.conf](../blob/master/nfs/idmapd.conf)
### enable or disable
| role | modprobe.d | kernel parameter | verify
| ---- | ---------- | ---------------- | ------
| server | [/etc/modprobe.d/nfsd.conf](../blob/master/nfs/modprobe.d/nfsd.conf) | `nfsd.nfs4_disable_idmapping=<0, 1>` | `cat /sys/module/nfsd/parameters/nfs4_disable_idmapping` -> `<N, Y, "No such file or directory">`
| client | [/etc/modprobe.d/nfs.conf](../blob/master/nfs/modprobe.d/nfs.conf) | `nfs.nfs4_disable_idmapping=<0, 1>` | `cat /sys/module/nfs/parameters/nfs4_disable_idmapping` -> `<N, Y, "No such file or directory">`

Enabling `idmapping` on client may require explicitly declaring the kernel parameter `nfs.nfs4_disable_idmapping=0` because enabling `idmapping` in [/etc/modprobe.d/nfs.conf](../blob/master/nfs/modprobe.d/nfs.conf) may not have any effect.
> See [answer](https://unix.stackexchange.com/a/410131/212827) to question [archlinux netboot diskless node/system, systemd on NFS (v4) fails, rpc.idmapd -- user212827 -- asked Dec 8 at 16:21](https://unix.stackexchange.com/questions/409768/archlinux-netboot-diskless-node-system-systemd-on-nfs-v4-fails-rpc-idmapd)

| enabled | disabled | enabled and Kerberos
| ------- | -------- | --------------------
| [FAIL](https://unix.stackexchange.com/questions/409768/archlinux-netboot-diskless-node-system-systemd-on-nfs-v4-fails-rpc-idmapd) | [SUCCESS](https://unix.stackexchange.com/questions/409768/archlinux-netboot-diskless-node-system-systemd-on-nfs-v4-fails-rpc-idmapd) | NO TEST

## Kerberos
## [nfs.conf](../blob/master/nfs/nfs.conf)
## nfs-common.conf
Not necessary.

# troubleshooting
> [archlinux netboot diskless node/system, systemd on NFS (v4) fails, rpc.idmapd -- user212827 -- asked Dec 8 at 16:21](https://unix.stackexchange.com/questions/409768/archlinux-netboot-diskless-node-system-systemd-on-nfs-v4-fails-rpc-idmapd)

| test | example |
| ---- | ------- |
| What is communicated between the server and client? | Run `rpc.idmapd -fvvv` on a separate `tty` to capture to the foreground in the terminal all communications from a client with the server `rpc.idmapd`.
| Has the client establish a connection to the server? | `ss -ntp \| grep 2049`
| What are all the keys currently in the keyring used to cache ID mapping results? | `# nfsidmap -l` -> `nfsidmap: '.id_resolver' keyring was not found.`
| What directories are exported? | `# showmount -e 192.168.0.101` -> `Export list for 192.168.0.101: ... `
| What is the `UID` for `username`? | `$ id -u root` -> `0`
| What is the `username` for `UID`? | `$ id -un 0` -> `root` or `getent passwd 0` -> `root:x:0:0:root:/root:/bin/bash`
| What is the system's effective NFSv4 domain name? | `# nfsidmap -d` -> `localdomain`

| error | cause | remedy
| ----- | ----- | ------
| `exportfs[1092]: exportfs: Failed to resolve [hostname]` | | Add `hostname` to [/etc/hosts](../blob/master/hosts), for example, `192.168.1.2  localhost.localdomain  hostname`.
| `Failed to start GSSAPI Proxy Daemon.` | | Define [/etc/idmapd.conf](../blob/master/nfs/idmapd.conf).
| `mount.nfs: Protocol not supported` | Attempting to mount [NFS exports](#exports) in the path of the `NFS root`, for example, if `export "/srv"` and `export "/srv/x"` then `mount <IP>:/srv/x`. | Mount the relative path `mount <IP>:/x`.
| `NFS4ERR_BADOWNER (Error Code 10039)` | This error is returned when an owner or owner_group attribute value or the who field of an ACE within an ACL attribute value cannot be translated to a local representation. [RFC7530](https://tools.ietf.org/html/rfc7530), [RFC5661](https://tools.ietf.org/html/rfc5661), [RFC7862](https://tools.ietf.org/html/rfc7862). | 
| `NFS4ERR_SYMLINK (Error Code 10029)` | The current filehandle designates a symbolic link when the current operation does not allow a symbolic link as the target. [RFC7530](https://tools.ietf.org/html/rfc7530), [RFC5661](https://tools.ietf.org/html/rfc5661), [RFC7862](https://tools.ietf.org/html/rfc7862). | 
| `NFS4ERR_NOENT (Error Code 2)` | This indicates no such file or directory. The file system object referenced by the name specified does not exist. | The error could be expected. The current filehandle is assumed to refer to a regular directory a named attribute directory. `LOOKUPP` assigns the filehandle for its parent directory to be the current filehandle. If there is no parent directory, an `NFS4ERR_NOENT` error must be returned. Therefore, `NFS4ERR_NOENT` will be returned by the server when the current filehandle is at the root or top of the server's file tree. [RFC7530](https://tools.ietf.org/html/rfc7530), [RFC5661](https://tools.ietf.org/html/rfc5661), [RFC7862](https://tools.ietf.org/html/rfc7862).
| `rpc.idmapd: Skipping configuration file "/etc/idmapd.conf": No such file or directory.` | | Define [/etc/idmapd.conf](../blob/master/nfs/idmapd.conf).

## `rpc.idmapd -fvvv`

| error | cause | remedy
| ----- | ----- | ------
| `nss_getpwnam: name '0' does not map into domain` | | 
| `nss_getpwnam: name 'root@domain.com' does not map into domain 'localdomain'` | The username is known to the client but not known to the server, or the `idmapd` domain name is set differently on the client than it is on the server. | Ensure that `username` and [/etc/idmapd.conf](../blob/master/nfs/idmapd.conf) `Domain = ` are the same on server and client.
| `nss_getpwnam: name 'root@domain.com' does not map into domain 'localdomain'` | The username is known to the client but not known to the server, or the `idmapd` domain name is set differently on the client than it is on the server. | [Disable idmapping](#enable-or-disable).
| `rpc.idmapd: nss_getpwnam: name '0' domain 'localdomain': resulting localname '(null)'` | The DNS is not set or is returning `NULL`, or the [/etc/idmapd.conf](../blob/master/nfs/idmapd.conf) `Domain = ` variable is not set. | 
| `Server : (group) id "190" -> name "nobody"` | The [idmapping](#idmapdconf) domain is not the same for the server and client. | 

