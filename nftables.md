# Net Filter Table

| command | example | comment
| ------- | ------- | -------
| List current parsed and loaded rules. | `nft list ruleset` |
| Parse and load [/etc/nftables.conf](../blob/master/fhs/etc/nftables.conf). | `systemctrl start nftables` |

# Data structure
## Set

```
define wan_ipv4 = 192.168.0.1

set lan_ipv4 {
  type ipv4_addr
  flags interval
  elements = { $wan_ipv4, 192.168.1.101-192.168.1.199 }
}

table ip filter {
  chain input {
    ip saddr @wan_ipv4
  }
}
```


# Debug
Show syntax errors on failure to start nftable service:
* `systemctrl status nftables`

Log errors:
* `log prefix "[nftables] Inbound Denied: " flags all counter drop`
* `journalctl -k | grep "Inbound Denied: "`

