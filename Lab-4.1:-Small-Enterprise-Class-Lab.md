Came here for troubleshooting?

* Is VLAN 1 activated?
* Re-Check your static IPs
* Is IP helper-address activated?
* Are all of the devices turned on?
* Do the ports have the correct mode (access vs trunk) and are they connected properly?
* Are they the correct cables?
* Is the service turned on?

`enable`

`config t`

`interface vlan xxx` | `interface range FastEthernet 0/x-x`

`ip helper-address x.x.x.x`

`ip address {ip} {then netmask}`

`no shutdown` (for VLAN 1)

`switchport access vlan x` (for interface range)

_Advice for PT: Keep track of your static IPs_

**Walkthrough Time**

First, plan the subnet scheme (as it says in the lab of course).

I used the following:

Subnet Name | NetAddress | NetMask | VLAN | Host Ranges | Default Gateway | DHCP Pool Ranges

Clinic | 10.10.0.0  | /23 | VLAN 100 | 0.1 - 1.254 | 0.1 | 0.20 - 1.75

Visitor | 10.10.2.0 | /23 | VLAN 120 | 2.1 - 3.254 | 2.1 | 2.20 - 3.75

Office | 10.10.4.0 | /23 | VLAN 140 | 4.1 - 5.254 | 4.1 | 4.20 - 5.75

Default Subnet | 10.10.6.0 | /24 | VLAN 1 | 6.1 - 6.254 | 6.1 | 6.20 - 6.200

Counseling | 10.10.7.0 | /24 | VLAN 160 | 7.1 - 7.254 | 7.1 | 7.20 - 7.200

After this, I designed the layout. In an orderly pyramid form, the top starts with the Border Layer, which includes the single Hospital Router (3560 Switch).

The Core Layer has the Core switches (2960s).
* North Core
* South Core
* Data Center Core 

The Core Layer also has 2 servers, both of which are connected to the Data Center Core switch.

The Edge layer has: 

* North Wing switch, connected to the North Core. 
* South Wing switch, connected to the South Core. 
* Counseling Center switch, connected to the South Core. 

These are also 2960s. Connect the core switches to the hospital router via the dotted path. The core switches then connect to the edge switches with the same path. Only Edge devices connect to switches with copper straight-through cables.

On the router, enable routing via `ip routing` in the CLI. Add the VLANs to the router database. Add the IP addresses to the VLAN interfaces. `enable` >> `config t` >> `interface VLAN xxx` >> `ip address {ip} {netmask}`. **The router connects to the core switches via trunk ports**.

**Don't forget to turn on VLAN 1 on the router**

Configure the North Core switch by adding the VLANs like on the router. **The core switches also connect to the edge switches via trunk ports**.

Configure the North Wing switch by assigning 6 ports for Clinic, 4 for Visitor, and 6 for Office. 

`interface range FastEthernet 0/x-x`

`switchport access vlan x`

Add a few clients with a minimum of one per VLAN just for testing. They use copper straight-through. Duplicate those as well for South Wing.

Now hold down `ctrl` (it's `ctrl` on Windows 10) and then click and drag the NC switch and the NW switch. This will create an exact duplicate of the switch (configurations included). Rename the clones to South Core and South Wing respectively.

The Data Center Core switch does not need much configuring. Connect it to the router via copper dotted path (I don't remember what it's called). 

Make sure the DHCP and DNS servers are connected to the DCC switch via their dotted paths. Assign the DHCP server an address from the Default Subnet, and do the same for DNS. Turn on the DHCP service and add the serverPools.

The required input info is:
* Pool Name
* Default Gateway
* Starting IP Address (for hosts)
* Net-Mask for subnet
* Max number of hosts
* DNS IP

**Go to the router and make sure each VLAN has the `ip helper-address` set up with the DHCP ip.**

Go to the DNS Server and turn on the DNS services. This will be much more simple as you're manually adding records. Add the DHCP server as a record (mine was dhcp.ten.com) and then also the DNS server as a record (dns.ten.com). 

Go to the clients and change them to DHCP. 