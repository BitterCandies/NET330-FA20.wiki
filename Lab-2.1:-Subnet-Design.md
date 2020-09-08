StuWireless | VLAN 200 | 900 | 10.10.0.1 - 10.10.3.254 | /22

FSWireless | VLAN 210 | 650 | 10.10.4.1 - 10.10.7.254 | /22

Student | VLAN 110 | 450 | 10.10.8.1 - 10.10.9.254 | /23

Management | VLAN 1 | 250 | 10.10.10.1 - 10.10.10.254 | /24

FacStaff | VLAN 100 | 200 | 10.10.11.1 - 10.10.11.254 | /24

StuLab1 | VLAN 130 | 35 | 10.10.12.1 - 10.10.12.62 | /26

StuLab2 | VLAN 140 | 35 | 10.10.12.65 - 10.10.12.126 | /26

### _Tech Journal Entry for Lab 2-1 Subnet Design_

**Commands to navigate different modes on a Cisco Switch/Router (enable, config t...) and how you know what mode you are in:**

First on, for example, an edge switch, you open the CLI. It will (sometimes) tell you to hit `ENTER` to start. Upon doing so, it will come up with 

nameForSwitch`>`

as the CLI tag, so then you type `enable` and it will turn into (*The nameForSwitch will always be before the little tag)

`#`

and then after that you type `config` and it ends up as

`(config)#`

from here, you can type in the commands given via the lab. You can use `exit` to return to `#` and then `>`. 

**Commands to create VLANS on switch:**

I didn't use the commands to create the VLANs `I can come back and edit this to note the commands for future reference`

**Setting access and trunk ports on switch:**

If you go to a switch port and select it, it will default to Access, which is on an extendable bar in the options. And then next to it will be "VLAN" and then another extendable bar, which lets you set the VLAN. But if you extend the Access bar, it will give you the option to select trunk instead of access. Don't touch the VLAN select bar and it will sort itself out.

**Configure interfaces in "ranges":**

For the beginning when you set the VLANs for 4-12 and 13-20, you can do the following command:

`(config)#interface range FastEthernet 0/4-12`

and it will turn into

`(config-if-range)#switchport access vlan 100`

which sets all of the 4-12 ports to vlan 100, as it should be. And then you do the same steps, starting from `(config)#` (type `exit` to return to `(config)#`) and then just put 0/13-20 for the Student 110 vlan and then of course, vlan 110 for the second command.