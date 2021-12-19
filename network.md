# Configuration

* [DNS](dns)

## ARP
* [ip](ip#arp)

| command | example 
| ------- | -------
| send request | `$ arping -I enp4s0 -c 3 192.168.1.1`
| find duplicate IP | `$ arping -D -I <NETWORK DEVICE> -c 3 192.168.2.1`
| ip neighbor | `$ ip n`


## Device
| command | example 
| ------- | -------
| list USB devices (verbose) | `$ lsusb -v`
| list PCI devices with kernel driver | `$ lspci -k`
| list network interfaces | `$ ls -la /sys/class/net/` -> `eno1 -> ../../devices/pci0000:0`
| list network interfaces (systemd, networkd) | `$ networkctl list`
| list wireless interfaces | `$ iw dev`
| MAC address for interface | `$ cat /sys/class/net/eno1/address`

## Gateway
* [ip](ip)
* [netctl](netctl)


`0.0.0.0/1` overrides the default gateway `0.0.0.0/0`.

`0.0.0.0/1` covers IP addresses `0.0.0.0`..`127.255.255.255`
`128.0.0.0/1` covers IP addresses `128.0.0.0`..`255.255.255.255`

Together the cover all of `0.0.0.0/0`


## IP
* [ip](ip)
* [netctl](netctl)

### Subnet
> The addresses 192.168.1.2 and 192.168.2.1 cannot talk to each other if ... [the] subnet [is] 255.255.255.0. ... . ... [declare] the subnet mask to 255.255.0.0 or change the IP address of the 192.168.2.1 machine to 192.168.1.1 ... . ... Ethernet devices made in the last 10 or so years support auto MDI-X which eliminates the need for a crossover cable. [Answer by Bert May 31 '14 at 16:30](https://askubuntu.com/a/474962) to question [How to connect two ubuntu computers with ethernet cable](https://askubuntu.com/questions/474939/how-to-connect-two-ubuntu-computers-with-ethernet-cable/474962#474962).

## Port
| command | example
| ------- | -------
| list processes (`p`) listing (`l`) on numerical (`n`) ports for TCP (`t`) and UDP (`u`) | `ss -ltunp`

# Debug
For the return values in the examples, given:
* [/etc/hosts](../blob/master/fhs/etc/hosts)
* [/etc/resolveconf.conf](../blob/master/fhs/etc/resolvconf.conf)
* [/etc/netctl/wireless.static](../blob/master/fhs/etc/systemd/netctl/wireless.static)
* [/etc/netctl/ethernet.static](../blob/master/fhs/etc/systemd/netctl/ethernet.static)

| test | example
| ---- | -------
| What is the current host's `FQDN`? | `$ hostname -f` -> `nd1.localdomain`
| What is the current host's `IP`? | `$ hostname -i` -> `192.168.0.101 192.168.1.101 192.168.2.101`
| What is the corresponding `hostname` to `IP`? | `$ getent hosts 192.168.0.101` -> `192.168.0.101 nd1.localdomain server servernd1`
| What is the corresponding `IP` to `hostname`? | `$ getent ahosts client1` -> `192.168.1.102 STREAM client1.localdomain ...`
| Is the `IP` reachable? | `$ ping -c 3 192.168.0.101` -> `... 3 packets transmitted, 3 received, 0% packet loss, time 2023ms`
| Is the `IP` reachable through the `DNS`? | `$ ping -c 3 server.domain` -> `... 3 packets transmitted, 3 received, 0% packet loss, time 2017ms`

| error | cause | remedy
| ----- | ----- | ------
|  `Code 1 "Unspecific Reason" "We don’t know what’s wrong"`<br/>`Nov 29 01:16:37 <hostname> kernel: <WIRELESS DEVICE>: authenticate with <MAC ADDRESS>`<br/>`Nov 29 01:16:37 <hostname> kernel: <WIRELESS DEVICE>: send auth to <MAC ADDRESS> (try 1/3)`<br/>`Nov 29 01:16:37 <hostname> kernel: <WIRELESS DEVICE>: authenticated`<br/>`Nov 29 01:16:37 <hostname> kernel: <WIRELESS DEVICE>: associate with <MAC ADDRESS> (try 1/3)`<br/>`Nov 29 01:16:37 <hostname> kernel: <WIRELESS DEVICE>: RX AssocResp from <MAC ADDRESS> (capab=0x431 status=0 aid=4)`<br/>`Nov 29 01:16:37 <hostname> kernel: <WIRELESS DEVICE>: associated`<br/>`Nov 29 01:16:38 <hostname> kernel: <WIRELESS DEVICE>: Limiting TX power to 20 (20 - 0) dBm as advertised by <MAC ADDRESS>`<br/>`Nov 29 01:16:38 <hostname> kernel: <WIRELESS DEVICE>: deauthenticating from <MAC ADDRESS> by local choice (Reason: 1=UNSPECIFIED)`<br/> | unknown | [pinging?](https://forums.gentoo.org/viewtopic-p-7192006.html#7192006) Cannot confirm whether the connection worked or the ping caused the connection to work. The `ip addr` did not show an assigned IPv4 address for <WIRELESS DEVICE>, however, an attempt to test the connection with `ping -c 3 8.8.8.8` resulted in success.
| `RTNETLINK answers operation not possible due to RF-kill` | | `rfkill unblock all`

## Traffic
* `tcpdump -i <NETWORK INTERFACE>eth0 -nn -s<INTEGER>0 -v -A port <PORT>80`
  * Do not resolve hostname (`-n`) and port name (`-nn`).
  * Decode package as Ascii (`-A`).
  * Truncate the "snap" length of the package "snaplen" (`-s`), where `0` represents the default value of `262144` bytes.
  * Filter packages that are not TCP (`tcp` or `proto 6`).
  * Filter packages that are not UDP (`udp` or `proto 17`).
  * The `host` parameter captures all incoming and outcoming traffic to host. The parameters `src` and `dst` captures traffic to and from the host respectively.

# Wireless
* `iw` [Linux Wireless](https://wireless.wiki.kernel.org/en/users/documentation/iw)

| command | example 
| ------- | -------
| scan internet Access Points | `# iw dev <DEVICE> scan \| less`
| link status | `$ iw dev <DEVICE> link`

## `wpa_supplicant`

`wpa_supplicant -B -D nl80211,wext -i <device> -c <(wpa_passphrase "SSID" "key")`
* `-B` run daemon in the background
* `-D` driver name (can be multiple drivers: nl80211,wext)
* `-i` interface name
* `-c` configuration file

| error | cause | remedy
| ----- | ----- | ------
| `Error: Nexthop has invalid gateway.` | The network interface assigned to be the Gateway has no associated IP. |
| `Failed to connect to non-global ctrl_ifname: wlp0s0 error: No such file or directory` | | Add `ctrl_interface=/var/run/wpa_supplicant` in the beginning of the [/etc/wpa_supplicant/default.conf](../blob/master/fhs/etc/wpa_supplicant/default.conf).

### Gotcha
Observed in `Zsh`. If password contains `\x` or `$x` then `wpa_passphrase` will interpret `\x` as escaped and `$x` as a variable and print its value. Escape all special characters, that is, `\\x` and \$x`.
