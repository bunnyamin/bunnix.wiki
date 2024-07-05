
* `iw` [Linux Wireless](https://wireless.wiki.kernel.org/en/users/documentation/iw)

| Command | Example
| ------- | -------
| Scan AP | `# iw dev <DEVICE> scan \| less`
| Scan AP with hidden SSID | `iw dev wlp0s0 scan ssid <hidden SSID>`
| Link status | `$ iw dev <DEVICE> link`
| Add interface |  `# iw dev <dev> interface add <name> type managed addr 12:34:56:78:ab:cd`
| Delete interface | `# iw dev <dev> del`
| Connect | `iw dev <DEVICE> connect <SSID>`
| Channel, list all | `iw <DEVICE> channels`
| Regulatory database, show | `iw reg get`

| Event | Error | Cause | Remedy
| ----- | ----- | ----- | ------
| `iw dev wlp0s0 connect` | `command failed: Operation already in progress (-114)` | Unknown |

