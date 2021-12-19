# nftables

| command | example | comment
| ------- | ------- | -------
| List current parsed and loaded rules. | `nft list ruleset` |
| Parse and load [/etc/nftables.conf](../blob/master/fhs/etc/nftables.conf). | `systemctrl start nftables` |

Debug

`log prefix "[nftables] Inbound Denied: " flags all counter drop`
`journalctl -k | grep "Outbound Denied: "`

syntax errors `systemctrl status nftables`