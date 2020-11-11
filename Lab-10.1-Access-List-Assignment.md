Note: Use `sh access-lists` in `R1#` to test whether the acl has shown up. The first goal is to test all of the connections by pinging to and from various devices.

Secondly, go onto R3 into the `R3(config)#`

`ip access-list standard STND-1` _You'll enter the next config level for the acl_

`deny 192.168.11.0 0.0.0.255`

`permit any`

`exit` _back to R3(config)#_

`int se0/0/0`

`ip access-group STND-1 in`

That completes stopping packets from 11.0 from coming into 30.0. Now for stopping 10.0 from 'reaching' the internet.

In `R2(config)#`

`ip access-list extended EXTEND-1` _Again you will enter the config level for the acl_

`deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1`

`permit any any`

`exit` _back to R2(config)#_

`int se0/0/0`

`ip access-group EXTEND-1 out`

And that should properly stop 10.0 from 'reaching' the internet. This specifies 200.1, but the ISP is 200.2 and _can still be reached_. The activity, however, requires only the host 200.1. Now skip the 4/5 (VTY). Go to the bonus activities.

This should be fairly simple, and for this lab, I did the ISP to the file server and I also did the Web access to the Web Server. Go to `R1(config)#`.

`ip access-list extended {nameHere}` _entering acl config_

`deny ip 200.200.200.0 0.0.0.255 host 192.168.20.210`

`permit any any`

`exit` _back to R1(config)#_

`int fa0/0`

`ip access-group {theName} out`

That should stop the ISP from reaching the file server and only the file server (it should still be able to reach the web and mail server). Simply trying to ping the file server and then the mail server should suffice for a test. Destination host should be unreachable for the file server and available for the web server. Now onto the web access. Stay in `R1(config)#`

`ip access-list extended {nameHere}` _entering acl config_

`permit tcp any host 192.168.20.201 eq 80`

`deny ip any any`

`exit` _back to R1(config)#_

`int fa0/0`

`ip access-group {theName} out`

And that should stop any of the PCs from accessing the web server via anything but the web browser. Test by pinging (should say destination host unreachable) and then go to the web browser and put in the web server IP.