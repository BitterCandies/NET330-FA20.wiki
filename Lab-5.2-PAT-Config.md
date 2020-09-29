There are 6 PCs, 1 switch, Router 1, Router 2, and the Web Server.

The goal is to translate the 6 PC's IPs (192.168.0.0) to the singular 30.0.0.120 IP.

Configure the Router Interfaces with their respective networks.

R1 gets FE 0/0 as 192.168.0.1/24 and Serial 0/0/0 as 30.0.0.1/8

R2 gets FE 0/0 as 20.0.0.1/8 and Serial 0/0/0 as 30.0.0.2/8

On R1 in no particular interface, set an IP route for the default route to R2

`ip route 0.0.0.0 0.0.0.0 30.0.0.2` (or go into the static config and add 0.0.0.0 with a netmask of 0.0.0.0 and a 'next hop' of 30.0.0.2)

On R1, configure the inside and outside interfaces. In this case, FE 0/0 is the 'inside' and Serial 0/0/0 is the 'outside'.

Create the address 'pool' for the PAT translations (on no specific interface)

`ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0`

'Test' is only the name of the pool. The first 30.0.0.120 is the 'start' IP and the second is the 'last' IP. In this case it's the same because we only want a pool with 1 IP in it.

Then, create the access-list (on R1, with no interface) that defines who can use this pool. In this case, the 192.168.0.0 network.

`access-list 1 permit 192.168.0.0 0.0.0.255`

Then, specify that the access-list (the 192.168 IPs) can be translated to 30.0.0.120 (the "test" pool) when stuff crosses over the inside/outside boundary (R1's FE 0/0 and Serial 0/0/0).

`ip nat inside source list 1 pool test overload`

(It says that Overload is so that the ip can be used by 64,000 clients)

To test the connection, on each PC, go to the 20.0.0.2 web server on their web browsers. Then, open R1 and, in the "R1#" state (enable, but not config), type

`show ip nat translations`

and it should come up with a table of the translations for each PC.