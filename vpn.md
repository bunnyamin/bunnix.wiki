# vpn
## NordVPN
### Linux CLI
#### Basic usage
* Connect to NordVPN server:
  * `nordvpn <connect, c> [[country]/[server]/[country_code]/[city] or [country] [city]]`
* Connect to or reconnect to a new random server:
  * `nordvpn connect`
* Disconnect from NordVPN server:
  * `nordvpn disconnect`
* Connection status:
  * `nordvpn status`
#### Arch linux
##### Installation
1.  Download the latest [debian package](https://repo.nordvpn.com/deb/nordvpn/debian/pool/main/).
2.  [Unpack the debian package](dpkg).
3.  Control the data integrity of the package using [NordVPN public key](https://downloads.nordvpn.com/keys/pgp.pub).
    * The format of "Files:" in `_gpgbuilder` is `<md4> <sha1> <bytes> <file name>`.
4.  Extract `data.tar.gz`:
    * `var/lib/nordvpn/data`             to `/var/lib/nordvpn/`
    * `usr/bin/nordvpn`                  to `/usr/bin/`
    * `usr/sbin/nordvpnd`                to `/usr/bin/`
    * `usr/lib/systemd/system`           to `/usr/lib/systemd/system`
    * `usr/share/man/man1/nordvpn.1.gz`  to `/usr/share/man/man1/nordvpn.1.gz`
5.  Make the data directory immutable
    * `chattr -i /var/lib/nordvpn/data/*`
6.  Create `/usr/lib/sysusers.d/nordvpn-bin.conf` with content:
    * `g nordvpn - -`
7.  Create NordVPN group:
    * `groupadd -r nordvpn`
8.  Add relevatn users to group
    * `gpasswd -a <USER NAME> nordvpn`
9.  Reboot in order for the group to be created.
10. Enable and start the NordVPN daemon:
    * `systemctl enable nordvpnd`
    * `systemctl start nordvpnd`
11. Login to NordVPN with account email and password:
    * `nordvpn login --nordaccount`
##### NordLynx Wireguard configuration
1.  Install Arch Linux Wiregueard package `wireguard-tools`.
2.  The Wireguard protocol is implemented as "NordLynx". Enable it:
    * `nordvpn set technology nordlynx`
3.  Print information about the Wireguard configuration:
    * `wg`
##### Errors, problems, troubleshooting
* Logs `journalctl -u nordvpnd`

| error | example | remedy
| ----- | ------- | ------
| `Whoops! Something went wrong. Please try again. If the problem persists, contact our customer support.` | `nordvpn connect` or `nordvpn disconnect` | `rm /var/lib/nordvpn/data/settings.dat`and, or `rm -rf ~/.config/nordvpn`

#### Optional settings
* Add or remove to whitelist IP subnet addresses:
  * `nordvpn whitelist add subnet <x.y.z>.0`. For example, `192.168.1.0`.
  * `nordvpn whitelist remove subnet 192.168.1.0`
  * For example, if client computers are connected to the server computer via
  subnets.
* Add or remove to whitelist ports:
  * `nordvpn whitelist remove port 22`
  * `nordvpn whitelist add port 22`
* Enable autoconnect on boot:
  * `nordvpn set autoconnect on`
* Enable firewall:
  * `nordvpn set firewall on`
* Enable killswitch; requires that the firewall is enabled.
  * `nordvpn set killswitch on`
  * Conversely, to disable the killwitch first disable the firewall:
  * `nordvpn set killswitch off`
  * `nordvpn set firewall off`
  * If the firewall is enabled then: "... \[The\] NordVPN application sets up
    rules on your NF Tables. One of the consequences of this are closed ports -
    that is done for security reasons." NordVPN support, chat 2021-12-10.
    If the firewall interferes with NF Tables then disable the firewall.
* Assign or remove DNS IP addresses:
  * `nordvpn set dns 103.86.96.100, 103.86.99.100`
  * `nordvpn set dns off`
* Print current settings:
  * `nordvpn settings`
### Configure DNS
A correct configured DNS is important in order to prevent "DNS leaks". According
to NordVPN support (email 2021-12-12), the expected result should be:
* If IP from country X then DNS from country X.

The [NordVPN DNS servers](https://support.nordvpn.com/General-info/1047409702/What-are-your-DNS-server-addresses.htm)
are `103.86.96.100`, `103.86.99.100`.

The DNS could be configured with:
* The NordVPN program DNS setting
* [Glibc resolver](dns#glibc)
* [Systemd Resolved Service](dns#systemd-resolved-service)
* Routers connected to computer

#### Test
* The NordVPN support (email 2021-12-12) requested results from tests done with
  [DNS Leak test](https://dnsleaktest.com/results.html).
* For testing in terminal or console [DNS Leak Test](https://github.com/macvk/dnsleaktest)-

#### Case (2021-12-10) Glibc and router
* Assigning the nameservers to the NordVPN program DNS did not seem to be
  neither sufficent nor necessary, why it was set to `off`-
* The NordVPN program seems to automatically add the nameservers to
  [/etc/resolv.conf](../blob/master/fhs/etc/resolvconf.conf).
* However, I assigned explicitly assigned the nameservers
  * in [/etc/resolv.conf](../blob/master/fhs/etc/resolvconf.conf) as
  * `name_servers="10.5.0.2 103.86.96.100 103.86.99.100"`
  * and then updated  [/etc/resolv.conf](../blob/master/fhs/etc/resolvconf.conf)
    with `resolvconf -u`.
    * If error message `/usr/lib/resolvconf/libc: line 230: /etc/resolv.conf: Operation not permitted`
      then possibly because `nordvpn` locks [/etc/resolv.conf](../blob/master/fhs/etc/resolvconf.conf).
* The webbased DNS leak tests indicated that the DNS came from cloudflare.
  NordVPN support (email 2021-12-12) confirmed that they use neither CLoudflare
  nor any other third party DNS servers. That is, there was a DNS leak. Compare
  answer by [Cat](https://security.stackexchange.com/a/244764/247436)" (2021-02-
  13) to question [Does it make sense to use CloudFlare's DNS in addition to NordVPN?](https://security.stackexchange.com/questions/234565/does-it-make-sense-to-use-cloudflares-dns-in-addition-to-nordvpn/244764#244764)
  on Stackexhange Information Security.
* The source of the problem was that Firefox were configured to "Enable DNS over
  HTTPS". The default service provider is Cloudflare. Disabling DNS over HTTPS.
* The DNS leak tests indicated that the DNS came from NordVPN. However, they
  were not the same as the soruce of IP. That is, there weas a DNS leak.
* Two sources to the problem, both of which had to be adjusted.
  1. The local name server `192.168.0.1` caused the selection of unintended DNS
     servers, which was the reason to explicitly configure
     [/etc/resolvconf.conf](../blob/master/fhs/etc/resolvconf.conf).
  2. The computer was connected to a router with  the "Internet configuration"
     for DNS servers assigned to `0.0.0.0`, which caused the selection of DNS
     servers from the ISP provider. The value of the settings were changed to
     the NordVPN DNS servers.
All tests successful. If on a local network, perform the test both on the client
and the server computers.

### Configure [nftables](nftables)
The basic [/etc/nftables.conf](../blob/master/fhs/etc/nftables.conf) should
suffice with the following modifications:
1.  The forwording rules must allow packages from LAN intefrfaces to VPN inteface:
    * `iifname { "enp1s0", "enp2s0", ... } oifname "nordlynx" accept`
2.  Masquerade LAN to VPN traffic:
    * `iifname { "enp1s0", "enp2s0", ... } oifname "nordlynx" masquerade`
3.  Traffic from LAN to WAN should be disabled in order to prevent fallback to
    WAN on VPN failure.
