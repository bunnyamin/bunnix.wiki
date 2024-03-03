# Net Filter Tables

| Command | Example | Comment
| ------- | ------- | -------
| List current parsed and loaded rules. | `nft list ruleset` |
| Send variable to configuration file | `nft -D var1=value -D var2=1.2.3.4 -f /etc/nftables.conf` |
| Test configuration | `nft -cf /etc/nftables.conf` |

# Data structure
## Set

```
define wan_ipv4 = 192.168.0.1
define rng_ipv4 = 192.168.0.1-192.168.0.255

set lan_ipv4 {
  type ipv4_addr
  flags interval
  elements = { $wan_ipv4, $rng_ipv4, 192.168.1.101-192.168.1.255 }
}

table ip filter {
  chain input {
    ip saddr @wan_ipv4
  }
}
```

# Debug
Show syntax errors on failure to start NFTables service:
* `systemctrl status nftables`
* `systemctrl -xeu nftables`

Log errors:
* `log prefix "[nftables] Inbound Denied: " flags all counter drop`
* `journalctl -k | grep "Inbound Denied: "`

| Event | Error | Cause | Consequence | Remedy
| ----- | ----- | ----- | ----------- | ------
| `nft -D ...` | `Error: syntax error, options must be specified before commands` | | | Escape hyphens. That is, `nft \-D ...`

# Example
A setup where a default configuration is loaded at startup, before network is
up, and extended or replaced by another configuration after the network is up.
If the secondary configuration fails for any reason the default configuration is
always applied.

The default configuration lock downs all connections.
* [/etc/nftables.conf](../blob/master/fhs/etc/nftables/default.conf)

The configuration that extends or replaces the default configuration. It requires information about network IP addresses.
* [/etc/nftables.conf](../blob/master/fhs/etc/nftables/router.conf)

