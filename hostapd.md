
# Requirements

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
device must support a valid interface combination. For example:
```
        # 2048 "managed" (clients)?, eight AP, one type of P2P, together total 2048 on one [the same] channel.
        valid interface combinations:
                 * #{ managed } <= 2048, #{ AP, mesh point } <= 8, #{ P2P-client, P2P-GO } <= 1,
                   total <= 2048, #channels <= 1, STA/AP BI must match

        # One "managed" (client), one AP, together total 2 on one [the same] channel.
        valid interface combinations:
                 * #{ managed } <= 1, #{ AP } <= 1, total <= 2, #channels <= 1

```

According to the Arch Linux Wiki [Software access point](https://wiki.archlinux.org/title/Software_access_point):
* "The constraint #channels <= 1 means that your software AP must operate on the same channel as your Wi-Fi client connection; see the channel setting in hostapd.conf below."
* Two separate virtual interfaces are necessary.

Regarding the requirement of two separate virtual interfaces. For the current
setup only one virtual interface was necessary. The one for the AP. The
interface to the physical device could still be used for accessing the Internet.

# Configuration
* [regulatory](https://man.archlinux.org/man/regulatory.bin.5.en)

Remember number of "stations" allowed. Any additional device attempting to connect
is going to fail and may not report the cause is exhausted availability of stations.

## Microsoft Windows compatibility
* [\[FIXED\] Hostapd Access Point doesn't work with Windows](https://forums.raspberrypi.com/viewtopic.php?t=308471&sid=09d3dd14a7bba13e7dd40b5f78151007)
A Microsoft windows operative system may have problem with connecting to Host AP.

```
# Disable EAP - Fix for Windows 10
ieee8021x=0
eap_server=0
```

# `systemd-networkd`
1. List available physical devices.
   * `iw phy` or `iw list`
2. Create a virtual network interface for the AP from the physical device.
   * Wireless [/etc/systemd/network/03-wlv0.netdev](../blob/master/fhs/etc/systemd/network/03-wlv0.netdev)
3. Create a network interface for the AP: [/etc/systemd/network/30-ap.network](../blob/master/fhs/etc/systemd/network/30-ap.network)
   * The `UseDNS=true` takes DNS from the DHCP server.
4. Create the network for designating addresses requested through the AP: [/etc/dhcpd.conf](../blob/master/fhs/etc/dhcpd.conf)
5. If necessary, create a virtual network interface for the "station" from the physical device.

The order of the files for devices in `/etc/systemd/network/` has not been tested. The following worked:
* `00-mac-wireless.link`
* `01-mac-ethernet.link`
* `10-wlv0ap.netdev`
* `11-wlv0station.netdev`
* `20-wireless.netdev`
* `21-wlv0ap.netdev`
* `22-wlv0station.netdev`
* `30-ethernet.netdev`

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
* Notice that channel is set to `0`. It activates ACS (Automatic Channel Selection).
  It requires that ACS was enabled during compilation otherwise the channel `0` cannot be found.
  An incorrect channel prevents initializing of service.
3. Ensure that the `/usr/lib/systemd/system/hostapd.service ` starts after `network-online.target`.
* `systemctl enable --now hostapd`

# Debug
Start `hostapd` with all debug messages (`-dd`). If the program cannot start
then it exists after failure otherwise if the program starts successfully then
stop it with `Ctrl+C`.
* `hostapd -dd /etc/hostapd/hostapd.conf`

Information about the device:
* `iw <INTERFACE> info`

Information about connected stations:
* `hostapd_cli all_sta`
* `arp -a -n <MAC>` to retrieve hostname

# Error, problem, troubleshooting
| Event | Error | Cause | Remedy
| ----- | ----- | ----- | ------
| `hostapd` | `ACS was disabled on your build, rebuild hostapd with CONFIG_ACS=y or set channel` |  | Manually set a channel.
| `hostapd` | `<INTERFACE>: IEEE 802.11 Configured channel (0) not found from the channel list of current mode (2) IEEE 802.11a` |  | Select a channel from the `mode=2` selection.
| `hostapd_cli` | `Could not connect to hostapd - re-trying` | Cannot find the Unix domain socket to connect to HostapD. | Define the variable `ctrl_interface=/var/run/hostapd` in `hostapd.conf`.
| Connecting to the Host AP | `SME: Authentication request to the driver failed` | | The connecting computer had its own HOST AP running. After disabling it the error disappeared and a connection was established.
| Waiting for connections | `hostapd[511]: handle_probe_req: send failed`


If connecting to AP but no IP addresses are provided then the problem may be
that no DHCP server is not assigned.

## Errors related to invalid channel selection
If the channel selection is invalid or cannot be determined the `hostapd`
is deactivated with error. For example:

```
...
wlv1ap: ACS-STARTED
ACS: Unable to collect survey data
ACS: All study options have failed
Interface initialization failed
wlv1ap: interface state ACS->DISABLED
wlv1ap: AP-DISABLED
ACS: Possibly channel configuration is invalid, please report this along with your config file.
ACS: Failed to start
wlv1ap: AP-DISABLED
hostapd_free_hapd_data: Interface wlv1ap wasn't started
nl80211: deinit ifname=wlv1ap disabled_11b_rates=0
wlv1ap: interface state DISABLED->DISABLED
wlv1ap: interface state DISABLED->DISABLED
wlv1ap: AP-DISABLED
wlv1ap: CTRL-EVENT-TERMINATING
hostapd_free_hapd_data: Interface wlv1ap wasn't started
hostapd.service: Deactivated successfully.
```
