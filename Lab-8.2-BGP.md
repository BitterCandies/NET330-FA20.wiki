It's easier to go one router at a time and take things one step at a time- otherwise things can get very confusing. There are 5 routers we are working with: BTV, Vermont, Pacific, Partner, and Customer. We start with BTV. Of course, the things done on BTV apply to the other routers in their own way.

First, `enable` in CLI and go to `config t`. The AS for BTV is 3033.

`router bgp 3033`

Then we add peers and networks under `(config-router)#` - in this case there's only one.

`neighbor 192.168.2.1 remote-as 1010`

The 1010 is the peer's AS. Now, add the networks that are within the 3033 area (the Foster 202 area). Before, we would add them manually (`network 172.16.6.0 mask 255.255.255.0`). 

`redistribute ospf 1`

If ospf 1 is set up with all of the internal networks, then BGP will be able to take the already-set up networks into its database (or whatever you call it). I read that when you exit `(config-router)#` to `(config)#` that using the command `do write` is useful. I didn't know if there was a difference, but it didn't hurt to use it anyway.

In the Vermont router, you'd do the following:

`(config)# router bgp 1010` *_note the 1010 as the AS_

`(config-router)#`:

`neighbor 192.168.2.2 remote-as 3033`

`neighbor 192.168.1.2 remote-as 2054` *the 2054 is Pacific's AS, and the ip is its ip

`network 192.168.1.0 mask 255.255.255.252` 

`network 192.168.2.0 mask 255.255.255.252` 

*Unlike ospf, you do not use `area 0` (or any area #). 

**Double note that the routers only advertise (via `network {ip} mask {mask}`) the networks that they are gateway of. In this case, the Vermont router is the gateway of 2.0 and 1.0.

Do that for Pacific, Partner, and Customer.

Pacific has neighbors 1.1, 3.2, and 4.2. They advertise 3.0 and 4.0 (because their ips for those ports are 3.1 and 4.1 - they are the gateway).

Partner (AS 34908) has neighbor 3.1. They advertise 10.15.6.0.

Customer (AS 1532) has neighbor 4.1. They advertise 10.200.24.0.

For looking at the settings, the following commands are useful under `Router#`:

`sh ip bgp summary` This shorts a short, nice summary of the bgp neighbors. You can also see the neighbors by using `sh ip bgp neighbors`.

`sh ip route` This is an obvious command, but I sometimes I am missing some braincells. This is useful for looking at all of the networks the router has access to or knows (and how they have access to them).

`(config)# no router bgp {instance #}` Delete the bgp instance to start over on the configuration.