# address
| command | example | comment
| ------- | ------- | -------
| add static | `# ip addr add 192.168.1.1/24 dev <DEVICE>` | Before assigning IP address, ensure that device interface is [enabled](#device).
| add static, broadcast | `'# ip addr add 192.168.1.100/24 brd + dev <DEVICE>` | Automatically set the braodcast address. Before assigning IP address, ensure that device interface is [enabled](#device).
| delete | `# ip addr del 192.168.1.1/24 dev <DEVICE>`
| delete all | `# ip addr flush dev <DEVICE>`
| list addresses | `# ip addr show`

# ARP
| command | example
| ------- | -------
| add     | `ip neighbor add <IP> lladdr <MAC> dev <dev> nud permanent`
| delete  | `ip neigh[bor] del <IP> dev <dev>`

# broadcast
| command | example
| ------- | -------
| device  | `# ip addr add brd 192.168.0.255 dev <DEVICE>`

# device
| command | example
| ------- | -------
| enable  | `# ip link set <DEVICE> up`
| disable | `# ip link set <DEVICE> down`
| link status | `$ ip link [show] [DEVICE]`

# gateway
The `default` is an alias for `0.0.0.0/0`.
* `0.0.0.0/1` overrides the default gateway `0.0.0.0/0`.

| command | example | comment
| ------- | ------- | -------
| add gateway route | `# ip route add 192.168.0.1 dev <DEVICE>`
| add gateway route | `# ip route add default via 192.168.0.101 dev <DEVICE>`
| add gateway route | `# ip route add 192.168.0.0/24 via 192.168.0.101 dev <DEVICE>` | Access network `X` via gateway `Y` on Network interface device `Z`.

# route
| command | example
| ------- | -------
| list all routing tables | `# ip route show table all`
| list assigned routes | `# ip route show`
| remove route | `# ip route del <IP>/<CIDR>`

`netstat -rn`

## Subnet
> The addresses 192.168.1.2 and 192.168.2.1 cannot talk to each other if ... [the] subnet [is] 255.255.255.0. ... . ... [declare] the subnet mask to 255.255.0.0 or change the IP address of the 192.168.2.1 machine to 192.168.1.1 ... . ... Ethernet devices made in the last 10 or so years support auto MDI-X which eliminates the need for a crossover cable. [Answer by Bert May 31 '14 at 16:30](https://askubuntu.com/a/474962) to question [How to connect two ubuntu computers with ethernet cable](https://askubuntu.com/questions/474939/how-to-connect-two-ubuntu-computers-with-ethernet-cable/474962#474962).

# error, problem, troubleshooting

| error | remedy
| ----- | ------
| `NextHop device not up` | The device interface is not up; [enable device](#device).
