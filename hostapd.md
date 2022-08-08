
# Necessary requirements

The wireless network device must support operation mode AP:
```
$ iw list
Wiphy phy0
...
        Supported interface modes:
                 * IBSS
                 * managed
                 * AP
                 * AP/VLAN
                 * monitor
                 * mesh point
                 * P2P-client
                 * P2P-GO
                 * outside context of a BSS
...
```

To use the wireless device both as a client and AP at the same time, the network
device must support a valid interface combination:
```
$ iw list
Wiphy phy0
...
        valid interface combinations:
                 * #{ managed } <= 2048, #{ AP, mesh point } <= 8, #{ P2P-client, P2P-GO } <= 1,
                   total <= 2048, #channels <= 1, STA/AP BI must match
...
```

According to the Arch Linux Wiki [Software access point](https://wiki.archlinux.org/title/Software_access_point):
* "The constraint #channels <= 1 means that your software AP must operate on the same channel as your Wi-Fi client connection; see the channel setting in hostapd.conf below. "
* Two separate virtual interfaces are necessary.

Regarding the requirement of two separate virtual interfaces. For the current
setup only one virtual interface was necessary. The one for the AP. The
interface to the physical device could still be used for accessing the Internet.

# `systemd-networkd`
1. Create a virtual network interface: [/etc/systemd/network/03-wlv0.netdev](../blob/master/fhs/etc/systemd/network/03-wlv0.netdev)
* Available physical devices can be listed with `iw phy` or `iw list`.

2. Create a network interface: [/etc/systemd/network/30-ap.network](../blob/master/fhs/etc/systemd/network/30-ap.network)
* The `UseDNS=true` takes DNS from the DHCP server.

3. Create the network for designating addresses requested through the AP: [/etc/dhcpd.conf](../blob/master/fhs/etc/dhcpd.conf)
```
subnet 192.168.99.0 netmask 255.255.255.0 {
  interface wlv0;

  # Gateway
  option routers 192.168.99.1;

  # DNS
  option domain-name-servers 0.0.0.1, 0.0.0.2;

  # Available
  range 192.168.99.2 192.168.99.253;
  option broadcast-address 192.168.99.254;
}
```
4. Create the configuration for HostAP: [/etc/hostapd/hostapd.conf](../blob/master/fhs/etc/hostapd/hostapd.conf)
* Notice that bridge is disabled; using NAT.
* Notice that channel is set to `0`. Incorrect value could prevent initializing of service.
3. Ensure that the `/usr/lib/systemd/system/hostapd.service ` starts after `network-online.target`.
* `systemctl enable --now hostapd`


# Debug, errors, problems, troubleshooting
| Event | Error | Cause | Remedy
| ----- | ----- | ----- | ------
| `hostapd_cli` | `Could not connect to hostapd - re-trying` | Cannot find the Unix domain socket to connect to HostapD. | Define the variable `ctrl_interface=/var/run/hostapd` in `hostapd.conf`.

