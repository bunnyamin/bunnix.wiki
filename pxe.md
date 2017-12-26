# PXE (Preboot Execution Environment)

| error | cause
| ----- | ------
| `PXE-E11: ARP timeout`<br/>`PXE-E11: ARP timeout`<br/>`PXE-E38: TFTP cannot open connection`<br/>`PXE-M0F: Exiting Intel PXE ROM.` | The network is not correctly configured.
| `PXE-E51: No DHCP or proxyDHCP offers were received.`<br/>`PXE-M0F: Exiting Intel OXE ROM.` | The [DHCP server](dhcpd) is not running or configured to serve connections.
| `PXE-T01: File not found`<br/>`PXE-E3B: TFTP Error - File not found`<br/>`PXE-M0F: Exiting Intel PXE ROM.` | The file cannot be found relative to the [TFTP](tftp#directory) directory as root.
| `PXE-T01: File not found`<br/>`PXE-E3B: TFTP Error - File not found`<br/>`PXE-M0F: Exiting Intel PXE ROM.` | The [DHCP server](dhcpd) is not running or configured to serve connections.




