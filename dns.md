#  GlibC
Changes to [/etc/resolv.conf](../blob/master/fhs/etc/resolv.conf) seem to take
effect immediatly.

# NSCD (Name service cache daemon)
[LDAP wiki NSCD](https://ldapwiki.com/wiki/NSCD)
>NSCD doesn't know anything about the underlying protocols for a service. This
>also means, that if you change /etc/resolv.conf for DNS queries, nscd will
>continue to use the old one if you have configured /etc/nsswitch.conf to use
>DNS for host lookups. In such a case, you need to restart NSCD.
* Shutdown the server:
* `nscd -K`
* Start the server:
* `nscd`

# openresolv
Openresolv is a program to manage [/etc/resolv.conf](../blob/master/fhs/etc/resolv.conf).
In particular, enabling multiple processes to write to [/etc/resolv.conf](../blob/master/fhs/etc/resolv.conf)-

The command `resolvconf -u` creates and overwrites [/etc/resolv.conf](../blob/master/fhs/etc/resolv.conf)
with provided configuration in [/etc/resolvconf.conf](../blob/master/fhs/etc/resolvconf.conf).

# SystemD resolved service
SystemD-resolved is a SystemD service to provides network name resolution to
local applications.

Enable and start service:
* `systemctl enable systemd-resolved.service`
* `systemctl start systemd-resolved.service`

Configuration file for DNS:
* `/etc/systemd/resolved.conf`

Disable Fallback DNS in `/etc/systemd/resolved.conf`:
* `FallbackDNS=`

Information about DNS:
* `resolvectl`
* `resolvectl query name.domain`
* `systemd-resolve --status`
* `systemd-resolve --statistics`

Flush DNS cache
* `systemd-resolve --flush-cache`

# Errors, problems, troubleshooting

| error | cause | remedy
| ----- | ----- | ------
| `Could not resolve host` | | Analyze the `resolv.conf` and `resolvconf.conf` files.
| `Failed to get global data: Unit dbus-org.freedesktop.resolve1.service not found.` | `systemd-resolved.service` is not started. |

