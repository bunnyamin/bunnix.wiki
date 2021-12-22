# Net Filter Table

| command | example | comment
| ------- | ------- | -------
| List current parsed and loaded rules. | `nft list ruleset` |
| Parse and load [/etc/nftables.conf](../blob/master/fhs/etc/nftables.conf). | `systemctrl start nftables` |

# Debug
Show syntax errors on failure to start nftable service:
* `systemctrl status nftables`

Log errors:
* `log prefix "[nftables] Inbound Denied: " flags all counter drop`
* `journalctl -k | grep "Inbound Denied: "`

