To set up a DHCP Server:

Go into the Services Tab, turn on the DHCP Service >> Name the pool appropriately. Provide the default gateway of the subnet, the netmask, the starting IP of the hosts, and the number of hosts (that can fit). Click Add. Click save. Make sure the DHCP Server's IP is on the appropriate subnet.

serverPool is the default pool (and was used for the MGMT VLAN (VLAN 1)). It can't be deleted. This pool is used to connect the servers to the rest of the subnets. Set the serverPool's IP to the VLAN 1 subnet.

Go to the router and in the CLI, do `enable` >> `config t` >> and then `interface vlan XXX`. Then put in `ip helper-address {DHCP ip}`.

