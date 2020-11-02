Setting up IPSEC on Packet Tracer (with the starter PT file)
Make sure the public IPs of the Champlain and Middlebury routers can ping each other. Do this via a default route.

`(config)# ip route 0.0.0.0 0.0.0.0 {next-hop ip}`

### For EACH router:

### Create an access-list with the two networks you want to connect.

`(config)# access-list {number > 100} permit ip {prvt local network} {wildcard for prvt local network} {prvt remote network} {wildcard for prvt remote network}`

In the case of the lab, on the Champlain router it looked like:

`(config)# access-list 176 permit ip 172.16.84.0 0.0.0.255 192.168.25.0 0.0.0.255`

### Create the ISAKMP Policy

`(config)# crypto isakmp policy {number}` (LAB: `policy 10`)

`(config-isakmp)#`:
* `encryption aes 256`
* `authentication pre-share`
* `group 5`
* `exit`

`(config)# crypto isakmp key {enter phrase} address {public IP of remote network}` (LAB: `key Net330` `address 140.230.18.2`)

### Configure IPsec policy

`(config)# crypto ipsec transform-set {set name} esp-aes esp-sha-hmac` (LAB: `transform-set VPN-SET`)

`(config)# crypto map {set name} {isakmp policy #} ipsec-isakmp` (LAB: `map VPN-MAP 10`)

`(config-crypto-map)#`:
* `description VPN connection to {enter target}` (LAB: `Middlebury`)
* `set peer {public IP of remote network}` (LAB: `140.230.18.2`)
* `set transform-set {Name of IPsec transform-set}` (LAB: `VPN-SET`)
* `match address {access-list #}` (LAB: `address 176`)
* `exit`

### Attach crypto map to the outgoing interface

`(config)# int fa0/0` (Or whatever the interface is)

`(config-if)# crypto map {map name}` (LAB: `VPN-MAP`)

### Notes

Use `# sh crypto ipsec sa` after pinging between the two now-connected networks to see that it worked (or if it didn't work).