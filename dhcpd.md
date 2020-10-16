# DHCPD (Dynamic Host Configuration Protocol Daemon)

| test | example
| ---- | -------
| Is the configuration file valid? | `$ /usr/bin/dhcpd -t -f /etc/dhcpd.conf`

| error | remedy
| ----- | ------
| `No subnet declaration for [device] (no IPv4 addresses). ** Ignoring requests on [device]. If this is not what you want, please write a subnet declaration in your dhcpd.conf file for the network segment to which interface [device] is attached. ** Not configured to listen on any interfaces! exiting.` | Assign a static IP to the referenced device `interface <device>;` in [dhcpd.conf](../blob/master/fhs/etc/dhcpd.conf).

## [/etc/dhcpd.conf](../blob/master/dhcpd.conf)
| parameter | example | comment
| --------- | ------- | -------
| `filename` | `filename "/netboot/grub/x86_64-efi/bootx64.efi";` | The path is appended to the directory provided for the [TFTP directory](tftp#directory), for example, if the [TFTP directory](tftp#directory) is `/srv/tftp/` then the the full path would be `/srv/tftp/netboot/grub/x86_64-efi/bootx64.efi`.
| `next-server` | `next-server 192.168.0.101;` | Declaring `next-server` should only be necessary if the [TFTP](tftp) is on another server than the server running the [DHCPD](dhcpd).