# DHCPD (Dynamic Host Configuration Protocol Daemon)

| test | example
| ---- | -------
| Is the configuration file valid? | `$ /usr/bin/dhcpd -t -f /etc/dhcpd.conf`

| error | remedy
| ----- | ------
| `No subnet declaration for [dev] (no IPv4 addresses). ** Ignoring requests on [dev]. If this is not what you want, please write a subnet declaration in your dhcpd.conf file for the network segment to which interface [dev] is attached. ** Not configured to listen on any interfaces! exiting.` | Assign a static IP to the referenced device `interface <device>;` in [dhcpd.conf](../blob/master/dhcpd.conf).

## [/etc/dhcpd.conf](../blob/master/dhcpd.conf)
