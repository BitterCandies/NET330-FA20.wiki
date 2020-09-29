The first step in this specific lab is to give the FE 0/0 on router 1 (R1) an ip of 10.0.0.1 255.0.0.0 (so it can connect to the web server, which is on 10.0.0.2). Then give the _serial_ 0/0/0 an ip of 20.0.0.2 255.0.0.0. The serial connects it to router 0 (R0). 

For R0, we give the FE 0/0 the ip of 30.0.0.1 255.0.0.0 for its connection to the switch. Then the serial that connects it to R1 gets 20.0.0.1 255.0.0.0. We also set the clock rate to 64000 and the bandwidth to 64.

`clock rate 64000`

`bandwidth 64`

and make sure that all of the connections are up. On R1, we connect the 30.0.0.0 (the switch/edge device network) to the connecting network that is between R1 and R0 (20.0.0.1).

`ip route 30.0.0.0 255.0.0.0 20.0.0.1`

And we do the same thing for 50.0.0.0 (this is the masqueraded network). 

`ip route 50.0.0.0 255.0.0.0 20.0.0.2` (notice the .2 and not the .1)

The final step is to define the inside and outside NAT interfaces and _masquerade_ the web server's IP (10.0.0.2).

go to the FE 0/0 interface on R1 and set it to 

`ip nat inside`

and then go to the serial 0/0/0 interface and set it to

`ip nat outside`

And then, set up the masquerade after exiting the serial interface.

`ip nat inside source static 10.0.0.2 50.0.0.1` 

the web server is 10.0.0.2, but for the edge devices, it's 50.0.0.1.