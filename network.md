# configuration
## ARP
## device
## DNS
* [/etc/resolvconf.conf](../blob/master/resolvconf.conf)
## gateway
## IP
### port
### subnet
# troubleshooting
Given:
* [/etc/hosts](../blob/master/hosts)
* [/etc/resolveconf.conf](../blob/master/resolveconf.conf)
* [/etc/netctl/wan.static](../blob/master/systemd/netctl/wan.static)
* [/etc/netctl/lan.static](../blob/master/systemd/netctl/lan.static)

| test | example
| ---- | -------
| What is the current host's `FQDN`? | `$ hostname -f` -> `nd1.localdomain`
| What is the current host's `IP`? | `$ hostname -i` -> `192.168.0.101 192.168.1.101 192.168.2.101`
| What is the corresponding `hostname` to `IP`? | `$ getent hosts 192.168.0.101` -> `192.168.0.101 nd1.localdomain server servernd1`
| What is the corresponding `IP` to `hostname`? | `$ getent ahosts client1` -> `192.168.1.102 STREAM client1.localdomain ...`
| Is the `IP` reachable? | `$ ping -c 3 192.168.0.101` -> `... 3 packets transmitted, 3 received, 0% packet loss, time 2023ms`
| Is the `IP` reachable through the `DNS`? | `$ ping -c 3 server.localdomain` -> `... 3 packets transmitted, 3 received, 0% packet loss, time 2017ms`

